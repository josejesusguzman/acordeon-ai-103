# Ejercicio avanzado: uso de audio en Python con la API Text to Speech

### Descripción
Azure Speech (Foundry Tools) ofrece la API **Text to speech** para síntesis de voz. En la práctica casi todo se hace con el **Speech SDK** (`azure-cognitiveservices-speech`), cuyo patrón espejea al de reconocimiento de voz. Este tema desarrolla el flujo completo como tutorial paso a paso y variantes avanzadas de manejo de audio en Python.

> [!NOTE]
> Referencias: [Use the Text to Speech API](https://learn.microsoft.com/en-us/training/modules/create-speech-enabled-apps/4-text-to-speech?pivots=text) y [Quickstart: Convert text to speech](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/get-started-text-to-speech?pivots=programming-language-python)

### El patrón oficial (5 pasos)

1. **`SpeechConfig`:** encapsula la conexión al recurso (endpoint/región + key).
2. **`AudioConfig` (opcional):** define el destino del audio: altavoz por defecto, archivo, o `None` para procesar el stream directamente.
3. **`SpeechSynthesizer`:** cliente proxy de la API, creado con los dos configs.
4. **Llamar métodos:** `speak_text_async()` convierte texto a voz.
5. **Procesar el resultado (`SpeechSynthesisResult`):** propiedades `audio_data`, `reason`, `result_id`. Si `reason == SynthesizingAudioCompleted`, la síntesis fue exitosa.

![Patrón SpeechConfig + AudioConfig → SpeechSynthesizer](https://learn.microsoft.com/en-us/training/wwl-data-ai/create-speech-enabled-apps/media/text-to-speech.png)

---

## Tutorial paso a paso

### Paso 0 — Requisitos y prueba sin código

- Un proyecto de **Microsoft Foundry** ([crearlo](https://learn.microsoft.com/en-us/azure/ai-foundry/how-to/create-projects)); el recurso incluye Speech como Foundry Tool. Copia **key** y **endpoint** de la página Home del proyecto (el endpoint tiene la forma `https://<recurso>.cognitiveservices.azure.com`).
- Prueba primero sin código: [página de Text to speech](https://aka.ms/foundry-text-to-speech) → **Open in playground** → elige una voz, escribe texto y presiona **Play**. También puedes explorar voces en la [Voice Gallery](https://speech.microsoft.com/portal/voicegallery).
- Python 3.10+ y, para reproducir en altavoz en Linux, las librerías ALSA (`libasound2`).

### Paso 1 — Entorno

```bash
pip install azure-cognitiveservices-speech
```

Variables de entorno (reinicia la consola después de `setx`):

```bash
# Windows
setx SPEECH_KEY "tu-key"
setx ENDPOINT "https://<tu-recurso>.cognitiveservices.azure.com"

# Linux/macOS
export SPEECH_KEY="tu-key"
export ENDPOINT="https://<tu-recurso>.cognitiveservices.azure.com"
```

### Paso 2 — Primera app: texto de consola → altavoz

Crea `speech_synthesis.py`:

```python
import os
import azure.cognitiveservices.speech as speechsdk

speech_config = speechsdk.SpeechConfig(
    subscription=os.environ["SPEECH_KEY"],
    endpoint=os.environ["ENDPOINT"],
)
audio_config = speechsdk.audio.AudioOutputConfig(use_default_speaker=True)

# Voz HD multilingüe (habla varios idiomas según el texto de entrada)
speech_config.speech_synthesis_voice_name = "en-US-Ava:DragonHDLatestNeural"

speech_synthesizer = speechsdk.SpeechSynthesizer(
    speech_config=speech_config, audio_config=audio_config)

print("Escribe el texto a sintetizar >")
text = input()
result = speech_synthesizer.speak_text_async(text).get()

if result.reason == speechsdk.ResultReason.SynthesizingAudioCompleted:
    print(f"Sintetizado: [{text}]")
elif result.reason == speechsdk.ResultReason.Canceled:
    details = result.cancellation_details
    print(f"Cancelado: {details.reason}")
    if details.reason == speechsdk.CancellationReason.Error:
        print(f"Error: {details.error_details}")
        print("¿Configuraste SPEECH_KEY y ENDPOINT?")
```

```bash
python speech_synthesis.py
```

Nota el `.get()`: `speak_text_async()` devuelve un *future*; `.get()` bloquea hasta tener el `SpeechSynthesisResult`.

### Paso 3 — Elegir y descubrir voces

El nombre de voz sigue el formato `{locale}-{Nombre}:{Tipo}`:

| Componente | Ejemplo | Significado |
|---|---|---|
| locale | `es-MX`, `en-US` | Idioma/región principal de la voz |
| Nombre | `Dalia`, `Ava`, `Jorge` | Identificador de la voz |
| Tipo | `Neural`, `MultilingualNeural`, `DragonHDLatestNeural` | Tecnología (HD = más natural, más caro) |

```python
speech_config.speech_synthesis_voice_name = "es-MX-DaliaNeural"
```

Descubrir voces programáticamente (Voice List):

```python
voices = speech_synthesizer.get_voices_async().get()
for v in voices.voices:
    if v.locale.startswith("es-"):
        print(v.short_name, "-", v.gender)
```

> [!IMPORTANT]
> Comportamiento multilingüe: las voces neurales hablan su idioma y también inglés. Si le das texto en inglés a `es-ES-Ximena:DragonHDLatestNeural`, lo lee con acento español. Si la voz NO habla el idioma del texto, **no se genera audio** (falla silenciosa típica). También hay voces OpenAI disponibles, p. ej. `en-US-FableMultilingualNeural`.

### Paso 4 — Los tres destinos de audio (mismo patrón, distinto `AudioConfig`)

```python
# a) Altavoz por defecto
audio_config = speechsdk.audio.AudioOutputConfig(use_default_speaker=True)

# b) Archivo WAV
audio_config = speechsdk.audio.AudioOutputConfig(filename="salida.wav")

# c) Bytes en memoria (sin altavoz ni archivo) → audio_config=None
synthesizer = speechsdk.SpeechSynthesizer(speech_config=speech_config, audio_config=None)
result = synthesizer.speak_text_async("Hola mundo").get()
audio_bytes = result.audio_data            # bytes crudos, útiles para APIs web
with open("hola.mp3", "wb") as f:
    f.write(audio_bytes)
```

La variante (c) es la que usarás en backends: devuelves `audio_bytes` en la respuesta HTTP sin tocar disco.

### Paso 5 — Formato de salida (antes de crear el synthesizer)

Por defecto el SDK produce WAV/PCM 16 kHz. Para web/móvil pide MP3 comprimido:

```python
speech_config.set_speech_synthesis_output_format(
    speechsdk.SpeechSynthesisOutputFormat.Audio16Khz32KBitRateMonoMp3)
```

Otros útiles: `Riff24Khz16BitMonoPcm` (WAV de más calidad), `Audio24Khz96KBitRateMonoMp3` (MP3 de más calidad), `Ogg16Khz16BitMonoOpus` (telefonía/web).

### Paso 6 — Eventos: streaming y sincronización

El synthesizer emite eventos durante la síntesis — la base de apps en tiempo real:

```python
def on_audio(evt):
    # llega audio en chunks conforme se genera (para streaming al cliente)
    chunk = evt.result.audio_data
    print(f"chunk de {len(chunk)} bytes")

def on_word(evt):
    # límite de palabra: para subtítulos/karaoke sincronizado
    print(f"palabra '{evt.text}' en {evt.audio_offset / 10000} ms")

synthesizer.synthesizing.connect(on_audio)
synthesizer.synthesis_word_boundary.connect(on_word)
synthesizer.speak_text_async("El streaming reduce la latencia percibida.").get()
```

Eventos disponibles: `synthesis_started`, `synthesizing` (chunks), `synthesis_completed`, `synthesis_canceled`, `synthesis_word_boundary` (subtítulos), `viseme_received` (animación facial/avatares).

### Paso 7 — El ciclo completo voz↔voz (mini asistente)

```python
import os
import azure.cognitiveservices.speech as speechsdk

speech_config = speechsdk.SpeechConfig(
    subscription=os.environ["SPEECH_KEY"], endpoint=os.environ["ENDPOINT"])
speech_config.speech_recognition_language = "es-MX"
speech_config.speech_synthesis_voice_name = "es-MX-DaliaNeural"

# 1) Escuchar (speech-to-text)
mic = speechsdk.audio.AudioConfig(use_default_microphone=True)
recognizer = speechsdk.SpeechRecognizer(speech_config=speech_config, audio_config=mic)
print("Habla ahora...")
stt = recognizer.recognize_once_async().get()

if stt.reason == speechsdk.ResultReason.RecognizedSpeech:
    pregunta = stt.text                     # 2) Aquí iría tu lógica / LLM
    respuesta = f"Dijiste: {pregunta}"

    # 3) Responder (text-to-speech)
    speaker = speechsdk.audio.AudioOutputConfig(use_default_speaker=True)
    synthesizer = speechsdk.SpeechSynthesizer(speech_config=speech_config, audio_config=speaker)
    synthesizer.speak_text_async(respuesta).get()
```

Mismo `SpeechConfig`, dos clientes: `SpeechRecognizer` para oír, `SpeechSynthesizer` para hablar. Entre ambos insertas tu lógica o una llamada al LLM/agente.

### Errores comunes del tutorial

| Síntoma | Causa → solución |
|---|---|
| `Canceled: Error ... authentication` | Key/endpoint incorrectos o variables sin recargar → reinicia la consola tras `setx` |
| No suena nada, sin error | La voz no habla el idioma del texto → cambia la voz o el texto |
| No suena en Linux | Falta ALSA (`libasound2`) → instala o usa salida a archivo |
| Audio cortado al inicio/final | Reproduces `audio_data` como WAV con formato MP3 configurado → alinea formato y extensión |
| Latencia alta en textos largos | Esperas el resultado completo → usa el evento `synthesizing` (streaming) o batch synthesis para long-form |

---

### Alternativa generativa
Los modelos de audio generativo (gpt-4o-audio / gpt-realtime, módulo [Develop generative AI audio apps](https://learn.microsoft.com/es-es/training/modules/develop-generative-ai-audio-apps/)) también generan voz, pero el Speech SDK sigue siendo la opción para TTS controlado, barato y con voces corporativas consistentes (más SSML, ver tema 5). Para textos muy largos (audiolibros, artículos) existe la [batch synthesis API](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/batch-synthesis), asíncrona y pensada para long-form.

### Beneficios
Dominar `SpeechConfig → AudioConfig → SpeechSynthesizer → Result` te habilita cualquier escenario de audio en Python: altavoz, archivo, bytes en memoria o streaming — el mismo patrón, distinto `AudioConfig`.
