# Tips para generar mejores imágenes y/o videos

### Descripción
La calidad de una imagen o video generado depende ~80% del prompt y ~20% de los parámetros. Estas técnicas aplican a GPT-image/DALL·E y a Sora 2 (video) en Microsoft Foundry — y los **playgrounds** de Foundry son el gimnasio donde practicarlas antes de escribir código.

> [!NOTE]
> Referencias: [Generate images](https://learn.microsoft.com/es-es/training/modules/generate-images-azure-openai/), [Generate video with Sora in Foundry](https://learn.microsoft.com/es-es/training/modules/generate-video-with-foundry/), [Foundry Playgrounds](https://learn.microsoft.com/en-us/azure/foundry/concepts/concept-playgrounds) y [Sora 2 video generation](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/video-generation)

### Anatomía de un buen prompt visual

```text
[SUJETO] + [ACCIÓN/POSE] + [ENTORNO] + [ESTILO] + [ILUMINACIÓN] + [CÁMARA/COMPOSICIÓN]
```
Ejemplo pobre: "un perro".
Ejemplo bueno: "Un golden retriever corriendo por una playa al atardecer, estilo fotografía profesional, luz cálida dorada, lente 85mm f/1.8, poca profundidad de campo".

### Tips para imágenes

1. **Sé específico con el estilo:** "acuarela", "render 3D estilo Pixar", "fotografía editorial", "pixel art". El estilo es la instrucción que más cambia el resultado.
2. **Describe lo que SÍ quieres**, no lo que no: las negaciones ("sin gente") tienden a introducir el concepto. Reformula en positivo ("calle vacía").
3. **Ilumina la escena con palabras:** "golden hour", "luz de neón", "iluminación de estudio suave" — la luz define el mood.
4. **Composición y cámara:** "primer plano", "vista aérea", "gran angular", "simetría central" dan control fotográfico.
5. **Itera en serie, no en paralelo:** cambia UNA cosa por iteración para saber qué funcionó; con GPT-image aprovecha la edición conversacional ("misma imagen pero de noche").
6. **Parámetros:** con GPT-image, `quality` low/medium/high (refina en low, finaliza en high); tamaño horizontal (1536×1024) para paisajes/banners; `background="transparent"` para logos/assets.
7. **Texto dentro de la imagen:** ponlo entre comillas y corto ("un letrero que dice 'ABIERTO'"); los modelos recientes lo manejan mejor, pero sigue siendo el punto débil.
8. **Consistencia de estilo entre imágenes:** reutiliza el mismo bloque de estilo/luz/cámara palabra por palabra y varía solo el sujeto; o parte de la misma imagen base con inpainting.

### Tips para video (Sora 2)

1. **Piensa como director:** describe la TOMA: "plano medio, cámara lenta, dolly hacia adelante, día lluvioso". El movimiento de cámara es parte del prompt. La doc oficial lo resume: shot type + sujeto + acción + escenario + luz + movimiento de cámara, y **un solo propósito por prompt**.
2. **Una escena por clip:** los cortes de escena dentro de un mismo prompt confunden al modelo; genera clips separados y edítalos después.
3. **Describe el movimiento del sujeto:** "el dron asciende revelando la ciudad" da coherencia temporal; los videos sin acción descrita tienden a "respirar" estáticamente.
4. **Duración y resolución mínimas viables:** clips cortos (4-8 s) tienen mejor consistencia; genera corto y barato (480×480), selecciona, y re-genera el ganador en alta.
5. **Consistencia de personajes:** reutiliza descripciones EXACTAS del personaje entre clips ("mujer de chamarra roja y casco blanco"); o usa **remix** (edita un video ya generado con UN cambio puntual: "cambia la paleta a teal y arena") y **input_reference** (imagen ancla del primer frame).
6. **Física y manos:** evita interacciones físicas complejas (malabares, multitudes, marcas de mordida en una galleta); la física causal y el razonamiento espacial (izquierda/derecha) son los puntos débiles documentados.
7. **Prompt en inglés:** la doc oficial recomienda inglés (u otras lenguas de alfabeto latino) para mejor rendimiento en video.

### Límites técnicos de Sora 2 que condicionan tu flujo

| Límite | Valor |
|---|---|
| Duración | 1–20 s (`seconds`: 4/8/12 en la API v1) |
| Resoluciones | 480×480, 480×854, 854×480, 720×720, 720×1280, 1280×720, 1080×1080, 1080×1920, 1920×1080 |
| Variantes por job | 4 máx. (720p: 2; 1080p: deshabilitado) |
| Jobs simultáneos | 2 |
| Retención | Videos y jobs disponibles **24 horas** → descarga siempre |
| Contenido | Bloquea IP/copyright, personas reales, fotorrealismo de personas; imágenes de entrada con caras se rechazan |

---

## Tutorial: aplicar estos tips en los playgrounds de Microsoft Foundry

> [!NOTE]
> Los playgrounds de imágenes y video son parte del Model/Agents playground: al abrir un modelo de imagen Foundry te presenta el **Images playground**, y con Sora-2 el **Video playground**. Capturas: la UI (preview) cambia seguido; las de abajo son las oficiales de Microsoft Learn.

Verifica el toggle **New Foundry** en [ai.azure.com](https://ai.azure.com):

![Toggle New Foundry](https://learn.microsoft.com/en-us/azure/foundry/media/version-banner/new-foundry.png)

### Parte A — Images playground (gpt-image-1/2, Stable Diffusion 3.5, FLUX)

1. **Build** (navegación superior) → **Models** (panel izquierdo) → selecciona tu modelo de imagen desplegado, o **Deploy base model** → `gpt-image-1` si no tienes uno.
2. **Aplica la anatomía del prompt:** escribe el prompt estructurado (sujeto+acción+entorno+estilo+luz+cámara) en la barra y genera.
3. **Itera en serie con la vista de cuadrícula:** ajusta número de variaciones y aspect ratio; el grid te deja comparar visualmente cada tweak del prompt — cambia UNA variable por corrida y observa el efecto.
4. **Inpainting (corrección quirúrgica):** selecciona la zona a transformar y descríbela con texto (disponible para gpt-image-1/2) — así arreglas el letrero o el fondo sin perder la imagen ganadora.
5. **Compara modelos** para tu caso: ¿gpt-image para caras realistas? ¿FLUX/Stable Diffusion para composiciones artísticas? El mismo prompt en dos modelos responde la pregunta en minutos.
6. **View Code:** cuando el resultado te guste, el botón genera el código multilenguaje con TU configuración exacta — el puente de experimento a producción.

Checklist de validación (de la doc oficial): efectividad del prompt para tu caso de negocio, consistencia estilística entre corridas, sensibilidad a parámetros, control de composición (máscaras), y que el output cumpla aspect ratio/resolución/marca de tu producto.

### Parte B — Video playground (Sora-2)

> [!CAUTION]
> Los videos generados se retienen **24 horas** por privacidad. Descárgalos siempre a tu equipo.

1. **Build** → **Models** → selecciona **sora-2** (o **Deploy base model** → `sora-2`).
2. Escribe el prompt "de director" (toma + sujeto + acción + escenario + luz + movimiento de cámara). Para image-to-video, adjunta una imagen a la barra del prompt (sin caras humanas — se rechazan).
3. Ajusta **aspect ratio y duración**: empieza con 4 s y resolución baja para iterar barato.
4. Observa los resultados en la **vista de cuadrícula** entre tweaks de prompt — valida: ¿el movimiento es coherente con la acción descrita? ¿los personajes se mantienen consistentes entre frames? ¿hay jitter o transiciones antinaturales?
5. Si el filtro de contenido bloquea el prompt o el video, recibirás una advertencia (Content Safety filtra entrada Y salida) → reformula evitando personas reales, IP y física ambigua.
6. **View Code** (botón sobre el reproductor) para llevarte el código con tu configuración.

### Parte C — Del playground al código (el flujo completo en API)

El video es **asíncrono**: creas un job, haces polling y descargas:

```python
from openai import OpenAI
from azure.identity import DefaultAzureCredential, get_bearer_token_provider
import time

token_provider = get_bearer_token_provider(
    DefaultAzureCredential(), "https://ai.azure.com/.default")
client = OpenAI(
    base_url="https://TU-RECURSO.openai.azure.com/openai/v1/",
    api_key=token_provider)

video = client.videos.create(
    model="sora-2",                       # tu deployment
    prompt="Plano medio, dolly hacia adelante: un dron asciende revelando la ciudad al amanecer, luz dorada",
    size="1280x720", seconds=8,
    # input_reference=open("frame_ancla.png", "rb"),   # imagen ancla (mismo tamaño que el video)
)

while video.status not in ("completed", "failed", "cancelled"):
    time.sleep(20)
    video = client.videos.retrieve(video.id)          # queued → in_progress → completed

client.videos.download_content(video.id, variant="video").write_to_file("video.mp4")

# Corrección con remix: UN cambio puntual sobre el video ganador
remix = client.videos.remix(
    video_id=video.id,
    prompt="Cambia la paleta de colores a teal, arena y óxido, con contraluz cálido")
```

Regla del remix (doc oficial): limita cada remix a **una** modificación claramente articulada — ediciones estrechas conservan fidelidad y minimizan defectos.

### Errores comunes en los playgrounds

| Problema | Solución |
|---|---|
| Advertencia de content safety | Reformula el prompt (sin personas reales, IP, marcas); revisa políticas de Content Safety |
| El modelo no aparece para desplegar | Verifica disponibilidad regional de tu recurso Foundry |
| Quota exceeded | Revisa cuota de la suscripción y pide aumento en el portal de Azure |
| `400` con error de dimensiones (video) | Usa una resolución soportada de la tabla de límites |
| Job de video `failed` | Revisa `failure_reason`; usualmente filtro de contenido → reformula |
| El video desapareció | Retención de 24 h → siempre descarga |

---

### Flujo de trabajo recomendado
```text
1. Borrador con prompt base (calidad/resolución baja, barato) — en el playground
2. Elegir el mejor resultado en la vista de cuadrícula
3. Refinar prompt (estilo, luz, cámara) sobre ese ganador — UNA variable a la vez
4. Generar versión final en alta calidad (imagen: quality=high; video: re-generar o remix)
5. View Code → integrar a tu app | (Video) Ensamblar clips en un editor tradicional
```

### Costo y responsabilidad
- Cada iteración cuesta: refina en calidad baja, finaliza en alta.
- Los filtros de contenido aplican a prompt Y resultado; evita personas reales identificables, marcas y estilos de artistas vivos nombrados — además de ética, te ahorra bloqueos (Sora 2 los rechaza por política, no es negociable con prompt engineering).

### Beneficios
Prompts estructurados (sujeto-acción-entorno-estilo-luz-cámara) + iteración disciplinada en el playground + View Code convierten la generación visual de lotería en proceso repetible con calidad profesional — y con el costo bajo control.
