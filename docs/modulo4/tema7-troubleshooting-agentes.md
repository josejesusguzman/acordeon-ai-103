# Troubleshooting de agentes: síntomas, causas y remedios

### Descripción
Depurar un agente es distinto a depurar código: el "bug" puede estar en el prompt, el modelo, las tools, el retrieval, los filtros o la infraestructura. Esta guía mapea **síntoma → causas probables → cómo diagnosticar → remedio**, apoyada en tracing y evaluadores.

> [!NOTE]
> Referencias: [Observe and troubleshoot your apps](https://learn.microsoft.com/es-es/training/modules/observe-troubleshoot-apps/) y [Agent tracing overview](https://learn.microsoft.com/en-us/azure/foundry/observability/concepts/trace-agent-concept)

---

## 1. Herramienta #1: tracing (observa antes de adivinar)

Habilita tracing (OpenTelemetry → Application Insights / Foundry portal): cada *run* muestra los pasos del agente en orden — mensajes, tool calls con argumentos y resultados, tokens, reintentos y latencia por paso. El 80% del troubleshooting es leer el trace.

### Conceptos que necesitas para leer un trace

| Concepto | Qué es | Para qué te sirve |
|---|---|---|
| **Trace** | El viaje completo de una petición por el agente | El "caso" que investigas |
| **Span** | Una operación individual (llamada al LLM, tool call), anidable | Localizar EN QUÉ paso se rompió |
| **Attributes** | Metadata clave-valor del span (`tool.call.arguments`, `tool.call.results`) | Ver exactamente qué recibió/devolvió cada pieza |
| **Semantic conventions** | Nombres estándar OTel para GenAI (`invoke_agent`, `execute_tool`, `execute_task`) | Traces consistentes entre frameworks (Agent Framework, LangGraph, OpenAI Agents SDK) |

En sistemas **multi-agente**, las convenciones extienden esto: spans de `agent_to_agent_interaction` (comunicación entre agentes), `agent_planning` (planeación interna) y `agent.state.management` (memoria/contexto) — puedes rastrear una respuesta mala hasta el agente y el paso exacto que la introdujo.

### Setup mínimo y dónde ver los traces
- Proyecto de Foundry con **Application Insights conectado** + rol **Log Analytics Reader** para verlos.
- Se ven en el portal de Foundry (por run) y en Application Insights (consultas KQL, retención/sampling según tu config — el volumen cuesta).
- ¿No aparecen traces? Verifica: App Insights conectado al proyecto, permisos de consulta, e instrumentación en tu código si usas framework externo.

> [!IMPORTANT]
> Los traces capturan prompts, salidas y argumentos de tools → pueden contener **PII y secretos**. Redacta antes de exportar (el pipeline PII del módulo 3 sirve exactamente para esto) y trata la telemetría con los mismos controles de acceso que tus logs.

## 2. Herramienta #2: evaluadores como instrumento de diagnóstico

El trace te dice *qué pasó*; los evaluadores del tema 12 (módulo 2) te dicen *qué tan mal* y *dónde sistemáticamente*. La cadena de diagnóstico de un agente con tools:

```text
¿Entendió? (Intent Resolution) → ¿Eligió bien la tool? (Tool Selection)
  → ¿Parámetros correctos? (Tool Input Accuracy) → ¿La tool funcionó? (Tool Call Success)
    → ¿Usó el resultado? (Tool Output Utilization) → ¿Terminó respetando reglas? (Task Completion + Adherence)
```

Corre la evaluación sobre tus runs fallidos: el evaluador que repruebe señala la capa. El **análisis de clusters** de Foundry agrupa fallas similares — si 40 conversaciones fallan igual, es un bug sistemático, no un caso raro. Correlaciona run IDs de evaluación con traces para ver calidad y ejecución en una sola vista.

---

## 3. Tabla de síntomas

| Síntoma | Causas probables | Remedio |
|---|---|---|
| **Alucina datos de la empresa** | No busca en la knowledge base; instrucciones vagas | Instrucciones: "SIEMPRE busca antes de responder, NUNCA respondas de memoria" + verificar en el trace que la tool de retrieval se llama |
| **Responde "no tengo información" a preguntas que SÍ están en los docs** | Retrieval falla: mal chunking, falta híbrido/semántico, docs no indexados | Ver caso profundo A |
| **No usa la tool correcta / no usa tools** | Descripción de la tool pobre o ambigua; demasiadas tools | Ver caso profundo B |
| **Llama tools con argumentos inválidos** | Esquema poco estricto; nombres confusos | Tipos/enums estrictos en el schema, validación dentro de la tool con mensajes de error útiles (el agente reintenta mejor) |
| **Se queda en loop llamando tools** | Tool devuelve errores crípticos; objetivo imposible | Ver caso profundo C |
| **Respuestas lentas** | Modelo grande innecesario; contexto gigante; tools lentas; sin streaming | Trace: identifica el span lento; modelo menor para pasos simples; recorta contexto/historial; paraleliza tools; streaming en UX |
| **Error 429 (rate limit)** | Cuota TPM insuficiente; picos | Retry con backoff exponencial, aumentar cuota/PTU, balancear entre deployments |
| **Error content_filter** | Prompt o respuesta dispara guardrails | Revisa categorías/severidad; el mensaje dice si bloqueó entrada o salida; ajusta umbral o usa modo *annotate* si es falso positivo; maneja el error con mensaje amable |
| **Cae ante prompt injection indirecta** | Contenido malicioso llegó vía documentos recuperados (RAG) | Evaluador **Indirect Attack (XPIA)** + red teaming; separa instrucciones de datos en el prompt; guardrails |
| **Respuestas inconsistentes entre corridas** | Temperatura alta; instrucciones ambiguas | `temperature` baja; instrucciones explícitas; structured outputs |
| **Se degradó "solo" sin cambios tuyos** | Cambio de versión del modelo; drift de datos | Fija versiones del modelo; evaluación programada con dataset fijo (detecta drift); compara runs con t-test |
| **Multi-agente: la respuesta final es mala** | Un sub-agente falló o el handoff perdió contexto | Spans `agent_to_agent_interaction`: localiza QUÉ agente introdujo el error; evalúa cada agente por separado |
| **Costos disparados** | Historial completo en cada llamada; modelo caro para todo | Trace de tokens por span; truncar/resumir historial; mezcla de modelos |
| **Auth falla en producción (local funcionaba)** | Managed identity sin roles RBAC | Asigna rol al recurso (p. ej. *Foundry User* / *Cognitive Services User*); revisa tema 13 del módulo 2 |
| **Tool MCP/OpenAPI da 401** | Conexión con key vieja; falta `securitySchemes`; audience equivocado | Actualiza la project connection; revisa el spec; verifica el audience de la managed identity |
| **Responde a temas fuera de alcance** | Sin límites en instrucciones | Define alcance y fallback ("si preguntan otra cosa, redirige a…") + evaluación de task adherence |

---

## 4. Casos profundos (walkthroughs)

### Caso A — "No encuentra lo que SÍ está en los docs" (retrieval)

1. **Trace:** ¿se llamó la tool de búsqueda? ¿con qué query? (a menudo el agente reformuló mal la pregunta).
2. **Prueba la query directo contra el índice** (portal de AI Search o SDK): ¿regresan los chunks correctos?
   - No regresan → problema de **ingesta**: ¿el indexer corrió? ¿el documento está? ¿el chunking partió la respuesta en dos chunks?
   - Regresan pero abajo → problema de **ranking**: activa búsqueda híbrida + semantic ranker; revisa que el embedding de consulta use el MISMO modelo que la ingesta.
3. **Ajusta y re-evalúa** con el evaluador Retrieval/Groundedness (regla del tema 6: si Retrieval es bajo, arregla la búsqueda antes de tocar el prompt).

### Caso B — "No usa la tool correcta" (descripciones)

El modelo elige tools SOLO por sus descripciones. Compara:

```python
# ❌ Pobre: el modelo no sabe cuándo usarla
"get_data": "Obtiene datos"

# ✅ Rica: cuándo usarla, qué recibe, qué devuelve
"get_invoice_status": """Consulta el estado de UNA factura por su folio.
Úsala cuando el usuario pregunte por el estado, pago o fecha de una factura específica.
Parámetro: folio (formato INV-XXXXX). Devuelve: estado, monto, fecha de pago."""
```

Además: reduce el número de tools (más de ~10-15 degrada la selección), usa nombres verbales inequívocos, y agrega ejemplos de uso en las instrucciones del agente. Diagnóstico sistemático: evaluador **Tool Selection**.

### Caso C — "Se queda en loop"

1. **Trace:** ¿qué devuelve la tool en cada iteración? El patrón típico: la tool falla con un error críptico ("Error 500"), el agente no entiende y reintenta igual.
2. **Remedio en la tool:** errores **accionables** ("folio no encontrado; verifica el formato INV-XXXXX") — el agente corrige en vez de repetir.
3. **Remedio en el agente:** límite de iteraciones (max steps/turns), e instrucciones para rendirse con gracia ("si la tool falla 2 veces, informa al usuario").
4. **Revisa contradicciones:** instrucciones que exigen algo que ninguna tool puede lograr producen loops de búsqueda infinita.

---

## 5. Metodología (checklist de diagnóstico)

1. **Reproduce** con la conversación exacta (guarda thread/run IDs).
2. **Lee el trace completo:** ¿qué decidió el agente en cada span? ¿qué devolvieron las tools?
3. **Aísla la capa:** ¿modelo (razonó mal)?, ¿prompt (instrucción ambigua)?, ¿tool (dato malo)?, ¿retrieval (contexto irrelevante)?, ¿infra (429/timeout)?
4. **Prueba la capa sola:** query directa al índice, tool llamada a mano, prompt en el playground.
5. **Corrige UNA cosa y re-evalúa** con tu dataset (evita arreglar un caso y romper diez — la comparación de runs con t-test del tema 12 te dice si de verdad mejoró).
6. **Agrega el caso al dataset de evaluación** para que no regrese (regresión cubierta).

## 6. Errores de plataforma comunes (rápido)

| Error | Causa típica → acción |
|---|---|
| `401/403` | Key inválida o falta rol RBAC → IAM del recurso; con MI verifica el rol y su propagación (~5 min) |
| `404 DeploymentNotFound` | Nombre del **deployment** mal escrito (¡no es el nombre del modelo!) |
| `408/timeout` | Tools lentas → sube timeout, hazlas async, o divide el trabajo |
| `429` | Rate limit → backoff exponencial, cuota, PTU |
| `InvalidRequestError` (contexto) | Excediste la ventana → recorta/resume historial |
| `content_filter` | Entrada o salida bloqueada → el mensaje dice cuál; ajusta filtro o reformula |

## 7. Prevención (que no truene a las 3 a.m.)

- **Límites duros:** max steps por run, timeouts por tool, presupuesto de tokens por conversación.
- **Retry con backoff + circuit breaker** en tools que llaman APIs externas.
- **Evaluación continua** sobre muestra de tráfico real + **alertas** de Azure Monitor (latencia, tokens, scores, hallazgos de red team) — el dashboard del tema 12 es tu detector de humo.
- **Versiones fijadas** de modelo y prompts versionados: cada cambio de prompt es un release con su evaluación batch previa.
- **Red teaming programado:** los ataques nuevos aparecen solos; tus defensas no.

### Beneficios
Con tracing + evaluadores + esta tabla pasas de "el agente se porta raro" a hipótesis concretas y verificables — depuras agentes con el mismo rigor con el que depuras software, y cada bug resuelto se vuelve un caso de regresión permanente.
