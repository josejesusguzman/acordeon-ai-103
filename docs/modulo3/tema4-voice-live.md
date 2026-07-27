# Live voice: agentes de voz en tiempo real (Voice Live API)

### Descripción
El patrón clásico STT → LLM → TTS funciona, pero se siente "robótico": hay pausas entre cada etapa y no puedes interrumpir al asistente. **Voice Live** (Azure AI Speech / Foundry) resuelve esto con una única API de **conversación hablada en tiempo real**: audio entra y sale en streaming por WebSocket, con detección de turnos e interrupciones.

> [!NOTE]
> Referencias: [Develop a voice live agent](https://learn.microsoft.com/es-es/training/modules/develop-voice-live-agent/) y [Quickstart: Create a Voice Live real-time voice agent](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/voice-live-quickstart?pivots=programming-language-python)

### Por qué el patrón clásico se queda corto

```text
Clásico:  audio ──STT──> texto ──LLM──> texto ──TTS──> audio   (latencia sumada, sin interrupciones)
Voice Live: audio ⇄ [API única en streaming: escucha + entiende + responde] ⇄ audio
```

### Aspectos Clave

1. **Conversación full-duplex:** el usuario puede hablar MIENTRAS el asistente responde; el sistema detecta la interrupción (*barge-in*) y corta la respuesta. Esto es imposible con el pipeline por etapas.
2. **Detección de turnos (turn detection / VAD):** la API decide cuándo el usuario terminó de hablar (semantic VAD / server VAD), eliminando el clásico "presiona para hablar".
3. **Baja latencia:** al no serializar STT→LLM→TTS, el tiempo de respuesta baja a niveles de conversación natural (sub-segundo percibido).
4. **Extras integrados:** cancelación de eco, supresión profunda de ruido, voces neuronales (incluidas voces personalizadas) y transcripción simultánea.
5. **Modelos:** totalmente administrado — **no necesitas desplegar el modelo** (gpt-realtime, gpt-realtime-mini, gpt-4o…); Voice Live lo aprovisiona. También se integra con **agentes existentes** (Foundry Agent) para darles "boca y oídos".

---

## Tutorial paso a paso

### Paso 0 — Probar sin código en el playground

[Página de Voice Live](https://aka.ms/foundry-voice-live) → **Open in playground** → elige escenario y voz (el toggle **Proactive engagement** hace que el agente hable primero) → **Start** para conversar con micrófono y bocinas → **End**. Así calibras expectativas de latencia e interrupciones antes de programar.

### Paso 1 — Requisitos

- Recurso de **Microsoft Foundry** en una [región soportada](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/regions). No hace falta desplegar ningún modelo de audio.
- Python 3.10+.
- Autenticación **keyless con Entra ID** (recomendada): Azure CLI instalado (`az login`) y rol **Cognitive Services User** sobre el recurso (Access control (IAM) → Add role assignment). Alternativa: API key.

### Paso 2 — Entorno del proyecto

```bash
mkdir voice-live-quickstart && cd voice-live-quickstart
python -m venv .venv && .venv\Scripts\activate     # Linux/macOS: source .venv/bin/activate
```

`requirements.txt`:

```txt
azure-ai-voicelive[aiohttp]
pyaudio
python-dotenv
azure-identity
```

```bash
pip install -r requirements.txt
```

Archivo `.env`:

```plaintext
AZURE_VOICELIVE_ENDPOINT=wss://<tu-recurso>.services.ai.azure.com/voice-live/realtime
AZURE_VOICELIVE_MODEL=gpt-realtime
AZURE_VOICELIVE_API_VERSION=2026-04-10
AZURE_VOICELIVE_API_KEY=<solo-si-usas-key>
```

### Paso 3 — Conexión y configuración de sesión

La sesión es donde vive TODA la personalidad del agente de voz: instrucciones, voz, VAD y limpieza de audio.

```python
import os, asyncio
from azure.identity.aio import DefaultAzureCredential
from azure.ai.voicelive.aio import connect
from azure.ai.voicelive.models import (
    RequestSession, Modality, AzureStandardVoice, ServerVad,
    InputAudioFormat, OutputAudioFormat,
    AudioEchoCancellation, AudioNoiseReduction,
)

async def main():
    async with connect(
        endpoint=os.environ["AZURE_VOICELIVE_ENDPOINT"],
        credential=DefaultAzureCredential(),          # keyless (o AzureKeyCredential)
        model=os.environ["AZURE_VOICELIVE_MODEL"],
    ) as conn:
        session_config = RequestSession(
            modalities=[Modality.TEXT, Modality.AUDIO],
            instructions="Eres un asistente amable; responde breve y en español.",
            voice=AzureStandardVoice(name="es-MX-DaliaNeural"),
            input_audio_format=InputAudioFormat.PCM16,
            output_audio_format=OutputAudioFormat.PCM16,
            turn_detection=ServerVad(
                threshold=0.5,            # sensibilidad del detector de voz
                prefix_padding_ms=400,    # audio previo que se conserva al detectar voz
                silence_duration_ms=500,  # silencio que marca fin de turno
            ),
            input_audio_echo_cancellation=AudioEchoCancellation(),
            input_audio_noise_reduction=AudioNoiseReduction(type="azure_deep_noise_suppression"),
        )
        await conn.session.update(session=session_config)
        # ... loop de eventos (paso 5)

asyncio.run(main())
```

Detalles finos:
- **Voz:** `AzureStandardVoice(name="es-MX-DaliaNeural")` para voces Azure; para voces OpenAI pasa el string directo (`"alloy"`, `"echo"`, `"fable"`, `"onyx"`, `"nova"`, `"shimmer"`).
- **`ServerVad`:** sube `silence_duration_ms` si el agente interrumpe a usuarios que hablan pausado; baja `threshold` en ambientes silenciosos.
- **Eco y ruido:** sin `AudioEchoCancellation` el agente "se oye a sí mismo" por las bocinas y se auto-interrumpe.

### Paso 4 — Audio del micrófono y a las bocinas (PyAudio)

Dos flujos independientes con callbacks — captura: micrófono → base64 → `input_audio_buffer.append`; reproducción: cola de chunks → bocinas:

```python
import base64, pyaudio, queue

# Captura: en el callback de PyAudio, cada bloque del micrófono se envía a la API
def _capture_callback(in_data, frame_count, time_info, status):
    audio_base64 = base64.b64encode(in_data).decode("utf-8")
    asyncio.run_coroutine_threadsafe(
        conn.input_audio_buffer.append(audio=audio_base64), loop)
    return (None, pyaudio.paContinue)

# Reproducción: los deltas de audio del asistente entran a una cola;
# otro callback de PyAudio los saca y los manda a las bocinas.
playback_queue: queue.Queue[bytes] = queue.Queue()

def queue_audio(audio_bytes):          # llamado al recibir RESPONSE_AUDIO_DELTA
    playback_queue.put(audio_bytes)

def skip_pending_audio():              # llamado en barge-in: vacía lo no reproducido
    while not playback_queue.empty():
        playback_queue.get_nowait()
```

Formato: PCM16 mono, 24 kHz (el estándar de la API para entrada y salida).

### Paso 5 — El loop de eventos (el corazón del agente)

```python
from azure.ai.voicelive.models import ServerEventType

async for event in conn:
    if event.type == ServerEventType.SESSION_UPDATED:
        start_capture()                      # sesión lista → abrir micrófono

    elif event.type == ServerEventType.INPUT_AUDIO_BUFFER_SPEECH_STARTED:
        skip_pending_audio()                 # ¡barge-in! el usuario interrumpió

    elif event.type == ServerEventType.INPUT_AUDIO_BUFFER_SPEECH_STOPPED:
        print("Procesando...")               # fin de turno detectado por el VAD

    elif event.type == ServerEventType.RESPONSE_AUDIO_DELTA:
        queue_audio(event.delta)             # chunk de voz del asistente → bocinas

    elif event.type == ServerEventType.RESPONSE_AUDIO_DONE:
        print("Listo para el siguiente turno")

    elif event.type == ServerEventType.RESPONSE_DONE:
        pass                                 # respuesta completa (texto + audio)

    elif event.type == ServerEventType.ERROR:
        print(f"Error: {event.error.message}")   # manejar reconexión
```

| Evento | Significado | Acción típica |
|---|---|---|
| `SESSION_UPDATED` | Config aceptada, sesión lista | Iniciar captura de micrófono |
| `INPUT_AUDIO_BUFFER_SPEECH_STARTED` | El usuario empezó a hablar | **Detener reproducción y vaciar cola** (interrupción) |
| `INPUT_AUDIO_BUFFER_SPEECH_STOPPED` | El VAD detectó fin de turno | Mostrar "procesando" |
| `RESPONSE_CREATED` | El modelo empezó a responder | Marcar respuesta activa |
| `RESPONSE_AUDIO_DELTA` | Chunk de audio del asistente | Encolar a bocinas |
| `RESPONSE_AUDIO_DONE` / `RESPONSE_DONE` | Fin del audio / de la respuesta | Habilitar siguiente turno |
| `CONVERSATION_ITEM_CREATED` | Nuevo ítem en el historial | Logging/transcripción |
| `ERROR` | Fallo del servicio | Reintentar/reconectar |

La interrupción es la línea clave del tutorial: `SPEECH_STARTED` → `skip_pending_audio()`. Sin eso, el asistente sigue hablando encima del usuario.

### Paso 6 — Ejecutar y probar

```bash
az login          # si usas Entra ID
python voice-live-quickstart.py
```

La API produce la respuesta inicial del modelo; habla para interrumpirlo (deberías oír que se calla), verifica que el silencio de ~500 ms cierre tu turno, y sal con `Ctrl+C`.

### Paso 7 — Variante: conectar un agente de Foundry existente

En lugar de `model` + `instructions`, puedes apuntar la sesión a un **agente ya definido en Foundry** (con sus tools, conocimiento e instrucciones): pasa `agent_id` y el `project_name` en la conexión en vez del modelo. Úsalo cuando el comportamiento vive en el agente (portal) y Voice Live solo aporta la capa de voz. Ver [Voice Live agents quickstart](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/voice-live-agents-quickstart).

Regla: **modelo directo** = máxima flexibilidad por sesión (prompt dinámico, experimentos); **agente** = lógica centralizada y gobernada en Foundry.

### Errores comunes del tutorial

| Síntoma | Causa → solución |
|---|---|
| `401/403` al conectar | Falta rol **Cognitive Services User** o `az login` de otro tenant |
| El agente se interrumpe solo | Eco de bocinas → activa `AudioEchoCancellation` o usa audífonos |
| Corta al usuario a media frase | `silence_duration_ms` muy bajo → súbelo (700-1000 ms) |
| No detecta que hablas | `threshold` alto o micrófono con ruido → baja threshold, activa noise reduction |
| PyAudio no instala (Windows) | Falta binario → `pip install pipwin && pipwin install pyaudio` |
| Audio entrecortado | Reproduces sin cola/buffer → encola los deltas, no los toques directo |

---

### Cuándo usar Voice Live vs Speech SDK clásico

| Escenario | Usa |
|---|---|
| Asistente conversacional hablado, call center, kiosko | **Voice Live** |
| Leer notificaciones/documentos en voz alta | Speech SDK (TTS) |
| Transcribir archivos/reuniones (batch) | Speech SDK / Fast transcription |
| Necesitas interrupciones y turnos naturales | **Voice Live** |
| Control total del pipeline y post-procesamiento del texto | Clásico STT→LLM→TTS |

### Beneficios
Voice Live convierte a tus agentes en interlocutores de verdad: hablan, escuchan y se dejan interrumpir con latencia natural — la pieza que hace viables asistentes telefónicos y de voz en producción.
