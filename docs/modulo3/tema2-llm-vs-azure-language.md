# Cuándo usar un modelo LLM y cuándo solo Azure AI Language

### Descripción
Un LLM "puede" hacer casi todo lo que hace Azure AI Language… a 10-100× el costo, con más latencia y sin garantías deterministas. La habilidad profesional (y de examen) es saber cuándo basta el servicio especializado y cuándo se justifica el LLM.

> [!NOTE]
> Referencias: [Analyze text with Azure AI Language](https://learn.microsoft.com/es-es/training/modules/analyze-text-ai-language/) y [Develop a text analysis agent with the Azure Language MCP server](https://learn.microsoft.com/es-es/training/modules/develop-text-analysis-agent-language-mcp/)

---

## 1. Los dos contendientes (qué son técnicamente)

| | Azure AI Language | LLM (GPT-4.1, etc.) |
|---|---|---|
| **Tipo de modelo** | Modelos especializados pre-entrenados, uno por tarea (NER, PII, sentimiento…) | Modelo generativo de propósito general |
| **Modelo de cobro** | Por **registro de texto** (bloques de ~1,000 caracteres) | Por **tokens** de entrada + salida |
| **Salida** | Estructurada: categorías, offsets, confidence scores | Texto libre (estructurable con esfuerzo: JSON mode, structured outputs) |
| **Comportamiento** | Determinista: misma entrada → misma salida | Estocástico: misma entrada → salidas que varían |
| **Superficie de ataque** | Mínima: no "conversa", no hay prompt que inyectar | Prompt injection, jailbreaks, alucinaciones |

---

## 2. Aspectos clave

1. **Azure AI Language gana cuando:**
   - La tarea es **estándar y cerrada**: idioma, sentimiento, NER, PII, key phrases, resumen.
   - Procesas **volumen masivo** (miles/millones de documentos): el costo por transacción es una fracción del costo por tokens.
   - Necesitas **determinismo y auditabilidad**: mismas entradas → mismas salidas, con scores de confianza. Clave en compliance (PII).
   - Requieres **baja latencia** estable.
   - Los datos son sensibles y quieres minimizar superficie: un clasificador especializado no "conversa" ni puede ser jailbreakeado.
   - Texto **clínico/médico**: **Text Analytics for Health** extrae diagnósticos, medicamentos y síntomas con categorías reguladas.

2. **El LLM gana cuando:**
   - La tarea requiere **comprensión profunda o razonamiento**: responder preguntas abiertas, seguir instrucciones complejas, sintetizar múltiples documentos.
   - Necesitas **generación**: redactar, reescribir, traducir con estilo, resumir con enfoque específico.
   - Las **categorías cambian seguido** o no tienes datos etiquetados: con un LLM defines categorías en el prompt (zero-shot), sin entrenar.
   - Es **conversacional**: chatbots con contexto, agentes con tools.
   - Entrada **multimodal** (texto + imagen).

3. **Comparación por criterio:**

| Criterio | Azure AI Language | LLM |
|---|---|---|
| Costo a escala | ✅ Fracción del costo por tokens | ❌ Crece linealmente con tokens |
| Latencia | ✅ Baja y estable (ms) | ⚠️ Variable (segundos, depende de tokens de salida) |
| Determinismo | ✅ Reproducible + confidence scores | ❌ Estocástico |
| Flexibilidad de tarea | ❌ Solo tareas predefinidas | ✅ Cualquier tarea describible en el prompt |
| Categorías sin dataset | ⚠️ Custom NER/classification requiere etiquetas | ✅ Zero/few-shot en el prompt |
| Razonamiento/síntesis | ❌ | ✅ |
| Generación de texto | ❌ (solo summarization) | ✅ |
| Riesgo de seguridad | ✅ Mínimo | ⚠️ Injection/alucinación → requiere guardrails |

---

## 3. Tabla de decisión

| Tarea | Recomendación |
|---|---|
| Enmascarar PII en logs (millones/día) | Azure AI Language (PII) |
| Sentimiento de reseñas a escala | Azure AI Language |
| Extraer personas/fechas/montos estándar | Azure AI Language (NER) |
| Extraer diagnósticos/medicamentos de notas clínicas | Text Analytics for Health (Language) |
| Clasificar en categorías propias CON dataset etiquetado | Custom text classification (Language) |
| Clasificar en categorías que cambian cada mes SIN dataset | LLM (zero/few-shot) |
| Responder preguntas sobre documentos | LLM + RAG |
| Redactar respuesta personalizada al cliente | LLM |
| Bot con intents fijos y acciones deterministas | CLU (Language) |
| Asistente conversacional abierto | LLM / agente |
| Resumen con enfoque específico ("resume para un CFO") | LLM |
| Extracción de campos con formato exótico o razonamiento ("¿cuál es el monto NETO después del descuento?") | LLM con structured outputs |

---

## 4. Zona gris y matices (donde el examen pone trampas)

- **La frontera se mueve:** Microsoft está empujando las tareas *generativas* hacia los LLMs. En el propio servidor MCP de Language, capacidades como sentiment, summarization y key phrases se marcan ya como legado para apps existentes — las cuatro tools de primera clase son **Language Detection, NER, PII Redaction y Text Analytics for Health** (las de valor determinista/compliance).
- **Ciclo de vida del modelo:** Language versiona sus modelos (`modelVersion: latest` o fija) con ventanas de retiro documentadas; los LLM también se retiran, pero además su *comportamiento* puede cambiar entre versiones — para pipelines auditables, fija versiones en ambos.
- **Punto medio — SLMs:** modelos pequeños (familia Phi) dan razonamiento ligero a costo intermedio; útiles cuando Language se queda corto pero GPT-4.1 es demasiado.
- **No confundir con Translator:** traducción literal a escala → **Azure AI Translator** (servicio dedicado); traducción con estilo/tono → LLM.
- **PII + LLM no compiten, se encadenan:** el caso más común en producción es Language *protegiendo* al LLM (ver patrón híbrido).

---

## 5. El patrón híbrido (lo mejor de ambos)

```text
Texto ──> Language: PII redaction (proteger datos)
           └─> Language: idioma + entidades (metadatos baratos)
                └─> LLM: solo los casos que requieren razonamiento/generación
```

- Ejemplo real: contact center que usa Language para sentimiento y PII en el 100% de llamadas, y el LLM solo para resumir/redactar en el 10% que lo necesita.
- Con `entityMask` (tema 1), el LLM recibe `[PERSON_1] llamó por su tarjeta [CREDITCARDNUMBER_1]`: conserva la semántica sin ver datos reales.

### El agente que usa Language como tool: servidor MCP

Azure AI Language expone sus capacidades como **servidor MCP remoto**, de modo que un agente puede llamarlas como tools — el LLM orquesta, el servicio especializado ejecuta:

```text
https://{recurso-foundry}.cognitiveservices.azure.com/language/mcp?api-version=2025-11-15-preview
```

Cómo funciona (*dynamic tool discovery*): al conectar el servidor MCP, el agente recibe el catálogo de tools con sus descripciones — no necesitas escribir lógica de ruteo. Flujo: el usuario pregunta → el modelo del agente decide qué tool(s) llamar (p. ej. "¿en qué idioma está este artículo y qué personas menciona?" → Language Detection **y** NER en el mismo turno) → el servidor MCP ejecuta con Azure Language → el agente redacta la respuesta con los resultados.

| Tool del servidor MCP | Qué hace |
|---|---|
| Language Detection | Identifica el idioma del texto |
| Named Entity Recognition | Personas, lugares, organizaciones, fechas, cantidades |
| PII Redaction | Detecta y enmascara datos personales |
| Text Analytics for Health | Entidades médicas de texto clínico |

Ventaja de mantenimiento: las tools se actualizan en el servidor sin tocar el agente. También existe versión **local** del servidor MCP ([samples](https://github.com/Azure-Samples/ai-language-samples)).

---

## 6. Regla del costo
Si puedes escribir la tarea como "clasificar/extraer con categorías conocidas", el servicio especializado casi siempre es más barato, rápido y estable. Si la tarea empieza con "entiende y decide/redacta…", es LLM.

## Regla mental para el examen
- "¿Millones de documentos, tarea estándar, presupuesto?" → **Azure AI Language**.
- "¿Compliance/auditoría/PII?" → **Language** (determinista) — y si un LLM participa, Language lo protege ANTES.
- "¿Categorías nuevas cada mes, sin datos etiquetados?" → **LLM zero-shot**.
- "¿Texto clínico?" → **Text Analytics for Health**.
- "¿Un agente que necesita análisis de texto como habilidad?" → **Language MCP server** como tool.
- "¿Generar/razonar/conversar?" → **LLM**.

### Beneficios
Usar Language para lo repetitivo y el LLM para lo inteligente reduce costos en un orden de magnitud, mejora latencia y deja el comportamiento crítico (privacidad) en componentes deterministas.
