# Proceso básico de Azure AI Language: language → entities → PII

### Descripción
**Azure AI Language** es el servicio de análisis de texto "clásico" (pre-LLM, pero vigente y barato). Su flujo típico encadena tres análisis: detectar el **idioma**, extraer **entidades** y detectar/enmascarar **PII** (información personal identificable). Todo con la misma librería `azure-ai-textanalytics`.

> [!NOTE]
> Referencias: [Analyze text with Azure AI Language](https://learn.microsoft.com/es-es/training/modules/analyze-text-ai-language/), [PII detection overview](https://learn.microsoft.com/en-us/azure/ai-services/language-service/personally-identifiable-information/overview) y [Detect and redact PII in text](https://learn.microsoft.com/en-us/azure/ai-services/language-service/personally-identifiable-information/how-to/redact-text-pii)

---

## 1. El pipeline básico

```text
Texto crudo ──> 1. Language detection (¿en qué idioma está?)
                     └─> 2. Entity recognition (¿qué personas/lugares/fechas menciona?)
                              └─> 3. PII detection (¿qué datos personales hay que proteger?)
```

1. **Language detection:** devuelve idioma (ISO 639-1) y score de confianza. Importante porque los demás análisis funcionan mejor si les pasas el idioma correcto — si no lo especificas, PII asume **inglés** por defecto.
2. **Named Entity Recognition (NER):** extrae entidades categorizadas: `Person`, `Location`, `Organization`, `DateTime`, `Quantity`, `Email`, `URL`… con subcategorías (p. ej. `DateTime.Date`) y confidence score por entidad. También existe **entity linking** (vincula "Venus" al artículo correcto de Wikipedia para desambiguar).
3. **PII detection:** caso especial de NER enfocado en datos sensibles: nombres, teléfonos, correos, números de tarjeta, cuentas, identificaciones (incluye PHI, datos de salud). Devuelve las entidades **y** el texto con los datos enmascarados (`redactedText`), listo para almacenar logs sin exponer datos.

### Los tres sabores de PII (elige según la forma de tus datos)

| Tipo | Entrada | Procesamiento | Úsalo para |
|---|---|---|---|
| **Text PII** | Strings de texto | Síncrono (respuesta inmediata, stateless) | Apps, prompts, logs, tickets |
| **Conversation PII** | Chats/transcripciones por turnos | Asíncrono (job) | Call centers, reuniones, transcripciones de voz |
| **Document PII** | Archivos nativos `.pdf`, `.docx`, `.txt` | Asíncrono (pipeline con Storage) | Compliance documental: devuelve el archivo redactado conservando el formato + metadata JSON |

![Tipos de feature de PII](https://learn.microsoft.com/en-us/azure/ai-services/language-service/personally-identifiable-information/media/feature-types.png)

---

## 2. Control fino de la detección PII (parámetros clave)

### Políticas de redacción (`redactionPolicies`)

| Política | Efecto sobre "John Doe llamó del 424-878-9193" |
|---|---|
| **characterMask** (default) | `****** llamó del ************` — acepta `redactionCharacter` para elegir el carácter |
| **entityMask** | `[PERSON_1] llamó del [PHONENUMBER_1]` — conserva el tipo, útil para prompts de LLM |
| **noMask** | Devuelve entidades sin campo `redactedText` (solo detección) |
| **syntheticReplacement** (preview) | `Sam Johnson llamó del 401-255-6901` — sustitutos sintéticos realistas (anonimización) |

### Otros parámetros

- **`piiCategories`:** limita qué categorías detectar (p. ej. solo `["Person", "Email"]`). Si no incluyes `default`, SOLO devuelve las que listaste.
- **`confidenceScoreThreshold`:** por defecto PII redacta TODO lo detectado, incluso con confianza baja; este umbral (global o por entidad/idioma) evita sobre-redacción.
- **`entitySynonyms`:** define sinónimos de tu dominio para que el modelo reconozca tu vocabulario (adaptación al dominio).
- **`valueExclusionPolicy`:** términos que NO deben redactarse aunque caigan en una categoría PII (p. ej. "police officer", "testigo").

> [!TIP]
> Producción → usa versiones **GA** del API; los parámetros marcados *preview* (como `syntheticReplacement`) solo con versiones preview. No mezcles payloads de versiones distintas.

---

## 3. Tutorial paso a paso: pipeline con entities y PII

> [!NOTE]
> Capturas oficiales de Microsoft Learn ([NER quickstart](https://learn.microsoft.com/en-us/azure/ai-services/language-service/named-entity-recognition/quickstart) y docs de PII).

### Paso 1 — Crear el proyecto en Microsoft Foundry

> [!IMPORTANT]
> La forma actual de aprovisionar Language es a través de **Microsoft Foundry**: Language ahora es parte de las **Foundry Tools** y se consume desde un proyecto de Foundry. (Crear un recurso "Language service" suelto en el portal de Azure sigue funcionando, pero es la ruta clásica/legacy; úsala solo si tu organización exige configuraciones personalizadas vía Azure Policy.)

1. Entra a [ai.azure.com](https://ai.azure.com) e inicia sesión. Verifica que el toggle **New Foundry** esté activado — estos pasos son para **Foundry (new)**:

   ![Toggle New Foundry](https://learn.microsoft.com/en-us/azure/foundry/media/version-banner/new-foundry.png)

2. El proyecto activo aparece en la esquina superior izquierda. Selecciona el nombre del proyecto → **Create new project**.
3. Dale un nombre y presiona **Create project**. El portal crea automáticamente el **recurso Foundry** padre (que incluye acceso a Language y las demás Foundry Tools) — no necesitas crear un recurso de Language por separado.
   - *Opciones avanzadas:* antes de crear puedes elegir **Resource group** (recomendado: uno nuevo para limpiar todo junto al final) y **Location** (región).
4. Espera a que termine la creación (1-2 min); quedarás dentro del proyecto.

> [!NOTE]
> Requisito de permisos: rol **Foundry Account Owner** / **Foundry Owner** en la suscripción o resource group para crear el recurso. Los miembros del equipo solo necesitan **Foundry User** (se agregan en **Operate** → **Admin** → proyecto → **Add user**).

### Paso 2 — Obtener endpoint y key del proyecto

En la página **Home** del proyecto verás el **endpoint del proyecto** y la **API key** — ya no hay página "Keys and Endpoint" separada como en el recurso clásico:

- Con **Microsoft Entra ID** (`DefaultAzureCredential`, recomendado — ver tema 13 del módulo 2) **no necesitas la key**.
- Para este tutorial con el SDK de `azure-ai-textanalytics` usaremos key + endpoint por simplicidad.

Guárdalos como variables de entorno (nunca en el código):

```bash
# Windows (reinicia la consola después)
setx LANGUAGE_KEY "tu-key"
setx LANGUAGE_ENDPOINT "<endpoint copiado del Home del proyecto>"

# Linux/macOS
export LANGUAGE_KEY="tu-key"
export LANGUAGE_ENDPOINT="<endpoint copiado del Home del proyecto>"
```

### Paso 3 — Probar sin código en el playground de Foundry

Antes de programar, valida el comportamiento en [ai.azure.com](https://ai.azure.com) → **Playgrounds** → **Language playground**:

![Navegación al Language playground](https://learn.microsoft.com/en-us/azure/ai-services/language-service/named-entity-recognition/media/quickstarts/azure-ai-foundry/foundry-playground-navigation.png)

Selecciona **Extract information** → **Extract named entities** (o **Extract PII from text**), pega un texto de prueba y ejecuta. Verás las entidades resaltadas con categoría y confianza:

![Resultado de NER en el playground](https://learn.microsoft.com/en-us/azure/ai-services/language-service/named-entity-recognition/media/quickstarts/azure-ai-foundry/named-entity-recognition.png)

### Paso 4 — Instalar el SDK y armar el pipeline en Python

```bash
pip install azure-ai-textanalytics==5.3.0
```

```python
import os
from azure.ai.textanalytics import TextAnalyticsClient
from azure.core.credentials import AzureKeyCredential

client = TextAnalyticsClient(
    endpoint=os.environ["LANGUAGE_ENDPOINT"],
    credential=AzureKeyCredential(os.environ["LANGUAGE_KEY"]),
)

docs = ["Hola, soy Ana García, mi correo es ana.garcia@mail.com y vivo en Monterrey."]

# ── 1) Idioma ─────────────────────────────────────────────
idioma = client.detect_language(docs)[0]
lang = idioma.primary_language.iso6391_name          # "es"
print(f"Idioma: {lang} ({idioma.primary_language.confidence_score:.2f})")

# ── 2) Entidades (pasando el idioma detectado) ────────────
entidades = client.recognize_entities(docs, language=lang)[0]
for e in entidades.entities:
    print(f"  {e.text} -> {e.category}"
          + (f".{e.subcategory}" if e.subcategory else "")
          + f" ({e.confidence_score:.2f})")
# Ana García -> Person, Monterrey -> Location, ana.garcia@mail.com -> Email

# ── 3) PII: solo las categorías que te importan ───────────
pii = client.recognize_pii_entities(
    docs,
    language=lang,
    categories_filter=["Person", "Email"],   # equivale a piiCategories
)[0]
for e in pii.entities:
    print(f"  PII: {e.text} -> {e.category} ({e.confidence_score:.2f})")
print("Texto enmascarado:", pii.redacted_text)
# "Hola, soy **********, mi correo es ******************* y vivo en Monterrey."
```

Encadenamiento clave: la salida del paso 1 (`lang`) alimenta los pasos 2 y 3, y el `redacted_text` del paso 3 es lo único que debería llegar a tus logs/analytics.

### Paso 5 — Redacción avanzada vía REST (entityMask)

Para usar las políticas de redacción nuevas, llama el endpoint `analyze-text` directamente:

```bash
curl -X POST "$LANGUAGE_ENDPOINT/language/:analyze-text?api-version=2025-11-15-preview" \
  -H "Ocp-Apim-Subscription-Key: $LANGUAGE_KEY" -H "Content-Type: application/json" \
  -d '{
    "kind": "PiiEntityRecognition",
    "parameters": {
      "modelVersion": "latest",
      "redactionPolicies": [ { "policyKind": "entityMask" } ],
      "confidenceScoreThreshold": { "default": 0.8 }
    },
    "analysisInput": { "documents": [
      { "id": "1", "language": "es",
        "text": "Ana García llamó del 81-1234-5678 sobre su tarjeta 4111-1111-1111-1111." }
    ]}
  }'
```

Respuesta (campo clave `redactedText`):

```json
"redactedText": "[PERSON_1] llamó del [PHONENUMBER_1] sobre su tarjeta [CREDITCARDNUMBER_1]."
```

`entityMask` es ideal si el texto va a un prompt de LLM: el modelo conserva la semántica ("una persona con un teléfono") sin ver los datos reales.

### Paso 6 — Verificación

- [ ] `detect_language` devuelve `es` con confianza > 0.9 para texto en español.
- [ ] NER detecta `Person`, `Location`, `Email` con sus scores.
- [ ] `redacted_text` no contiene el nombre ni el correo originales.
- [ ] Con `categories_filter`, la ciudad (Location) NO se redacta — solo lo que listaste.

### Errores comunes del tutorial

| Síntoma | Causa → solución |
|---|---|
| `401 Access Denied` | Key incorrecta o endpoint de otro recurso → verifica Keys and Endpoint |
| Detecta mal en español | No pasaste `language` → PII asume inglés por defecto |
| Redacta de más (falsos positivos) | Sin umbral → usa `confidenceScoreThreshold` |
| Redacta de menos | Categoría no incluida en `piiCategories` → agrégala o quita el filtro |
| `429 Too Many Requests` | Límites del tier F0 → espera o sube a S |

---

## 4. Otras capacidades del mismo servicio (con la misma factura)
- **Sentiment analysis / opinion mining:** positivo/negativo/neutro por documento y por oración.
- **Key phrase extraction:** frases clave para indexar o etiquetar.
- **Summarization:** resumen extractivo/abstractivo de documentos y conversaciones.
- **CLU (Conversational Language Understanding):** intents y entities personalizados para bots.
- **Custom NER / custom text classification:** entrena categorías propias con tus etiquetas.
- **Question answering:** base de conocimiento de preguntas-respuestas.

## 5. Por qué encadenar language → entities → PII (y no al revés)
- El idioma condiciona la calidad de NER y PII (pásalo como parámetro).
- NER te dice **qué hay** en el texto (valor analítico); PII te dice **qué debes proteger** (valor de compliance). Son análisis distintos aunque se parezcan.
- Enmascarar PII al inicio del pipeline te permite usar el texto en logs, analytics o prompts de LLM sin fugas de datos.

## Regla mental para el examen
- "¿Detección/enmascarado inmediato en un string?" → **Text PII** (síncrono).
- "¿Transcripciones de call center?" → **Conversation PII** (asíncrono).
- "¿Redactar un PDF conservando el formato?" → **Document PII**.
- "¿Mantener el tipo de dato visible en el texto redactado?" → **entityMask**.
- "¿Anonimizar con datos falsos realistas?" → **syntheticReplacement** (preview).
- "¿Evitar que redacte términos legítimos de mi dominio?" → **valueExclusionPolicy** / **confidenceScoreThreshold**.

### Beneficios
Este pipeline es rápido, barato, determinista y auditable: la opción correcta cuando necesitas análisis masivo de texto con requisitos de privacidad, reservando los LLM para lo que realmente los necesita (ver siguiente tema).
