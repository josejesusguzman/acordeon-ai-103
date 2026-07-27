# SSML: Speech Synthesis Markup Language a fondo

### Descripción
El Speech SDK acepta texto plano, pero también **SSML**, una sintaxis XML que describe CÓMO debe sonar la voz sintetizada: estilo, pausas, pronunciación, prosodia y hasta varias voces en un mismo audio. Es la diferencia entre un lector monótono y un locutor. Este tema desarrolla SSML como tutorial paso a paso: de un documento mínimo a un guion multivoces generado dinámicamente desde Python.

> [!NOTE]
> Unidad de referencia: [Use Speech Synthesis Markup Language](https://learn.microsoft.com/en-us/training/modules/create-speech-enabled-apps/6-speech-synthesis-markup?pivots=text) y [documentación de SSML](https://learn.microsoft.com/es-es/azure/ai-services/speech-service/speech-synthesis-markup)

### Qué puedes controlar con SSML

1. **Estilo de habla** (voces neuronales): "excited", "cheerful", "sad", "newscast", "customerservice"…
2. **Pausas y silencios:** `<break>` con fuerza (`weak`/`strong`) o tiempo exacto (`time="500ms"`).
3. **Fonemas:** pronunciación fonética exacta, p. ej. que "SQL" se diga "sequel".
4. **Prosodia:** tono (pitch), timbre y velocidad (rate) con `<prosody>`.
5. **Reglas "say-as":** interpretar un string como fecha, hora, teléfono, moneda, deletreo…
6. **Audio grabado:** insertar audios pregrabados (`<audio>`) o simular ambiente.
7. **Múltiples voces:** un diálogo con varias `<voice>` en el mismo documento.

### Ejemplo oficial (diálogo entre dos voces)

```xml
<speak version="1.0" xmlns="http://www.w3.org/2001/10/synthesis"
                     xmlns:mstts="https://www.w3.org/2001/mstts" xml:lang="en-US">
    <voice name="en-US-AriaNeural">
        <mstts:express-as style="cheerful">
          I say tomato
        </mstts:express-as>
    </voice>
    <voice name="en-US-GuyNeural">
        I say <phoneme alphabet="sapi" ph="t ao m ae t ow"> tomato </phoneme>.
        <break strength="weak"/>Lets call the whole thing off!
    </voice>
</speak>
```
Resultado: Aria dice su línea *alegre*; Guy pronuncia "tomato" como *tom-ah-toe*, pausa breve, y remata la frase.

---

## Tutorial paso a paso

### Paso 0 — Requisitos y laboratorio sin código

- El mismo setup del tema 3: recurso con Speech, `SPEECH_KEY`/`ENDPOINT` en variables de entorno y `pip install azure-cognitiveservices-speech`.
- Antes de escribir XML a mano, prototipa en **Audio Content Creation** ([speech.microsoft.com/portal/audiocontentcreation](https://speech.microsoft.com/portal/audiocontentcreation)): editor visual donde ajustas voz, estilo, pausas y prosodia con menús, escuchas el resultado y **exportas el SSML generado**. Es la forma más rápida de aprender la sintaxis: haz clic, escucha, mira el XML.
- La [Voice Gallery](https://speech.microsoft.com/portal/voicegallery) muestra qué **estilos** soporta cada voz (no todas soportan todos).

### Paso 1 — El esqueleto mínimo

Todo documento SSML es XML bien formado con raíz `<speak>` y al menos una `<voice>`:

```xml
<speak version="1.0" xmlns="http://www.w3.org/2001/10/synthesis"
       xmlns:mstts="https://www.w3.org/2001/mstts" xml:lang="es-MX">
  <voice name="es-MX-DaliaNeural">
    Hola, este es mi primer documento SSML.
  </voice>
</speak>
```

Reglas que no perdona el servicio:

- **XML estricto:** etiquetas cerradas, atributos entre comillas, un solo `<speak>` raíz.
- **Caracteres reservados escapados:** `&` → `&amp;`, `<` → `&lt;`, `>` → `&gt;` (el error clásico: "Ricos & Famosos" rompe la síntesis).
- `xml:lang` declara el idioma del documento; la `<voice>` manda sobre `speech_synthesis_voice_name` del `SpeechConfig`.
- El namespace `mstts` solo es necesario si usas etiquetas de Microsoft (`<mstts:express-as>`, `<mstts:silence>`…).

### Paso 2 — Enviarlo desde Python

La única diferencia con el tema 3 es el método: `speak_ssml_async()` en lugar de `speak_text_async()`.

```python
import os
import azure.cognitiveservices.speech as speechsdk

speech_config = speechsdk.SpeechConfig(
    subscription=os.environ["SPEECH_KEY"],
    endpoint=os.environ["ENDPOINT"])
audio_config = speechsdk.audio.AudioOutputConfig(use_default_speaker=True)
synthesizer = speechsdk.SpeechSynthesizer(
    speech_config=speech_config, audio_config=audio_config)

ssml = """
<speak version='1.0' xmlns='http://www.w3.org/2001/10/synthesis'
       xmlns:mstts='https://www.w3.org/2001/mstts' xml:lang='es-MX'>
  <voice name='es-MX-DaliaNeural'>
    <mstts:express-as style='cheerful'>
      ¡Hola! Tu pedido <say-as interpret-as='characters'>PED-0042</say-as>
      llegará el <say-as interpret-as='date' format='dmy'>15-08-2026</say-as>.
    </mstts:express-as>
    <break time='400ms'/>
    <prosody rate='-10%' pitch='+5%'>¿Puedo ayudarte con algo más?</prosody>
  </voice>
</speak>
"""
result = synthesizer.speak_ssml_async(ssml).get()

if result.reason == speechsdk.ResultReason.Canceled:
    print(result.cancellation_details.error_details)  # aquí aparece el error de XML
```

> [!IMPORTANT]
> Un SSML mal formado no lanza excepción: devuelve `Canceled` con el detalle en `cancellation_details.error_details`. Revisa siempre el `reason`.

### Paso 3 — Estilos y roles: `<mstts:express-as>`

Las voces neuronales pueden actuar. Tres atributos:

| Atributo | Qué hace | Valores típicos |
|---|---|---|
| `style` | Emoción/registro | `cheerful`, `sad`, `angry`, `excited`, `whispering`, `shouting`, `newscast`, `customerservice`, `narration-professional`, `chat` |
| `styledegree` | Intensidad del estilo | `0.01` a `2` (1 = normal; soportado sobre todo en voces zh-CN) |
| `role` | Imitar otra edad/género | `Girl`, `Boy`, `OlderAdultFemale`, `SeniorMale`… (voces selectas) |

```xml
<voice name="es-MX-DaliaNeural">
  <mstts:express-as style="whispering">Te cuento un secreto.</mstts:express-as>
  <mstts:express-as style="excited">¡¡Y es increíble!!</mstts:express-as>
</voice>
```

Descubrir qué estilos soporta una voz desde Python:

```python
voices = synthesizer.get_voices_async().get()
for v in voices.voices:
    if v.short_name == "es-MX-DaliaNeural":
        print(v.style_list)   # estilos disponibles de esa voz
```

> Si pides un estilo que la voz no soporta, **no hay error: simplemente se ignora** y suena neutra. Verifica en la Voice Gallery.

### Paso 4 — Pausas y silencios: `<break>`, `<mstts:silence>`, `<p>`, `<s>`

```xml
<voice name="es-MX-DaliaNeural">
  Primera opción.<break strength="medium"/>
  Segunda opción.<break time="1500ms"/>
  Tercera opción, tras pausa dramática.
</voice>
```

- `strength`: `x-weak` → `x-strong` (pausas relativas cada vez mayores; sin atributos ≈ pausa media).
- `time`: duración exacta (`750ms`, `2s`) — gana sobre `strength` si pones ambos.
- `<p>` y `<s>` marcan párrafos y oraciones: el motor inserta la pausa natural correspondiente y mejora la entonación en textos largos.
- `<mstts:silence>` controla los silencios *estructurales* (no puntuales):

```xml
<voice name="es-MX-DaliaNeural">
  <mstts:silence type="Sentenceboundary" value="200ms"/>
  Frase uno. Frase dos. Frase tres.
</voice>
```

`type` puede ser `Leading` (antes del texto), `Tailing` (después) o `Sentenceboundary` (entre oraciones) — útil para acortar el aire en IVRs o alargar pausas didácticas en e-learning.

### Paso 5 — Prosodia: `<prosody rate pitch volume>`

| Atributo | Valores | Ejemplo |
|---|---|---|
| `rate` | relativo (`+20%`, `-10%`), multiplicador (`0.8`), constantes `x-slow`…`x-fast` | `rate="-15%"` para dictado |
| `pitch` | relativo (`+5%`, `-2st` semitonos), constantes `x-low`…`x-high` | `pitch="+2st"` voz más aguda |
| `volume` | `0`–`100`, relativo (`+10%`), constantes `silent`…`x-loud` | `volume="soft"` |

```xml
<voice name="es-MX-JorgeNeural">
  Precio normal: <prosody rate="-20%" volume="loud">novecientos noventa y nueve pesos</prosody>.
  <prosody rate="x-fast" volume="x-soft">Aplican términos y condiciones consulte la página oficial.</prosody>
</voice>
```

El segundo `<prosody>` es el clásico "legal rápido y bajito" de los anuncios de radio. Las etiquetas se pueden anidar (`<prosody>` dentro de `<mstts:express-as>`), pero abusar de `pitch`/`rate` extremos degrada la naturalidad de las voces neuronales — úsalo como sazón, no como plato.

### Paso 6 — `<say-as>`: que los datos suenen a datos

Sin `say-as`, "5512345678" puede leerse como "cinco mil quinientos doce millones…". Con `interpret-as` le dices al motor qué ES el string:

| `interpret-as` | Entrada | Se oye como |
|---|---|---|
| `characters` / `spell-out` | `PED-0042` | "pe, e, de, guion, cero, cero, cuatro, dos" |
| `cardinal` | `1024` | "mil veinticuatro" |
| `ordinal` | `3` | "tercero" |
| `digits` | `5512345678` | dígito por dígito |
| `telephone` | `55-1234-5678` | formato telefónico natural |
| `date` (+ `format="dmy"`) | `15-08-2026` | "quince de agosto de dos mil veintiséis" |
| `time` (+ `format="hms24"`) | `14:30` | "catorce treinta" |
| `fraction` | `3/8` | "tres octavos" |

```xml
<voice name="es-MX-DaliaNeural">
  Su cita es el <say-as interpret-as="date" format="dmy">03-09-2026</say-as>
  a las <say-as interpret-as="time" format="hms24">09:30</say-as>.
  Confirme al <say-as interpret-as="telephone">55-1234-5678</say-as>.
</voice>
```

Este paso es el corazón de cualquier IVR: fechas, folios y teléfonos correctos a la primera.

### Paso 7 — Pronunciación exacta: `<phoneme>` y lexicons

Para nombres propios, marcas y términos técnicos que el motor destroza:

```xml
<voice name="es-MX-DaliaNeural">
  Usamos <phoneme alphabet="ipa" ph="ˈæʒər">Azure</phoneme> y
  <phoneme alphabet="sapi" ph="s iy k w ax l">SQL</phoneme> en el proyecto.
</voice>
```

- `alphabet`: `ipa` (Alfabeto Fonético Internacional), `sapi` o `ups` (formatos de Microsoft).
- Si un término aparece en TODOS tus mensajes, no repitas `<phoneme>`: define un **lexicon** (archivo XML formato PLS con pares grafema→fonema), publícalo en una URL accesible y referencia una sola vez:

```xml
<voice name="es-MX-DaliaNeural">
  <lexicon uri="https://miempresa.com/lexicon-es.xml"/>
  Bienvenido a Xoconostle Analytics.
</voice>
```

El lexicon es la solución "de marca": un solo archivo gobierna la pronunciación corporativa en todas las apps.

### Paso 8 — Multivoces, cambio de idioma y audio grabado

Un solo documento puede ser una escena completa:

```xml
<speak version="1.0" xmlns="http://www.w3.org/2001/10/synthesis"
       xmlns:mstts="https://www.w3.org/2001/mstts" xml:lang="es-MX">
  <voice name="es-MX-DaliaNeural">
    <audio src="https://miempresa.com/jingle.mp3"/>
    Bienvenido al podcast. Hoy nos acompaña John.
  </voice>
  <voice name="en-US-GuyNeural">
    Thank you! <lang xml:lang="es-MX">Hola a todos.</lang>
  </voice>
  <voice name="es-MX-DaliaNeural">
    <mstts:express-as style="cheerful">¡Empecemos!</mstts:express-as>
  </voice>
</speak>
```

- Cada `<voice>` cambia de locutor; el servicio concatena todo en **un solo audio**.
- `<lang>` hace que una voz multilingüe cambie de idioma en una frase puntual sin cambiar de locutor.
- `<audio src>` inserta un grabado (jingle, beep de IVR): la URL debe ser **HTTPS pública** y el archivo MP3/WAV. Si no es accesible, esa parte se omite.
- Bonus para apps interactivas: `<bookmark mark="aqui"/>` no suena, pero dispara el evento `bookmark_reached` en el SDK — sirve para sincronizar acciones visuales con puntos exactos del audio.

### Paso 9 — SSML dinámico: plantillas seguras en Python

En producción el SSML no se escribe a mano, se genera. El error número uno es interpolar texto del usuario sin escapar XML:

```python
from xml.sax.saxutils import escape

def build_ssml(nombre: str, folio: str, fecha_dmy: str) -> str:
    return f"""
<speak version='1.0' xmlns='http://www.w3.org/2001/10/synthesis'
       xmlns:mstts='https://www.w3.org/2001/mstts' xml:lang='es-MX'>
  <voice name='es-MX-DaliaNeural'>
    <mstts:express-as style='customerservice'>
      Hola {escape(nombre)}, tu folio
      <say-as interpret-as='characters'>{escape(folio)}</say-as>
      está programado para el
      <say-as interpret-as='date' format='dmy'>{escape(fecha_dmy)}</say-as>.
    </mstts:express-as>
  </voice>
</speak>"""

ssml = build_ssml("Ana & Luis", "PED-0042", "15-08-2026")
result = synthesizer.speak_ssml_async(ssml).get()
```

Sin `escape()`, el `&` de "Ana & Luis" invalidaría el XML y la síntesis fallaría. Patrón recomendado: plantilla fija con etiquetas, datos siempre escapados, y valida el `reason` del resultado como en el Paso 2.

### Errores comunes del tutorial

| Síntoma | Causa → solución |
|---|---|
| `Canceled` con error de parseo | XML mal formado o `&`/`<` sin escapar → valida la plantilla, usa `escape()` |
| El estilo no se nota | La voz no soporta ese `style` (se ignora en silencio) → revisa `style_list` / Voice Gallery |
| Suena otra voz de la esperada | `<voice>` del SSML pisa a `speech_synthesis_voice_name` → define la voz en un solo lugar |
| Falta un fragmento de audio | `<audio src>` inaccesible o no-HTTPS → URL pública o quita la etiqueta |
| Silencio en parte del texto | La voz no habla ese idioma → usa voz multilingüe o `<lang>`/otra `<voice>` |
| Fechas/folios leídos "raro" | Falta `say-as` o el `format` no coincide con el string → alinea formato y dato |

---

### Chuleta de etiquetas

| Etiqueta | Para qué | Ejemplo |
|---|---|---|
| `<voice>` | Elegir voz (puede haber varias) | `<voice name="es-ES-ElviraNeural">` |
| `<mstts:express-as>` | Estilo emocional / rol | `style="excited" styledegree="1.5"` |
| `<break>` | Pausa puntual | `<break time="500ms"/>` |
| `<mstts:silence>` | Silencios estructurales | `type="Sentenceboundary" value="200ms"` |
| `<p>` / `<s>` | Párrafos y oraciones | mejor entonación en textos largos |
| `<prosody>` | Tono/velocidad/volumen | `rate="+20%" pitch="-2st"` |
| `<say-as>` | Interpretar formato | `interpret-as="telephone"` |
| `<phoneme>` | Pronunciación fonética | `ph="ˈæʒər"` (ipa) |
| `<lexicon>` | Diccionario de pronunciación | `uri="https://.../lexicon.xml"` |
| `<lang>` | Cambiar idioma puntual | `xml:lang="en-US"` |
| `<audio>` | Insertar audio grabado | `src="https://.../jingle.mp3"` |
| `<bookmark>` | Marcador para eventos del SDK | `<bookmark mark="cta"/>` |

### Casos de uso típicos
- **IVR/call center:** números de teléfono, folios y fechas dichos correctamente (`say-as`), silencios cortos (`mstts:silence`) para agilizar menús.
- **Marca sonora:** misma voz, estilo, lexicon y ritmo en todos los mensajes de la empresa.
- **Contenido educativo/noticias:** estilos `newscast`/`narration`, pausas didácticas y `<p>`/`<s>` para textos largos.
- **Términos técnicos y nombres propios:** `phoneme`/`lexicon` para no destrozar "Azure" o apellidos.
- **Diálogos y podcasts sintéticos:** varias `<voice>` + `<audio>` en un solo documento.

### Beneficios
SSML te da control de dirección de voz sin re-grabar nada: el mismo texto puede sonar alegre, pausado, bilingüe o corporativo cambiando etiquetas — esencial para experiencias de voz profesionales. Y como se genera desde Python con plantillas, escala a millones de mensajes personalizados con calidad de estudio.
