# Cómo editar videos generados con IA (Sora 2 en Foundry)

### Descripción
Generar el clip es la mitad del trabajo; la otra mitad es **editarlo**: remixar, anclar con imágenes de referencia, mantener consistencia entre tomas y ensamblar el resultado final. Sora 2 en Microsoft Foundry ofrece operaciones de edición sobre video generado, y el resto se completa con flujo de edición tradicional.

> [!NOTE]
> Referencias: [Generate video with Sora in Microsoft Foundry](https://learn.microsoft.com/es-es/training/modules/generate-video-with-foundry/) y [Sora 2 video generation](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/video-generation)

### Operaciones de edición con Sora 2

| Operación | Qué hace | Cuándo usarla |
|---|---|---|
| **Text-to-video** | Generación base desde prompt (resolución, duración 4/8/12 s) | Toma nueva |
| **Image-to-video** (`input_reference`) | La imagen ancla el **primer frame**; el prompt define qué pasa después | Keyframe aprobado (producto, escena de marca) |
| **Video remix** (`remix_video_id`) | Modifica UN aspecto de un video ya generado conservando estructura, transiciones y layout | Corregir sin regenerar: paleta, lente, clima |
| **Video-to-video** | Usa un video (generado) como entrada para transformarlo | Extender/variar material previo |
| **Stitching** (fuera de la IA) | Unir clips cortos en secuencia | Duraciones mayores al límite por clip |

> [!TIP]
> Consejo oficial: el modelo sigue instrucciones mejor en clips cortos — **dos clips de 4 s unidos superan a uno de 8 s**. Genera corto, aprueba, ensambla.

---

## Tutorial paso a paso en Microsoft Foundry

### Paso 1 — Desplegar el modelo Sora-2

1. Entra a [ai.azure.com](https://ai.azure.com) (toggle **New Foundry** activado) y crea o selecciona un proyecto:

   ![Toggle New Foundry](https://learn.microsoft.com/en-us/azure/foundry/media/version-banner/new-foundry.png)

2. Selecciona **Build** en la navegación superior → **Models** en el menú izquierdo (catálogo de modelos).
3. Busca **Sora-2** con la barra de búsqueda o filtros → selecciónalo → **Deploy** y completa el despliegue. (`sora-2-pro` también está disponible para mayor calidad.)

### Paso 2 — Generar la toma base en el Video playground

1. Navega a tu modelo Sora-2 desplegado → pestaña **Playground**:

   ![Video playground de Foundry](https://learn.microsoft.com/en-us/training/wwl-data-ai/generate-video-with-foundry/media/video-playground.png)

2. Escribe el prompt "de storyboard" (ver anatomía abajo) en el cuadro de texto.
3. Configura resolución (`1280x720` horizontal / `720x1280` vertical) y duración (4/8/12 s).
4. **Generate** — tarda 1 a 5 minutos. Si el filtro de contenido reconoce el prompt como dañino, no devuelve video.
5. **Descarga el clip**: los videos se retienen solo **24 horas**.
6. **View code** (arriba del playground) te da el código cURL/Python con tu configuración exacta.

#### Anatomía del prompt (briefing al cinefotógrafo)

Encuadre de cámara + sujeto con detalles distintivos + acción en "beats" + luz/paleta + estilo:

| Prompt débil | Prompt fuerte |
|---|---|
| "Una calle bonita de noche" | "Asfalto mojado, cruce peatonal, letreros neón reflejados en charcos" |
| "Una persona se mueve rápido" | "El ciclista pedalea tres veces, frena y se detiene en el cruce" |
| "Look cinematográfico" | "Lente anamórfico 2.0x, poca profundidad de campo, luz volumétrica" |

### Paso 3 — Editar con Remix (la herramienta principal de corrección)

El remix conserva estructura, transiciones y layout del video original y aplica tu cambio:

1. Genera el video y anota su **video ID** del job completado.
2. Llama al remix con el ID y el prompt del cambio.
3. **Regla de oro (oficial): UN solo ajuste claramente articulado por remix.** Ediciones estrechas conservan fidelidad y minimizan defectos.

Ejemplos de prompts de remix bien acotados:
- "Misma toma, cambia a lente 85mm"
- "Misma iluminación, nueva paleta: teal, arena y óxido"
- "Mismo movimiento de cámara, ahora bajo lluvia ligera"

```python
remix = client.videos.remix(
    video_id="video_abc123",
    prompt="Misma toma, cambia la paleta a teal, arena y óxido con contraluz cálido",
)
```

### Paso 4 — Anclar tomas con imagen de referencia (image-to-video)

Cuando la identidad visual importa (producto/personaje aprobado), parte de un keyframe:

```python
video = client.videos.create(
    model="sora-2",
    prompt="La cámara hace un dolly lento alrededor del producto mientras amanece",
    size="1280x720", seconds=8,
    input_reference=open("keyframe_producto.png", "rb"),
)
```

Requisitos: JPEG/PNG/WebP, y la resolución de la imagen **debe coincidir exactamente** con el tamaño del video (`1280x720` o `720x1280`). Las imágenes con caras humanas se rechazan (política de Sora 2).

### Paso 5 — El flujo completo por API (crear → poll → descargar)

```python
import time
from openai import OpenAI
from azure.identity import DefaultAzureCredential, get_bearer_token_provider

token_provider = get_bearer_token_provider(
    DefaultAzureCredential(), "https://ai.azure.com/.default")
client = OpenAI(
    base_url="https://TU-RECURSO.openai.azure.com/openai/v1/",
    api_key=token_provider)

# 1. Crear el job (asíncrono)
video = client.videos.create(
    model="sora-2",
    prompt="Dron ascendiendo sobre una ciudad futurista al amanecer, cámara lenta",
    size="1280x720", seconds=8)

# 2. Poll: queued → in_progress → completed
while video.status not in ("completed", "failed", "cancelled"):
    time.sleep(20)
    video = client.videos.retrieve(video.id)

# 3. Descargar (¡antes de 24 h!)
if video.status == "completed":
    client.videos.download_content(video.id, variant="video").write_to_file("clip.mp4")
```

> La generación de video es **asíncrona** (jobs): crear → consultar estado → descargar. Esto cae bien en preguntas de examen. Límites operativos: 2 jobs simultáneos, jobs disponibles 24 h.

### Paso 6 — Ensamblaje final (fuera de la IA)

Para el corte final usa un editor tradicional o ffmpeg:

```bash
# unir clips generados (lista.txt: file 'clip1.mp4' / file 'clip2.mp4'...)
ffmpeg -f concat -safe 0 -i lista.txt -c copy final.mp4
# recortar segundos 2 a 8 de un clip
ffmpeg -i clip.mp4 -ss 00:00:02 -to 00:00:08 -c copy recorte.mp4
```

La IA genera tomas; el ritmo, música, transiciones y color siguen siendo edición clásica. (Sora 2 sí genera **audio** en sus salidas — cuenta con ello al planear la mezcla.)

### Errores comunes del tutorial

| Síntoma | Causa → solución |
|---|---|
| `400` con error de dimensiones | Resolución no soportada, o `input_reference` no coincide con el `size` |
| Job `failed` | Filtro de contenido (personas reales, IP, caras en imagen de entrada) → revisa `failure_reason` y reformula |
| El remix cambió demasiado | Pediste varios cambios a la vez → un ajuste por remix |
| Video desaparecido | Retención de 24 h → descarga inmediatamente |
| No puedo crear otro job | Límite de 2 jobs simultáneos → espera a que termine uno |
| Clip largo incoherente | Instrucciones se degradan con la duración → 2×4 s + stitching |

---

### Buenas prácticas
1. **Guion de tomas primero:** lista de clips con prompt por toma; genera y aprueba toma por toma.
2. **Keyframes con image-to-video** cuando la identidad visual importa (producto/marca).
3. **Descripciones idénticas de personajes/objetos** entre clips para consistencia.
4. **Acción en "beats", no en abstracto:** ~~"el actor cruza la habitación"~~ → "el actor da cuatro pasos hacia la ventana, pausa y corre la cortina".
5. **Una cámara y una acción por toma:** cada shot con un solo movimiento de cámara y una sola acción del sujeto.
6. **Versiona prompts y video IDs** junto al proyecto: son tu "material de rodaje" (los IDs además habilitan remixes futuros… dentro de las 24 h).
7. **Deja margen de edición:** genera 1-2 s extra por clip para poder cortar en el ensamblaje.

### Beneficios
Tratar a Sora como "cámara + segunda unidad" y no como editor final produce resultados profesionales: la IA fabrica tomas infinitas baratas (y las corrige con remix quirúrgico), y tú mantienes el control narrativo en la edición.
