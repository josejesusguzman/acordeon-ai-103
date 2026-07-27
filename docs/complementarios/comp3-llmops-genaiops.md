# Tema Complementario 3: LLMOps / GenAIOps — DevOps para aplicaciones de IA generativa

### Descripción

LLMOps (o GenAIOps) es aplicar disciplina DevOps a apps con LLM. La diferencia con MLOps clásico: no entrenas el modelo, pero versionas **prompts**, evalúas salidas no deterministas y monitoreas calidad además de uptime.

Suena a un cambio menor. No lo es. Tres propiedades rompen el toolchain de software tradicional:

1. **No determinismo.** El mismo input puede producir salidas distintas. "Funciona en mi máquina" deja de ser una afirmación verificable, y un test que pasa una vez no prueba nada.
2. **No hay ground truth binaria.** No existe `assertEquals` para "¿esta respuesta es buena?". La corrección es un juicio, y automatizar ese juicio es en sí mismo un problema de ingeniería.
3. **El sistema cambia sin que tú lo cambies.** El proveedor actualiza el modelo, retira una versión, ajusta un filtro de contenido. Tu código está congelado en Git y tu comportamiento en producción se movió igual.

LLMOps es el conjunto de prácticas que hace operable un sistema con esas tres propiedades. La consecuencia práctica: **la evaluación deja de ser QA y se vuelve infraestructura**.

---

### Qué cambia respecto a MLOps clásico

| Dimensión | MLOps clásico | LLMOps / GenAIOps |
|---|---|---|
| Artefacto principal | Modelo entrenado (pesos) | Prompt + configuración + contexto |
| Ciclo de iteración | Días o semanas (reentrenar) | Minutos (editar un prompt) |
| Quién itera | Data scientists | Ingenieros, PMs, expertos de dominio |
| Test | Métricas sobre test set fijo (accuracy, F1) | Evaluadores sobre casos abiertos, muchos con LLM-as-a-judge |
| Determinismo | Alto (misma entrada → misma salida) | Bajo por diseño |
| Origen del drift | Cambian los datos de entrada | Cambian los datos **y el modelo del proveedor** |
| Costo dominante | Entrenamiento (CAPEX puntual) | Inferencia (OPEX continuo, por token) |
| Riesgo característico | Degradación silenciosa de precisión | Alucinación, fuga de datos, prompt injection, factura desbocada |

> [!NOTE]
> No son disciplinas rivales. Si haces fine-tuning, RAG con re-indexación o clasificadores auxiliares, necesitas ambas. LLMOps es la capa que se agrega, no la que sustituye.

---

### Aspectos Clave

#### 1. El prompt es código (y los seis artefactos versionables)

- Versiona prompts e instrucciones en Git junto a la app, nunca hardcodeados dentro de una función ni pegados en un campo de la consola del proveedor.
- Cada cambio de prompt es un **release**: pasa por PR, evaluación y despliegue gradual. Si un cambio de prompt no puede romper producción, es que no estás usando bien el prompt.
- Guarda prompts como archivos separados (YAML/Jinja/`.prompt`) con metadatos: modelo objetivo, versión, autor, fecha, resultados de la última evaluación.

**Los seis artefactos que determinan el comportamiento.** Un cambio en cualquiera puede alterar la salida; si no registras los seis en cada release, no puedes reproducir un incidente:

| # | Artefacto | Qué versionar exactamente |
|---|---|---|
| 1 | **Prompt** | Sistema, usuario, few-shot examples, plantillas |
| 2 | **Modelo** | Nombre **y** versión/snapshot exacto del deployment, no el alias `latest` |
| 3 | **Configuración de inferencia** | `temperature`, `top_p`, `max_tokens`, `seed`, formato de salida |
| 4 | **Tools y esquemas** | Definiciones de funciones, descripciones, tipos de parámetros |
| 5 | **Datos / contexto** | Versión del índice, modelo de embeddings, estrategia de chunking, snapshot del corpus |
| 6 | **Guardrails y políticas** | Filtros de contenido, reglas de rechazo, umbrales |

**El debate prompt-como-código vs prompt-como-configuración.** Si vive en Git, ganas revisión y trazabilidad pero cada cambio requiere un deploy. Si vive en un registro externo (Langfuse, un feature flag, una tabla), un PM puede iterar sin ingeniería pero pierdes el PR como control de calidad. El punto medio que funciona: **el prompt vive en el registro, pero está bajo control de versiones y no se promueve a producción sin pasar el eval gate**. La velocidad de iteración no debe costar el control.

#### 2. Evaluación como test suite (evaluation-driven development)

La regla que ordena todo el tema: **ningún cambio de prompt, modelo o configuración llega a producción sin pasar una suite de evaluación automática.**

**Los dos mundos, y necesitas los dos:**

| | Offline (CI) | Online (producción) |
|---|---|---|
| Contra qué corre | Dataset fijo de casos conocidos | Tráfico real, muestreado |
| Qué detecta | Regresiones reproducibles | Drift, fallos nuevos, jailbreaks, usuarios frustrados |
| Cuándo | En cada PR | Continuo |
| Bloquea | Sí — es un gate de merge | No — alerta y abre incidentes |

**Cómo construir el golden set.** Empieza con 50 casos escritos a mano que cubran los caminos felices y los modos de falla que ya conoces. Crece a 200-500 con dos fuentes: casos sintéticos generados desde tus documentos y —lo más valioso— **cada bug reportado se convierte en un caso permanente**. Ese es el mecanismo por el que la suite se vuelve más difícil de engañar con el tiempo. Incluye deliberadamente:

- Preguntas **sin respuesta** en el corpus (para medir abstención).
- Entradas adversarias (inyección de prompt, extracción de instrucciones).
- Casos límite del dominio: ambigüedad, múltiples intenciones, idiomas mezclados.
- Entradas largas y conversaciones multiturno.

**La jerarquía de aserciones.** Usa la más barata y determinista que resuelva el caso; el juez LLM es el último recurso, no el primero:

| Tipo | Ejemplo | Costo | Ruido |
|---|---|---|---|
| Determinista | `contains`, regex, JSON schema válido, longitud, latencia | Nulo | Nulo |
| Programática | Ejecutar el SQL generado y comparar el resultado; validar que la cita existe | Bajo | Nulo |
| Métrica clásica | Recall@k del retriever, exact match sobre entidades | Bajo | Bajo |
| Modelo pequeño | Clasificador de toxicidad, detector de PII | Bajo | Medio |
| **LLM-as-a-judge** | "¿La respuesta está fundamentada en el contexto?" | Alto | **Alto** |

Un gate en CI, agnóstico de herramienta:

```yaml
# GitHub Actions — el eval gate
- name: Ejecutar suite de evaluación
  run: |
    promptfoo eval --config evals/promptfooconfig.yaml \
                   --output results.json \
                   --fail-on-error
    python scripts/check_regression.py \
        --results results.json \
        --baseline evals/baseline-prod.json \
        --max-drop 0.02        # tolera 2 puntos porcentuales, no más
```

```python
# scripts/check_regression.py — el corazón del gate
delta = nuevo.score - baseline.score
if delta < -MAX_DROP:
    sys.exit(f"REGRESIÓN: {delta:+.1%} vs baseline de producción")
if nuevo.costo_por_caso > baseline.costo_por_caso * 1.5:
    sys.exit("El cambio encarece la inferencia 50%; requiere aprobación explícita")
```

Fíjate en el segundo bloque: **el costo y la latencia van en el mismo gate que la calidad**. Si no, alguien va a "mejorar" el sistema triplicando la factura y nadie se va a enterar hasta el cierre de mes.

#### 3. LLM-as-a-judge: cómo no hacerlo mal

Es la técnica que hace viable evaluar a escala, y también la que más gente aplica mal. Un juez mal calibrado te da un número que sube mientras el producto empeora.

**Los sesgos documentados y sus magnitudes:**

| Sesgo | Qué hace | Magnitud reportada |
|---|---|---|
| **Posición** | Prefiere la primera opción presentada | Hasta ~75% de preferencia por la primera posición |
| **Verbosidad** | Prefiere respuestas largas, mejores o no | Consistente en la literatura |
| **Auto-preferencia** | Prefiere texto generado por sí mismo | ~10-25% |
| **Selección / formato** | Se ancla en el formato de las opciones (A/B, orden) | Sistemático |

**Las mitigaciones mínimas, no opcionales:**

1. **Intercambia el orden y exige acuerdo.** Evalúa `(A, B)` y `(B, A)`; solo cuenta el veredicto si coincide en ambas direcciones. Si no coincide, es empate. Duplica el costo y elimina el sesgo de posición.
2. **Calibra contra humanos antes de confiar.** Etiqueta a mano 100-200 salidas, corre el juez sobre las mismas, y mide el acuerdo (Cohen's kappa o correlación). Si el acuerdo humano-juez es peor que el acuerdo humano-humano, el juez no está listo. Como referencia, el trabajo de Zheng et al. sobre MT-Bench reportó >80% de acuerdo entre GPT-4-como-juez y evaluadores humanos, la misma tasa que entre humanos.
3. **Rúbrica específica y salida discreta.** No preguntes "¿es buena?" en escala 1-10. Pregunta criterios binarios concretos: *"¿Cada afirmación factual de la respuesta aparece en el contexto? Sí/No"*. Las escalas continuas de un LLM son ruido con decimales.
4. **Pide la justificación antes del veredicto.** Razonar primero y sentenciar después mejora la consistencia; además te deja auditar por qué falló.
5. **Usa un modelo distinto al que genera.** Evita la auto-preferencia.
6. **Trata el juez como código versionado.** Su prompt es un artefacto más: si lo cambias, tus métricas históricas dejan de ser comparables. Registra la versión del juez junto a cada resultado.

#### 4. Rigor estadístico: cuántos casos y cómo leer un delta

La pregunta que hunde a la mayoría de las suites: *"la métrica subió de 82% a 84%, ¿mejoró?"* Casi siempre la respuesta honesta es **no lo sabes**.

- **Tamaño de muestra.** La precisión medida tiende a estabilizarse alrededor de **250-500 casos**; por debajo de ~250 el error estándar es tan grande que los deltas pequeños son indistinguibles del ruido. Con 50 casos, una diferencia de 4 puntos no significa nada.
- **No apliques el TLC a ciegas.** Hay literatura específica argumentando que el Teorema del Límite Central no se debe usar para construir intervalos de confianza en evals de LLM con pocos cientos de datos: los supuestos (muestras independientes) rara vez se cumplen porque las preguntas están correlacionadas entre sí y las salidas del modelo también ([arXiv:2503.01747](https://arxiv.org/abs/2503.01747)). El bootstrap tampoco se comporta bien en ese régimen.
- **La correlación oculta infla tu confianza.** Un benchmark de 1,000 prompts semánticamente parecidos puede tener el poder estadístico de unos pocos cientos de muestras independientes. Diversifica el golden set a propósito.
- **Compara en pares, no en promedios.** En lugar de "modelo A: 84%, modelo B: 82%", corre ambos sobre **los mismos casos** y cuenta en cuántos A gana, B gana o empatan. Un test pareado tiene mucho más poder que comparar dos medias independientes.
- **Repite las corridas.** Con `temperature > 0`, corre cada caso 3-5 veces y reporta la media y la dispersión. Si la varianza entre corridas es mayor que el delta que estás midiendo, no hay señal.
- **Reporta el intervalo, no el punto.** Un `84% ± 5` comunica honestamente lo que un `84%` esconde.

> [!TIP]
> Regla de bolsillo: si no puedes decir cuántos casos tiene tu suite y cuál es su margen de error, tu gate de CI es teatro de seguridad.

#### 5. Evaluación de agentes: tres capas, no una

Un agente que usa herramientas falla de formas que la respuesta final no revela. Puede llegar al resultado correcto por accidente tras seis llamadas innecesarias, o fallar por un argumento mal extraído en el paso dos.

| Capa | Qué mide | Cuándo usarla |
|---|---|---|
| **Respuesta final** | ¿El resultado es correcto? | Siempre; es lo que le importa al usuario |
| **Trayectoria** | ¿La secuencia de pasos y llamadas fue correcta? | Cuando el agente usa tools o razona en varios pasos |
| **Por turno** | ¿Cada turno individual fue adecuado? | Conversaciones largas, producción |

Las seis dimensiones que valen la pena puntuar por separado en una trayectoria: **selección de herramienta**, **extracción de argumentos**, **uso del resultado**, **recuperación ante error**, **coherencia del plan** y **completitud de la tarea**. Rúbricas independientes: agregarlas en un solo número te oculta exactamente el diagnóstico que necesitas.

Métricas operativas que complementan: número de pasos hasta completar, tasa de bucles infinitos, costo por tarea resuelta, y **autonomía** (qué tanto necesitó que el usuario lo corrigiera). Como referencia pública existen benchmarks como **BFCL Multi-Turn** (llamado a funciones con casos de parámetro faltante y contexto largo) y **τ²-bench** (agentes conversacionales en entornos de doble control) — sirven para calibrar expectativas, no para reemplazar tu suite.

Ver también [Tema 12 del Módulo 2: métricas de agentes](../modulo2/tema12-metricas.md).

#### 6. Entornos, despliegue gradual y rollback

- **dev → staging → prod** con recursos separados y aprovisionamiento por IaC (Terraform, Pulumi, Bicep). El objetivo es poder destruir y recrear un entorno completo desde el repo.
- **Shadow deployment:** la versión nueva procesa el tráfico real en paralelo pero su salida no se sirve; la comparas offline contra la versión viva. Riesgo cero para el usuario, señal real. Es el paso más subestimado.
- **Canary:** 5% del tráfico durante unas horas, con métricas de calidad, latencia y costo vigiladas. Si algo se degrada, revierte automáticamente.
- **Feature flags por prompt:** te permiten desactivar una versión sin desplegar código. Combinado con canary, el rollback pasa de minutos a segundos.
- **A/B test:** cuando el criterio de éxito es de negocio (resolución sin escalar a humano, conversión, satisfacción) y no una métrica de eval.
- **El rollback debe estar probado.** "Volvemos al prompt anterior" es un plan solo si alguien ya lo hizo alguna vez en un simulacro.

#### 7. Observabilidad: instrumenta con OpenTelemetry, no con SDKs propietarios

Aquí hay un estándar abierto y conviene usarlo: las **Semantic Conventions para GenAI de OpenTelemetry** definen cómo nombrar spans, métricas y atributos de operaciones con LLM, de forma independiente del proveedor y del backend. Instrumentas una vez y exportas por OTLP a donde quieras (Langfuse, Phoenix, Jaeger, Grafana, Datadog, el backend que sea).

**La estructura de un trace de agente:**

```text
invoke_agent                          ← span raíz: la tarea completa
  ├── chat                            ← llamada al LLM (planeación)
  ├── execute_tool  (buscar_docs)     ← invocación de herramienta
  ├── chat                            ← llamada al LLM (razonamiento)
  ├── execute_tool  (consultar_api)
  └── chat                            ← llamada al LLM (respuesta final)
```

**Atributos y métricas que vas a usar todos los días:**

| Señal | Nombre | Para qué |
|---|---|---|
| Atributo | `gen_ai.request.model` | Segmentar por modelo; detectar quién sigue en la versión vieja |
| Atributo | `gen_ai.usage.input_tokens` / `gen_ai.usage.output_tokens` | Costo por request |
| Atributo | `gen_ai.response.finish_reasons` | Detectar truncados (`length`) vs `stop` vs `tool_calls` |
| Atributo (opt-in) | `gen_ai.input.messages` / `gen_ai.output.messages` / `gen_ai.system_instructions` | Depuración con contenido completo |
| Métrica | `gen_ai.client.operation.duration` | Histograma de latencia; filtrable por modelo |
| Métrica | `gen_ai.client.token.usage` | Histograma de tokens; filtra por `gen_ai.token.type` |

**Dos detalles operativos que importan:**

- **La captura de contenido está apagada por defecto, y así debe ser.** Por defecto solo se registran metadatos (modelo, tokens, duración). Activar el contenido completo llena tus trazas de prompts de usuario —potencialmente con PII— y las convierte en un activo regulado. Actívalo en dev, y en producción solo con muestreo y redacción en el Collector.
- **El estándar todavía se mueve.** Las convenciones GenAI viven ahora en un [repositorio dedicado](https://github.com/open-telemetry/semantic-conventions-genai) y a mediados de 2026 siguen marcadas como *Development*, no *Stable*: los nombres pueden cambiar. Ancla la versión del esquema que usas y revisa el changelog antes de actualizar.

Este tema se desarrolla a fondo en [Tema Complementario 6](comp6-observabilidad-opentelemetry.md).

#### 8. Las tres capas de monitoreo, y la cuarta que todos olvidan

| Capa | Qué mides | Alertas típicas |
|---|---|---|
| **Sistema** | Latencia p50/p95/p99, tasa de error, throughput, rate limits, timeouts | p95 > SLO; errores 429/500 por encima del umbral |
| **Calidad** | Evaluadores sobre muestra de tráfico real, feedback explícito (👍/👎), tasa de abandono, tasa de escalamiento a humano | Groundedness baja de X; picos de 👎 |
| **Seguridad** | Bloqueos de filtro de contenido, intentos de jailbreak, salidas con PII, drift de temas | Aumento súbito de bloqueos = ataque o regresión |
| **Costo** | Tokens por request, costo por conversación, costo por tarea resuelta, hit rate de caché | Costo diario > presupuesto; caída del hit rate |

**El costo es una métrica de producto, no de finanzas.** Las palancas, en orden de retorno:

- **Prompt caching** — reutilizar el prefijo estático (system prompt, few-shots, documentos). Los proveedores reportan reducciones grandes de costo y latencia; en algunos casos el descuento sobre tokens cacheados llega al 90%.
- **Caché semántico** — responder sin llamar al modelo cuando la pregunta es equivalente a una ya respondida. En dominios con cola corta (soporte) el impacto es enorme; el riesgo es un umbral laxo que sirva la respuesta equivocada.
- **Model routing** — clasificar la dificultad y mandar la mayoría del tráfico al modelo pequeño, reservando el grande para lo difícil. Es donde suelen estar las mayores reducciones sin pérdida perceptible de calidad.
- **Presupuesto de tokens** — recortar contexto, comprimir historial, limitar `max_tokens`. Menos glamoroso, efecto inmediato.

Cada palanca cambia el comportamiento, así que **cada una pasa por el eval gate como cualquier otro cambio**. Ver [Tema Complementario 4](comp4-optimizacion-costos-latencia.md).

#### 9. Guardrails en runtime

Los evals te dicen si el sistema es bueno *en promedio*. Los guardrails impiden que un caso individual salga mal *ahora*. Son capas distintas y necesitas las dos.

| Rail | Dónde actúa | Ejemplos |
|---|---|---|
| **Input** | Antes del LLM | Detección de inyección de prompt, PII entrante, off-topic, longitud |
| **Retrieval** | Sobre el contexto recuperado | Filtro por permisos, descarte de fuentes no confiables |
| **Dialog** | Sobre el flujo de la conversación | Mantener el tema, rechazar temas prohibidos, redirigir |
| **Execution** | Alrededor de las tools | Confirmación humana para acciones destructivas, límites de gasto |
| **Output** | Antes de mostrar | Verificación de grounding, redacción de PII, filtro de toxicidad, validación de esquema |

Opciones open source: **NVIDIA NeMo Guardrails** (rails programables definidos en Colang, incluyendo dialog rails que mantienen la conversación en cauce a lo largo de varios turnos) y **Guardrails AI** (validadores componibles sobre entrada/salida). Los proveedores cloud traen filtros de contenido integrados; sirven como piso, no como techo.

> [!WARNING]
> Un guardrail que solo mira la salida no protege contra exfiltración vía tools. Si el agente puede llamar APIs, el rail de ejecución no es opcional. Ver [Tema Complementario 5: OWASP Top 10 para LLM](comp5-owasp-llm-seguridad.md).

#### 10. Gestión del cambio de modelo y reproducibilidad

Este es el riesgo que más equipos descubren tarde: **tu sistema puede degradarse sin que nadie haya tocado el repositorio.**

- **Fija la versión, nunca uses alias.** Apuntar a `gpt-4o` o a `latest` significa aceptar cambios de comportamiento sin aviso. Fija el snapshot exacto y actualiza deliberadamente.
- **Los modelos se retiran.** Todos los proveedores publican calendarios de deprecación. Tenerlos en el calendario del equipo —no en la memoria de una persona— es parte del trabajo.
- **Proceso de migración de modelo:** leer el calendario → correr el golden set contra la versión nueva → comparar en pares contra la actual → si hay regresiones, ajustar el prompt y re-evaluar → canary → 100%. Nunca "auto-update" a ciegas.
- **Reproducibilidad realista.** Con `temperature=0` y `seed` fijo reduces la varianza, pero no la eliminas: el backend del proveedor no garantiza determinismo bit a bit. Diseña asumiendo que no puedes reproducir exactamente una salida pasada; por eso las **trazas completas** (input, contexto recuperado, tool calls, salida, versión de todo) son el único registro forense confiable.
- **Registra la versión de todo en cada traza.** Cuando alguien reporte "esto respondía bien la semana pasada", esa traza es la diferencia entre un diagnóstico de una hora y una semana de conjeturas.

#### 11. Gobernanza y cumplimiento

Cuando el sistema pasa de demo interno a producto con usuarios, aparecen requisitos que no son técnicos pero se resuelven con ingeniería:

- **NIST AI RMF 1.0** organiza el trabajo en cuatro funciones — **GOVERN** (roles, políticas, aprobaciones), **MAP** (contextualizar riesgos), **MEASURE** (métricas y pruebas), **MANAGE** (tratamiento y respuesta). Es voluntario y agnóstico de tecnología; funciona bien como esqueleto para una política interna.
- **NIST AI 600-1 (Generative AI Profile)**, publicado en julio de 2024, es el complemento específico: identifica 12 categorías de riesgo propias o agravadas por la IA generativa (confabulación, contenido dañino, privacidad, ciberseguridad, propiedad intelectual, entre otras) y propone acciones concretas organizadas en gobernanza, procedencia del contenido, pruebas pre-despliegue y divulgación de incidentes.
- **EU AI Act** clasifica sistemas por nivel de riesgo e impone obligaciones de transparencia, documentación y supervisión humana. Si tienes usuarios en la UE, el diseño de tu logging y tu documentación técnica es un requisito regulatorio, no una buena práctica.
- **Lo que esto significa en el repo:** un `MODEL_CARD.md` o ficha del sistema (propósito, datos, limitaciones, evaluaciones realizadas), retención definida de trazas, registro de incidentes, y evidencia de red teaming pre-despliegue. Documentación que un auditor pueda leer.

---

### El ciclo completo

```text
                 ┌──────────────────────────────────────────────────┐
                 │                                                  │
                 ▼                                                  │
   Idea / bug reportado                                             │
        │                                                           │
        ├─> rama: cambio en prompt / tools / config / índice        │
        │                                                           │
        ├─> PR ──> EVAL GATE (bloqueante)                           │
        │            · aserciones deterministas                     │
        │            · métricas de recuperación                     │
        │            · juez LLM calibrado (orden intercambiado)      │
        │            · costo y latencia por caso                    │
        │            · red teaming automatizado                     │
        │            └── ¿delta < umbral vs baseline de prod? ──> ✗  │
        │                                                           │
        ├─> merge ──> deploy a staging (IaC)                        │
        │              └─> red team manual + revisión humana        │
        │                                                           │
        ├─> shadow en prod (sin servir) ──> comparación offline     │
        │                                                           │
        ├─> canary 5% ──> métricas: sistema | calidad | seguridad | costo
        │       ├─ degradación ──> rollback automático              │
        │       └─ estable ──> 100%                                 │
        │                                                           │
        └─> producción                                              │
              · trazas OTel con versión de los 6 artefactos         │
              · evaluación continua sobre muestra                   │
              · guardrails en runtime                               │
              · feedback 👍/👎 y escalamientos                       │
                          │                                         │
                          └── cada fallo se vuelve caso nuevo ──────┘
```

El lazo de retroalimentación de abajo —**cada fallo en producción se convierte en un caso permanente del golden set**— es lo que distingue un pipeline que mejora de uno que solo se ejecuta.

---

### Cuándo y cómo usar LLMOps

#### La regla de proporcionalidad

> **No implementes todo el pipeline el primer día, y no lo pospongas hasta que duela.** El costo de LLMOps es real (tiempo de ingeniería, tokens de evaluación, complejidad); el costo de no tenerlo aparece de golpe el día que algo se rompe en producción y nadie puede decir por qué. La decisión correcta depende de en qué etapa estás.

#### Madurez por etapa: qué implementar y cuándo

| Etapa | Situación | Mínimo indispensable | Qué todavía no hace falta |
|---|---|---|---|
| **Prototipo** | Demo interna, usuarios = tú | Prompts en Git. 20-30 casos en un archivo. Versión del modelo fijada. | CI, canary, observabilidad, guardrails |
| **Piloto** | Usuarios reales pero acotados y tolerantes | Golden set de 100+ casos. Eval manual antes de cada cambio. Trazas básicas (input/output/tokens). Feedback 👍/👎. | Gate automático, shadow, A/B |
| **Producción** | Usuarios externos, hay algo que perder | **Eval gate bloqueante en CI.** Trazas OTel completas. Monitoreo de las cuatro capas. Guardrails de entrada/salida. Canary + rollback probado. Versión fijada del modelo. | Multi-región, gobernanza formal |
| **Escala / regulado** | Volumen alto o sector regulado | Todo lo anterior más: juez calibrado con acuerdo medido, red teaming programado, gobernanza (NIST AI RMF), retención y auditoría de trazas, FinOps con presupuesto por equipo | — |

#### El LLMOps mínimo viable: qué hacer primero

Si tienes que empezar hoy con presupuesto limitado, este es el orden por retorno:

1. **Fija la versión del modelo.** Cinco minutos. Elimina la clase entera de fallos "se rompió solo".
2. **Saca los prompts del código a archivos versionados.** Una hora. Habilita todo lo demás.
3. **Escribe 50 casos de evaluación con aserciones deterministas.** Un día. Ya puedes detectar las regresiones obvias sin pagar un solo token de juez.
4. **Registra trazas: input, contexto, salida, tokens, versión.** Un día. Es lo que te va a salvar en el primer incidente.
5. **Conviértelo en gate de CI.** Medio día. A partir de aquí el sistema se protege solo.
6. **Agrega el juez LLM para lo que no se puede aserir.** Una semana, incluyendo calibración. Último, no primero.

#### Cuándo NO invertir en esto (todavía)

- **Estás explorando si la idea funciona.** Un prototipo que puede morir el viernes no necesita canary. Prompts en Git y una lista de casos alcanzan.
- **El humano revisa cada salida antes de que llegue a alguien.** El humano *es* el guardrail. Instrumenta para aprender, no para bloquear.
- **La tarea es determinista disfrazada de IA.** Si estás clasificando en cinco categorías fijas, quizá lo correcto sea un clasificador clásico con MLOps normal: tienes ground truth y accuracy medible.
- **El volumen es trivial.** Con 50 llamadas al día, el caché semántico y el routing son complejidad sin retorno. Vuelve cuando tengas tráfico.
- **No tienes a nadie que pueda decir qué es una buena respuesta.** Sin experto de dominio disponible, el golden set será una colección de opiniones. Consigue al experto primero; ese es el cuello de botella real, no la herramienta.

#### Un stack de referencia, agnóstico de proveedor

Todo lo siguiente es open source y self-hostable, lo cual importa cuando las trazas contienen prompts de usuario que no pueden salir de tu infraestructura:

| Necesidad | Opciones |
|---|---|
| Evaluación en CI | **promptfoo** (YAML declarativo, matriz de comparación, red teaming), **DeepEval** (nativo en pytest, 50+ métricas) |
| Evaluación de RAG | **Ragas**, **Arize Phoenix** |
| Trazas y prompt registry | **Langfuse** (producción, self-host), **Arize Phoenix** (desarrollo, `pip install`), **MLflow** (si ya haces MLOps) |
| Estándar de instrumentación | **OpenTelemetry GenAI semantic conventions** (OTLP a cualquier backend) |
| Guardrails | **NeMo Guardrails**, **Guardrails AI** |
| Red teaming | **promptfoo** (50+ plugins de vulnerabilidad), **DeepEval** |
| Gobernanza | **NIST AI RMF** + **Generative AI Profile**, **OWASP Top 10 for LLM Apps** |

Un patrón que se repite en equipos maduros: **Phoenix o promptfoo en desarrollo y CI, Langfuse en producción**. Herramientas distintas para preguntas distintas.

#### Presupuesto de esfuerzo orientativo

Para calibrar expectativas al planear, no como compromiso:

| Componente | Esfuerzo inicial | Mantenimiento |
|---|---|---|
| Prompts versionados + versión fijada | Horas | Nulo |
| Golden set de 200 casos | 1-2 semanas (con experto de dominio) | Continuo: cada bug agrega un caso |
| Eval gate en CI | Días | Bajo |
| Juez LLM calibrado | 1-2 semanas incluida la calibración | Recalibrar al cambiar de modelo |
| Trazas OTel end-to-end | Días a semanas | Bajo |
| Canary + rollback automático | 1-2 semanas | Simulacros periódicos |
| Guardrails runtime | Semanas | Ajuste continuo de umbrales |

Nota que el golden set es el ítem más caro y el único cuyo mantenimiento nunca termina. También es el que más valor produce: es el activo, no la herramienta.

---

### Errores comunes

- **Apuntar al alias del modelo en lugar de a la versión.** El origen número uno de "se rompió y nadie tocó nada".
- **Evaluar solo con juez LLM.** Caro, ruidoso y sin calibrar contra humanos, es un número que no significa nada. Usa aserciones deterministas donde puedas.
- **Golden set de 30 casos.** No tiene poder estadístico para detectar nada menor a una catástrofe.
- **Celebrar deltas dentro del ruido.** "Subió 2 puntos" con 50 casos y una sola corrida no es una mejora, es varianza.
- **No versionar el prompt del juez.** Cambias el juez, cambian todas tus métricas históricas, y comparas peras con manzanas sin darte cuenta.
- **Dejar la calidad fuera del pipeline.** Si el CI solo corre tests unitarios de Python, no estás haciendo LLMOps.
- **Capturar contenido completo en las trazas de producción sin redacción.** Convertiste tu backend de observabilidad en un almacén de PII regulado.
- **Ignorar el costo hasta la factura.** Sin `gen_ai.usage.*` instrumentado, el primer aviso llega a fin de mes.
- **Tratar los guardrails como sustituto de la evaluación** (o al revés). Uno mide el promedio, el otro contiene el caso individual.
- **No probar nunca el rollback.** Un plan de reversión que nadie ejecutó no es un plan.
- **Optimizar el prompt hasta sobreajustar el golden set.** Si iteras 40 veces contra los mismos 100 casos, aprendiste esos 100 casos. Mantén un conjunto de reserva que no mires.
- **No convertir los incidentes en casos de prueba.** Es el mecanismo que hace que la suite mejore; sin él, tropiezas dos veces con la misma piedra.

---

### Fuentes para profundizar

Todas de acceso público y gratuito, sin registro ni paywall:

1. **[OpenTelemetry GenAI Semantic Conventions (repositorio oficial)](https://github.com/open-telemetry/semantic-conventions-genai)** — El estándar abierto para instrumentar aplicaciones con LLM: spans, métricas, eventos y convenciones para MCP. Apache-2.0. Complemento práctico: [Inside the LLM Call: GenAI Observability with OpenTelemetry](https://opentelemetry.io/blog/2026/genai-observability/), un walkthrough end-to-end con atributos y métricas reales.
2. **[NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)** — El marco de gobernanza de referencia (GOVERN / MAP / MEASURE / MANAGE), voluntario y agnóstico de tecnología. Incluye el [AI RMF 1.0 en PDF](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf), el [Playbook accionable](https://airc.nist.gov/airmf-resources/playbook/) y sobre todo el [**Generative AI Profile (NIST AI 600-1)**](https://doi.org/10.6028/NIST.AI.600-1), con las 12 categorías de riesgo propias de la IA generativa y acciones concretas.
3. **[promptfoo — documentación](https://www.promptfoo.dev/docs/intro/)** — CLI y librería open source para evaluación declarativa en YAML y red teaming automatizado (50+ plugins de vulnerabilidad), con [integración lista para GitHub Actions](https://www.promptfoo.dev/docs/integrations/github-action/). El camino más corto de cero a eval gate.
4. **[DeepEval — documentación](https://deepeval.com/docs/getting-started)** — Framework de evaluación nativo en `pytest`: escribes los evals como tests. 50+ métricas con explicación, incluidas las de RAG y agentes. [Repositorio](https://github.com/confident-ai/deepeval).
5. **[Langfuse — documentación](https://langfuse.com/docs)** — Observabilidad, gestión de prompts y evaluación, open source y self-hostable (crítico cuando las trazas contienen datos sensibles). Compatible con OTLP.
6. **[Arize Phoenix](https://github.com/Arize-ai/phoenix)** — Toolkit de evaluación y experimentación que corre local con un `pip install`, con biblioteca amplia de evaluadores (fidelidad, relevancia, toxicidad, alucinación). Excelente complemento de Langfuse: uno para desarrollo, otro para producción.
7. **[Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena — Zheng et al. (arXiv:2306.05685)](https://arxiv.org/abs/2306.05685)** — El trabajo fundacional del juez LLM: documenta los sesgos de posición, verbosidad y auto-preferencia, y establece la referencia de >80% de acuerdo con humanos. Léelo antes de confiar en tu primer juez.
8. **[Position: Don't Use the CLT in LLM Evals With Fewer Than a Few Hundred Datapoints (arXiv:2503.01747)](https://arxiv.org/abs/2503.01747)** — Por qué los intervalos de confianza que probablemente estás calculando están mal, y qué usar en su lugar. La lectura que arregla la forma en que interpretas tus propios números.
9. **[NeMo Guardrails — repositorio y guía](https://github.com/NVIDIA-NeMo/Guardrails)** — Toolkit open source de guardrails programables (rails de entrada, recuperación, diálogo, ejecución y salida) definidos en Colang. El [paper de EMNLP 2023](https://aclanthology.org/2023.emnlp-demo.40/) explica el diseño.
10. **[Ragas — métricas de evaluación](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/)** — Si tu app es RAG, aquí están las métricas operativas (`faithfulness`, `context_precision`, `context_recall`, `noise_sensitivity`) y la generación de sets de prueba sintéticos.
11. **[MLflow — GenAI y tracing](https://mlflow.org/docs/latest/genai/)** — Si tu organización ya usa MLflow para MLOps clásico, la extensión a prompts, trazas y evaluación te evita introducir una herramienta nueva.
12. **[OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)** — La taxonomía de referencia de riesgos de seguridad en apps con LLM (inyección de prompt, fuga de información sensible, agencia excesiva, consumo no acotado…). Útil como checklist del red teaming previo al despliegue, y hay [versión completa en español](https://genai.owasp.org/resource/top-10-2025-de-riesgos-y-mitigaciones-para-llms-y-aplicaciones-de-ia-generativa/). Se desarrolla en el [Tema Complementario 5](comp5-owasp-llm-seguridad.md).
