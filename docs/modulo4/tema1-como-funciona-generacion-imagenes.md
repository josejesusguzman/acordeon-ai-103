# Cómo funciona la creación de imágenes con IA

### Descripción
Los generadores de imágenes (GPT-image, DALL·E, FLUX, Stable Diffusion) transforman texto en imágenes. Entender el mecanismo (difusión + comprensión de lenguaje) explica tanto sus capacidades como sus fallas típicas (manos raras, texto ilegible) — y saber **corregir** esas fallas (con prompt, con la Edit API o manejando los errores del servicio) es la habilidad práctica.

> [!NOTE]
> Referencias: [Generate images with AI](https://learn.microsoft.com/es-es/training/modules/generate-images-azure-openai/) y [Azure OpenAI image generation models](https://learn.microsoft.com/en-us/azure/ai-foundry/openai/how-to/dall-e)

### El mecanismo, en 4 ideas

1. **Entrenamiento con pares imagen-texto:** el modelo aprende de millones de imágenes con descripciones, construyendo un espacio donde texto e imágenes comparten representación (embeddings): "gato con sombrero" queda cerca de las imágenes de gatos con sombrero.
2. **Difusión (diffusion):** la técnica dominante. En entrenamiento, se agrega ruido progresivo a las imágenes hasta volverlas estática pura; el modelo aprende a **revertir** ese proceso. Al generar: parte de ruido aleatorio y lo "des-ruida" paso a paso guiado por tu prompt, hasta que emerge la imagen.
3. **Guía por texto (conditioning):** en cada paso de des-ruido, el modelo consulta la representación de tu prompt para decidir qué detalles reforzar. Por eso prompts más específicos → resultados más controlados.
4. **Autoregresivo/multimodal (GPT-image):** los modelos más recientes integran la generación en el LLM multimodal: entienden instrucciones complejas, corrigen texto dentro de la imagen y permiten edición conversacional ("ahora hazlo de noche").

```text
Prompt ──> encoder de texto ──┐
                              ▼
Ruido aleatorio ──> [des-ruido iterativo guiado] ──> imagen final
```

### La familia de modelos actual (GPT-image)

| | GPT-Image-2 (GA) | GPT-Image-1.5 / 1 (preview) | GPT-Image-1-Mini (preview) |
|---|---|---|---|
| Fuerte en | Alta resolución (hasta 4K), edición mejorada, aspect ratios libres | Realismo, seguimiento de instrucciones | Prototipos rápidos, generación masiva barata |
| Tamaños | Arbitrarios (múltiplos de 16 px, lado largo ≤ 3,840) | 1024×1024, 1024×1536, 1536×1024 | Igual que 1/1.5 |
| Calidad | `low` / `medium` / `high` | `low` / `medium` / `high` (default high) | default medium |
| Salida | Solo **base64** (`b64_json`, sin URL) | Solo base64 | Solo base64 |
| Edición (inpainting) | ✅ mejorada | ✅ máscara + prompt | ✅ |
| `n` por request | 1–10 | 1–10 | 1–10 |

> [!TIP]
> DALL·E 3 (`response.data[0].url`, `style vivid/natural`) sigue disponible pero la familia GPT-image es el presente: devuelve siempre base64 y agrega `output_format`, `output_compression` y `background="transparent"`.

---

## 1. Corrección de errores del MODELO (la imagen salió mal)

### Por qué falla en lo que falla
- **Manos/dedos y texto:** la difusión optimiza plausibilidad visual global, no consistencia simbólica; contar dedos o dibujar letras exactas es "detalle fino" difícil (los modelos multimodales recientes lo mejoran mucho).
- **Negaciones:** "sin sombrero" a menudo pone sombrero: el prompt introduce el concepto. Mejor describe lo que SÍ quieres.
- **Composiciones exactas** ("el tercer libro a la izquierda dice…"): el control espacial fino es limitado; itera o edita.

### Las 4 técnicas de corrección (de barata a precisa)

1. **Reescribir el prompt (primera línea de defensa):**
   - Falla de texto → pide el texto explícito y corto: `un letrero que dice exactamente "ABIERTO"`.
   - Negación → reformula en positivo: ~~"un perro sin correa"~~ → "un perro corriendo libre en el parque".
   - Manos → evita poses que las muestren de cerca, o pide "manos en los bolsillos".
   - Composición → describe por capas: fondo, sujeto principal, primer plano, estilo, iluminación.
2. **Regenerar con variación:** mismo prompt, `n=3`: la difusión parte de ruido aleatorio, cada corrida es distinta — a menudo una de tres sale bien.
3. **Edición conversacional (GPT-image):** en el playground o vía API con la imagen como input: "misma imagen pero corrige el texto del letrero". El modelo multimodal entiende la referencia.
4. **Inpainting con máscara (Edit API — cirugía de precisión):** conservas TODO menos la zona dañada. La máscara es un PNG del mismo tamaño que la imagen donde los píxeles **totalmente transparentes** (alpha 0) marcan qué se regenera. Ver Paso 5 del tutorial.

## 2. Corrección de errores del SERVICIO (la API falló)

| Error | Causa | Corrección |
|---|---|---|
| `DeploymentNotFound` | Nombre del deployment mal escrito o inexistente | Verifica el nombre exacto en el portal de Foundry |
| `401 / AuthenticationError` | Key inválida, o managed identity sin rol | Revisa `AZURE_OPENAI_API_KEY`; con Entra ID asigna **Cognitive Services OpenAI User** |
| `429 / RateLimitError` | Límite de cuota excedido | Retry con backoff exponencial; o pide aumento de cuota |
| `contentFilter` — "Your task failed as a result of our safety system" | El **prompt** fue bloqueado por el filtro | Reformula el prompt (evita violencia, celebridades, contenido dañino) |
| `contentFilter` — "Generated image was filtered…" | La **imagen generada** fue bloqueada (el prompt pasó) | Reformula con más contexto inocuo; puede pasar con prompts ambiguos |
| `InvalidPayload` | Parámetros faltantes o inválidos | Verifica `prompt`, `size`, `n` (y que `size` sea válido para tu modelo) |
| Timeout (>60 s) | Prompt complejo o imagen grande | Simplifica el prompt, baja el `size`, o usa streaming para parciales |

Detalle clave del `contentFilter`: hay **dos momentos de filtrado** (prompt de entrada e imagen de salida). El mensaje de error te dice cuál te bloqueó — la corrección es distinta en cada caso.

---

## 3. Tutorial: generar imágenes en Microsoft Foundry (y corregirlas)

### Paso 1 — Desplegar el modelo

1. Entra a [ai.azure.com](https://ai.azure.com), crea o selecciona un proyecto.
2. Ve a **Models + endpoints** en el panel izquierdo → **Deploy model** → elige un modelo de imagen (p. ej. `gpt-image-1`; GPT-Image-1/1.5 requieren [solicitar acceso](https://aka.ms/oai/gptimage1access), GPT-Image-2 es GA) → completa el deployment.
3. En la página del modelo, presiona **Open in playground**.

### Paso 2 — Images playground (sin código)

1. Escribe tu prompt en el cuadro de texto y presiona **Generate**.
2. Ajusta en el panel de configuración: tamaño, calidad, formato de salida.
3. Itera aquí las correcciones de prompt de la sección 1 (es gratis en tiempo de desarrollo: cada intento te enseña qué entiende el modelo).
4. Cuando el resultado te guste, presiona **View code**: el playground genera el código Python/cURL **con tu configuración exacta** — ese es tu punto de partida para la app.

### Paso 3 — Generar por código (Python)

```python
from openai import AzureOpenAI
import os, base64

client = AzureOpenAI(
    api_version="2025-04-01-preview",
    api_key=os.environ["AZURE_OPENAI_API_KEY"],
    azure_endpoint=os.environ["AZURE_OPENAI_ENDPOINT"],
)

result = client.images.generate(
    model="gpt-image-1",              # nombre de TU deployment
    prompt="Un ajolote astronauta flotando sobre la CDMX, estilo acuarela",
    n=1,
    size="1024x1024",
    quality="high",                   # low | medium | high
    output_format="png",
    # background="transparent",      # PNG con fondo transparente
)

# GPT-image SIEMPRE devuelve base64 (no URL)
image_bytes = base64.b64decode(result.data[0].b64_json)
with open("ajolote.png", "wb") as f:
    f.write(image_bytes)
```

### Paso 4 — Manejar los errores del servicio en el código

```python
import time
from openai import BadRequestError, RateLimitError, AuthenticationError

def generar(prompt, intentos=3):
    for i in range(intentos):
        try:
            return client.images.generate(
                model="gpt-image-1", prompt=prompt, n=1, size="1024x1024")
        except BadRequestError as e:
            if "contentFilter" in str(e) or "content_policy_violation" in str(e):
                raise ValueError(f"Prompt bloqueado por el filtro: reformula. ({e})")
            raise                      # InvalidPayload u otro error de request
        except RateLimitError:
            time.sleep(2 ** i)         # backoff exponencial: 1s, 2s, 4s
        except AuthenticationError:
            raise ValueError("Key inválida o falta rol Cognitive Services OpenAI User")
    raise TimeoutError("Rate limit persistente: revisa tu cuota")
```

### Paso 5 — Corregir una imagen con la Edit API (inpainting)

La imagen salió bien excepto el letrero. En vez de regenerar todo, edita solo esa zona. La Edit API recibe `multipart/form-data` (no JSON), la imagen de entrada (PNG/JPG < 50 MB) y opcionalmente una **máscara** — PNG del mismo tamaño con píxeles transparentes donde quieres regenerar:

```bash
curl -X POST "$AZURE_OPENAI_ENDPOINT/openai/deployments/gpt-image-1/images/edits?api-version=2025-04-01" \
  -H "api-key: $AZURE_OPENAI_API_KEY" \
  -F "image[]=@ajolote.png" \
  -F "mask=@mascara_letrero.png" \
  -F 'prompt=Un letrero de madera que dice exactamente "CDMX"' \
  -F "model=gpt-image-1" -F "size=1024x1024" -F "quality=high"
```

En Python:

```python
result = client.images.edit(
    model="gpt-image-1",
    image=open("ajolote.png", "rb"),
    mask=open("mascara_letrero.png", "rb"),
    prompt='Un letrero de madera que dice exactamente "CDMX"',
    size="1024x1024",
)
```

Parámetro útil: `input_fidelity` controla cuánto se esfuerza el modelo en conservar el estilo y los rasgos (especialmente faciales) de la imagen de entrada — súbelo para retratos.

### Paso 6 — Verificación

- [ ] El deployment responde (sin `DeploymentNotFound`).
- [ ] La imagen se decodifica desde `b64_json` y abre correctamente.
- [ ] Un prompt "prohibido" de prueba devuelve `contentFilter` y tu código lo reporta claro (no un stack trace).
- [ ] El retry de 429 espera con backoff y no martilla la API.
- [ ] La edición con máscara solo cambió la zona transparente.

---

### Seguridad integrada
En Azure, la generación pasa por filtros de contenido (Content Safety) **en el prompt y en la imagen resultante**, y las políticas bloquean contenido dañino, celebridades, marcas — parte del argumento empresarial de usar Azure (ver tema 2). Las imágenes fotorrealistas de menores se bloquean por defecto (acceso bajo solicitud para empresas). Organizaciones aprobadas pueden solicitar ajustar el filtrado.

### Beneficios
Entender la difusión te hace mejor usuario: sabes que el modelo "esculpe desde el ruido guiado por tu texto", así que prompts concretos, estilos explícitos e iteración son la palanca — y cuando algo sale mal, tienes una escalera de corrección: reescribir → regenerar → editar conversacionalmente → inpainting con máscara.
