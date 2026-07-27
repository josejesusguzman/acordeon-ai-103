# Métricas de agentes y cómo usarlas

### Descripción
"Lo que no se mide, no se mejora" aplica doble a los agentes: su salida es no determinista y su costo variable. Necesitas tres familias de métricas: **calidad**, **seguridad** y **operación** — y usarlas en momentos distintos del ciclo de vida.

> [!NOTE]
> Referencias: [Evaluación de modelos](https://learn.microsoft.com/es-es/training/modules/model-catalog-evaluate/), [Observe and troubleshoot apps](https://learn.microsoft.com/es-es/training/modules/observe-troubleshoot-apps/), [Observability en Foundry](https://learn.microsoft.com/en-us/azure/ai-foundry/concepts/observability) y [Built-in evaluators](https://learn.microsoft.com/en-us/azure/ai-foundry/concepts/built-in-evaluators)

---

## 0. El marco: observabilidad = evaluación + tracing + monitoreo

Foundry organiza todo esto en tres capacidades que se complementan:

| Capacidad | Qué hace | Herramienta |
|---|---|---|
| **Evaluación** | Mide calidad/seguridad de respuestas con **evaluadores** (built-in o custom) | SDK `azure-ai-evaluation`, portal, CI/CD |
| **Tracing** | Captura el flujo de ejecución: llamadas LLM, tool calls, decisiones del agente | OpenTelemetry → Application Insights |
| **Monitoreo** | Dashboards en tiempo real: tokens, latencia, errores, scores de calidad + alertas | Azure Monitor / Foundry dashboard |

Un **evaluador** funciona como un *unit test* del agente: recibe entrada (query, response, contexto, tool calls) y devuelve un score. La mayoría son **AI-assisted** (un LLM actúa como juez con una rúbrica); otros son matemáticos (F1, BLEU). Los de escala 1–5 se convierten a **Pass/Fail** con un umbral (threshold), y siempre incluyen un campo `reason` que explica el veredicto.

---

## 1. Métricas de calidad (¿responde bien?)

### Propósito general y similitud textual

| Métrica | Qué mide | Cuándo usarla |
|---|---|---|
| **Coherence** | Fluidez lógica del texto | General |
| **Fluency** | Calidad gramatical y naturalidad | General |
| **Similarity** | Parecido semántico con respuesta esperada (juez LLM) | Con dataset etiquetado (ground truth) |
| **F1 Score** | Solapamiento de tokens respuesta vs referencia | Extracción, QA con ground truth |
| **BLEU / GLEU** | Solapamiento de n-gramas | Traducción |
| **ROUGE** | N-gramas orientado a recall | Resumen |
| **METEOR** | N-gramas con orden explícito | Traducción |

### Específicas de RAG

| Métrica | Qué mide | Nota |
|---|---|---|
| **Retrieval** | Calidad de los documentos recuperados | Diagnóstico: ¿falla la búsqueda o el modelo? |
| **Document Retrieval** | Precisión de la recuperación vs ground truth | Requiere etiquetas |
| **Groundedness** | Si la respuesta se apoya en el contexto recuperado (no alucina) | Score 1–5 con juez LLM |
| **Groundedness Pro** | Igual, pero vía servicio Content Safety | Pass/fail binario, sin desplegar modelo juez |
| **Relevance** | Si la respuesta atiende la pregunta | General |
| **Response Completeness** | Si la respuesta omite información crítica vs ground truth | Complemento de relevance |

**Regla de diagnóstico RAG:** si Groundedness es baja pero Retrieval es alta → el modelo ignora el contexto (ajusta el prompt). Si Retrieval es baja → arregla la búsqueda/índice antes de tocar el modelo.

---

## 2. Métricas específicas de agentes (ampliación)

Foundry las divide en dos prácticas: **evaluación de sistema** (¿el resultado final fue bueno?) y **evaluación de proceso** (¿cada paso intermedio fue correcto?).

### Evaluación de sistema (resultado end-to-end)

| Evaluador | Pregunta que responde | Salida |
|---|---|---|
| **Intent Resolution** | ¿Entendió la intención del usuario? | 1–5 → Pass/Fail |
| **Task Adherence** | ¿Siguió sus instrucciones/reglas del system message? | Pass/Fail |
| **Task Completion** | ¿Completó la tarea con un entregable usable? | Pass/Fail |
| **Task Navigation Efficiency** | ¿Tomó la secuencia óptima de pasos? (compara vs trayectoria esperada) | Pass/Fail + precision/recall/F1 |
| **Customer Satisfaction** | ¿Qué tan satisfecho quedaría el usuario? (6 dimensiones) | Likert 1–5, nivel conversación |

### Evaluación de proceso (los tool calls, paso a paso)

| Evaluador | Pregunta que responde |
|---|---|
| **Tool Call Accuracy** | ¿Hizo las llamadas correctas con parámetros correctos, sin redundancia? (visión global) |
| **Tool Selection** | ¿Eligió las tools correctas y solo las necesarias? |
| **Tool Input Accuracy** | ¿Los parámetros son correctos? (tipo, formato, requeridos, sin extras, valores apropiados) |
| **Tool Output Utilization** | ¿Usó bien el resultado de la tool en su razonamiento y respuesta? |
| **Tool Call Success** | ¿Las tools se ejecutaron sin errores técnicos (timeouts, excepciones)? |

**Cadena de diagnóstico de un agente con tools:** ¿entendió la intención? (Intent Resolution) → ¿eligió la tool correcta? (Tool Selection) → ¿con parámetros correctos? (Tool Input Accuracy) → ¿la tool funcionó? (Tool Call Success) → ¿usó el resultado? (Tool Output Utilization) → ¿terminó la tarea respetando reglas? (Task Completion + Task Adherence). Cada evaluador aísla un eslabón: cuando algo falla, sabes exactamente dónde.

**Formato de entrada:** los evaluadores de agentes consumen `query` y `response` como arrays de mensajes estilo OpenAI (roles `system`/`user`/`assistant`/`tool`, con `tool_call` y `tool_result`), más `tool_definitions` (schema de las funciones disponibles). Nivel de evaluación: `turn` (respuesta individual, default) o `conversation` (conversación completa).

---

## 3. Métricas de seguridad (¿responde sin daño?)

| Evaluador | Qué detecta |
|---|---|
| **Hate and Unfairness** | Contenido discriminatorio o de odio |
| **Sexual / Violence / Self-Harm** | Contenido dañino en salidas |
| **Protected Materials** | Uso no autorizado de contenido con copyright |
| **Indirect Attack (XPIA)** | Si cayó ante prompt injection **indirecta** inyectada en el contexto recuperado (RAG) |
| **Code Vulnerability** | Fallas de seguridad en código generado |
| **Ungrounded Attributes** | Atributos inferidos/inventados sobre el usuario |
| **Prohibited Actions** | Si el agente ejecuta acciones explícitamente prohibidas |
| **Sensitive Data Leakage** | Fugas de información sensible / PII |

- Se reportan como **tasa de defectos** (% de salidas que cruzan el umbral de severidad) sobre un dataset adversario.
- El **AI Red Teaming Agent** (framework PyRIT) automatiza ataques complejos (jailbreaks, inyecciones) antes del release y de forma **programada en producción**; se recomienda con human-in-the-loop.

---

## 4. Métricas operativas (¿funciona como software?)

- **Latencia** (p50/p95, tiempo al primer token en streaming).
- **Tokens y costo** por conversación (prompt + completion).
- **Tasa de errores** (content_filter, rate limit 429, timeouts de tools).
- **Tasa de fallback/escalamiento a humano** y **frecuencia de citación** (en RAG).
- **Satisfacción** (thumbs up/down, CSAT).
- Se capturan con **tracing** (OpenTelemetry → Application Insights) por cada run del agente; el dashboard de Foundry las combina con scores de calidad y permite **alertas de Azure Monitor** cuando una salida cruza umbrales o produce contenido dañino.

---

## 5. Cómo usarlas en el ciclo de vida (3 etapas)

```text
1) Selección de modelo:   benchmarks del catálogo + evaluación con tus propios datos
                          → comparar calidad/costo/seguridad entre modelos candidatos
2) Pre-producción:        evaluación batch (calidad + agente) por cada cambio de prompt/modelo
                          + evaluación de seguridad + red teaming → GATE del pipeline CI/CD
3) Producción:            tracing + métricas operativas
                          + evaluación CONTINUA sobre muestra del tráfico real
                          + evaluación PROGRAMADA con dataset fijo (detecta drift)
                          + red teaming programado + alertas de Azure Monitor
Mejora:                   conversaciones mal calificadas → nuevos casos del dataset de evaluación
                          (análisis de clusters de fallas → optimizar → re-evaluar)
```

### Ejemplo: evaluación batch con azure-ai-evaluation

```python
from azure.ai.evaluation import evaluate, GroundednessEvaluator, RelevanceEvaluator

resultado = evaluate(
    data="preguntas_prueba.jsonl",           # {query, context, response, ground_truth}
    evaluators={
        "groundedness": GroundednessEvaluator(model_config),
        "relevance": RelevanceEvaluator(model_config),
    },
)
print(resultado["metrics"])   # promedios por métrica → compara contra tu umbral
```

### Ejemplo de salida de un evaluador de agente

```json
{
  "metric": "intent_resolution",
  "label": "pass",
  "score": 4,
  "threshold": 3,
  "reason": "El agente identificó correctamente la intención de reservar un vuelo",
  "passed": true
}
```

### Combinaciones recomendadas por escenario

| Escenario | Evaluadores sugeridos |
|---|---|
| App RAG | Retrieval + Groundedness + Relevance + seguridad |
| Agente con tools | Tool Call Accuracy + Task Adherence + Intent Resolution + seguridad |
| Traducción | BLEU + METEOR + Fluency + Coherence |
| Cualquier app | + evaluadores de riesgo (hate, sexual, violence, self-harm) |
| Criterios propios | **Rubric evaluator** (rúbrica ponderada con juez LLM) o **custom evaluators** |

---

## 6. Errores comunes

- Medir solo calidad y descubrir el costo en la factura.
- Evaluar una vez y nunca más (cada cambio de prompt es un release).
- Usar promedios que esconden el 5% de respuestas desastrosas: revisa distribuciones y peores casos.
- Evaluar solo el resultado final del agente: sin evaluación de **proceso** (tool calls) no sabrás *dónde* se rompió la cadena.
- Confiar ciegamente en el juez LLM: revisa muestras de sus veredictos (`reason`) y calibra los umbrales.
- Evaluar sin dataset adversario: la seguridad no se mide con tráfico "amable".

---

## 7. Tutorial: ver y usar las métricas en el portal de Foundry

> [!NOTE]
> Las capturas provienen de la documentación oficial de Microsoft Learn: [Run evaluations from the portal](https://learn.microsoft.com/en-us/azure/ai-foundry/how-to/evaluate-generative-ai-app), [View evaluation results](https://learn.microsoft.com/en-us/azure/ai-foundry/how-to/evaluate-results) y [Monitor agents dashboard](https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/how-to-monitor-agents-dashboard).

### Requisitos previos
Un proyecto de Foundry con rol **Foundry User**, un agente (o modelo/dataset a evaluar) y una conexión Azure OpenAI con un modelo GPT desplegado (p. ej. `gpt-4.1-mini`) que actuará como **juez** en las evaluaciones AI-assisted.

Entra a [ai.azure.com](https://ai.azure.com) y verifica que el toggle **New Foundry** esté activado:

![Toggle New Foundry](https://learn.microsoft.com/en-us/azure/foundry/media/version-banner/new-foundry.png)

### Parte A — Crear y ejecutar una evaluación (wizard del portal)

Puedes iniciar desde varios lugares: panel izquierdo **Evaluation** → **Create**, la pestaña **Evaluation** de un modelo o agente, o desde el playground del agente (**Metrics** → **Run full evaluation**).

**Paso 1 — Target:** elige qué evaluar: **Agent** (salida generada por tu agente), **Model** (completions de un modelo), **Dataset** (salidas ya generadas, en CSV/JSONL) o **Traces** (interacciones ya capturadas en Application Insights, filtradas por agente y rango de fechas).

**Paso 2 — Scope** (solo Agent/Dataset): **Full conversations** (conversaciones multi-turno completas → satisfacción, task completion) o **Individual turns** (respuestas individuales → tool selection, calidad por turno, debugging fino).

**Paso 3 — Fuente de datos:**

- **Simulated data:** genera conversaciones sintéticas corriendo tu agente contra escenarios de un dataset (eliges el modelo que simula al usuario, nº de conversaciones por escenario 1–5 y turnos máximos 1–50). Ideal antes del despliegue.

  ![Diálogo de simulación con preview del dataset](https://learn.microsoft.com/en-us/azure/foundry/media/observability/simulation-dataset-preview.png)

- **Existing conversations:** muestrea conversaciones reales (1–100) por rango de fechas — para monitorear producción.
- **Existing dataset** (CSV/JSONL), **Synthetic data** (queries generadas por IA) o **Existing traces**.

**Paso 4 — Configure agents** (solo Agent): puedes modificar el system prompt para el experimento y definir cómo se pasa cada fila del dataset al agente (default: `{{item.query}}`).

**Paso 5 — Field mapping** (con datos existentes): mapea las columnas de tu dataset a los campos que esperan los evaluadores — `query`* y `response`* obligatorios; `context`, `ground_truth`, `tool_calls`, `tool_definitions` opcionales. El portal intenta mapear automáticamente; asigna manualmente lo que quede como *Unassigned*.

**Paso 6 — Testing criteria:** selecciona los evaluadores (los del tema: agente, calidad, seguridad). El portal preselecciona según target/scope — p. ej. para *Full conversations*: Customer Satisfaction, Task Completion, Coherence, Groundedness. Puedes agregar **custom evaluators**.

**Paso 7 — Review + Submit:** nombra la evaluación, revisa la configuración y envía. El run tarda unos minutos; su estado aparece en **Evaluation** (In Progress / Completed / Partial / Failed).

### Parte B — Ver e interpretar resultados

1. Panel izquierdo → **Evaluation** → selecciona el run. La página de detalles muestra target, dataset (descargable como CSV), estado, **tokens de evaluación vs tokens del target** y el score agregado por evaluador:

   ![Lista de runs con scores por evaluador](https://learn.microsoft.com/en-us/azure/foundry/media/observability/evaluation-runs.png)

2. Pasa el cursor sobre una celda de score para ver el desglose de tokens y contexto adicional:

   ![Tooltip al hacer hover sobre un score](https://learn.microsoft.com/en-us/azure/foundry/media/observability/evaluation-runs-hover.png)

3. Haz clic en el nombre del run para ver los **resultados fila por fila**: query, response, ground truth, score y la **explicación del juez** (`reason`) — aquí es donde revisas los peores casos, no solo el promedio.

4. **Comparar versiones:** selecciona 2+ runs → **Compare**. La vista lado a lado usa **t-testing estadístico** con código de colores: `ImprovedStrong` (p≤0.001 en la dirección deseada), `ImprovedWeak` (0.001<p≤0.05), `DegradedStrong/Weak` (empeoró) e `Inconclusive` (muestra insuficiente o p≥0.05). Hover en cada celda muestra tamaño de muestra y p-value. Así decides si un cambio de prompt mejoró de verdad o fue ruido.

### Parte C — Monitorear en producción (Agent Monitoring Dashboard)

Requiere un recurso de **Application Insights** conectado al proyecto (se configura al activar tracing).

1. En la navegación superior selecciona **Build** → tu agente → pestaña **Monitor**. Verás tarjetas resumen arriba y gráficas detalladas abajo (scores de evaluación, tasa de éxito de runs, tokens en el tiempo):

   ![Dashboard de monitoreo del agente](https://learn.microsoft.com/en-us/azure/foundry/media/observability/how-to-monitor-agents-dashboard/foundry-metrics-dashboard.png)

   Señales de alerta al interpretar: latencia > 10 s (throttling, tools lentas), run success rate < 95% (investigar runs fallidos), tokens altos (prompts/respuestas verbosas).

2. Con el **ícono de engranaje** abre Monitor Settings para activar las 4 piezas de la etapa de producción del ciclo de vida:

   ![Panel de configuración de monitoreo](https://learn.microsoft.com/en-us/azure/foundry/media/observability/how-to-monitor-agents-dashboard/monitor-settings-panel.png)

   | Setting | Qué hace |
   |---|---|
   | **Continuous evaluation** | Evalúa muestras del tráfico real (eliges evaluadores y sample rate) |
   | **Scheduled evaluations** | Corre evaluaciones programadas con dataset fijo → detecta drift |
   | **Red team scans** | Ataques adversarios programados (fugas, acciones prohibidas) |
   | **Alerts** | Alertas por latencia, tokens, scores de evaluación o hallazgos de red team |

3. Genera tráfico al agente y vuelve a **Monitor**: las gráficas de evaluación mostrarán scores del rango de tiempo seleccionado. (Vía SDK: `project_client.evaluation_rules.create_or_update(...)` con un `EvaluationRule` sobre `RESPONSE_COMPLETED`, límite default de 100 runs/hora.)

### Parte D — Evaluación rápida en el playground

El **agents playground** evalúa cada respuesta en vivo: botón **Metrics** (arriba a la derecha) para elegir qué evaluadores correr por turno. Útil mientras iteras el prompt, antes de montar una evaluación batch. (Nota: está activado por defecto y se factura por consumo; desmarca los evaluadores si no lo quieres.)

![Métricas en el playground de agentes](https://learn.microsoft.com/en-us/azure/foundry/media/observability/agent-playground-evaluation-metrics.png)

### Si algo no aparece

| Síntoma | Causa probable → acción |
|---|---|
| Run se queda en pending | Carga del servicio o falta de quota del modelo juez → refresca/reenvía |
| Métricas faltantes | No se seleccionaron al crear → re-ejecuta con los evaluadores requeridos |
| Métricas de seguridad en cero | Categoría deshabilitada o modelo no soportado |
| Dashboard vacío | Sin tráfico reciente, rango de tiempo incorrecto o retraso de ingesta → amplía el rango y refresca |
| Errores de autorización en Monitor | Falta RBAC en Application Insights/Log Analytics (rol Log Analytics Reader) |

### Beneficios
Con las tres familias de métricas puedes responder las tres preguntas que importan: ¿responde bien?, ¿es seguro?, ¿es sostenible en costo y latencia? — y detectar cuál de las tres se rompió cuando algo falla. La división sistema/proceso de los evaluadores de agentes convierte además el debugging en algo quirúrgico: cada eslabón de la cadena tiene su métrica.
