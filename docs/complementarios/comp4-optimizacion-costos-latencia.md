# Tema Complementario 4: Optimización de costos y latencia en aplicaciones LLM

### Descripción

La factura y la lentitud son las dos razones más comunes por las que los proyectos de IA generativa mueren después del piloto. Optimizar ambas es un rol central del AI Engineer, y casi todas las palancas están en la **arquitectura**, no en el modelo.

Conviene separar dos problemas que la gente confunde porque a veces comparten solución:

- **Costo** es un problema de *volumen de tokens*: cuántos entran, cuántos salen, cuántas veces.
- **Latencia** es un problema de *física de la inferencia*: cuánto tarda en procesar la entrada y cuánto en generar cada token de salida.

A veces la misma palanca resuelve las dos (un caché acertado cuesta cero y responde en milisegundos). A veces están en tensión directa: la API batch cuesta la mitad pero tarda horas; el batching continuo sube el throughput del servidor a costa de la latencia de cada usuario. **Saber cuál de los dos problemas tienes es el primer paso**, y la respuesta casi siempre viene de una traza, no de una intuición.

---

### La anatomía: por qué la inferencia se comporta como se comporta

Todo lo demás en este documento se deduce de un solo hecho: **generar texto tiene dos fases con perfiles de recursos opuestos.**

| Fase | Qué hace | Cuello de botella | Escala con | Métrica que domina |
|---|---|---|---|---|
| **Prefill** | Procesa todo el prompt de una vez y construye el KV cache | **Cómputo** (GPU saturada) | Longitud de la **entrada** | TTFT |
| **Decode** | Genera un token a la vez, reusando el KV cache | **Memoria** (ancho de banda) | Longitud de la **salida** | ITL / TPOT |

Consecuencias que explican casi todos los síntomas que vas a ver:

- **Prompts largos → TTFT alto.** El usuario espera antes de ver nada porque la GPU está masticando el contexto. Recortar el contexto es la palanca de TTFT.
- **Respuestas largas → tiempo total alto.** Cada token adicional es otra pasada por el modelo. Limitar la salida es la palanca de latencia total.
- **La fase de decode es memory-bound**, no compute-bound: por eso la cuantización y el batching continuo ayudan tanto, y por eso una GPU más rápida ayuda menos de lo que esperarías.
- **El KV cache crece con la conversación** y ocupa memoria de GPU. En self-hosting, es el recurso que limita cuántos usuarios concurrentes caben.

---

### Aspectos Clave

#### 1. Entiende la factura: la aritmética real

Pagas por **tokens de entrada + tokens de salida**, y los de salida suelen costar 3-5× más. Pero la fórmula que importa no es la de una llamada, es la de una **conversación**:

```text
Costo de un turno = (system + few-shots + historial + contexto RAG + pregunta) × precio_entrada
                  + (razonamiento interno + respuesta)                        × precio_salida
```

**El asesino silencioso: el historial es cuadrático.** En un chat multiturno vuelves a enviar toda la conversación en cada turno. Si cada turno agrega ~500 tokens:

| Turno | Tokens de entrada | Acumulado facturado |
|---|---|---|
| 1 | 1,000 | 1,000 |
| 5 | 3,000 | 10,000 |
| 10 | 5,500 | 32,500 |
| 20 | 10,500 | 115,000 |

Veinte turnos no cuestan 20 veces un turno: cuestan **más de 100 veces** el primero. Por eso el control del historial no es una micro-optimización, es la diferencia entre un producto viable y uno que no lo es.

**Los tokens de razonamiento.** Los modelos con "thinking" generan tokens internos que **se facturan a precio de salida** aunque no se te devuelvan. Pueden multiplicar el costo de una respuesta por 3-10× sin techo natural. Si usas modelos de razonamiento, el parámetro de esfuerzo (`low` / `medium` / `high` y equivalentes) es una palanca de costo de primer orden, no un detalle de calidad.

> [!WARNING]
> Los tokens de razonamiento con esfuerzo alto también agregan **15-30 segundos de TTFT** en algunos casos. Eso es hostil para una interfaz de chat. Reserva el razonamiento profundo para procesos en segundo plano o batch, no para el camino interactivo.

#### 2. Métricas de latencia: el vocabulario que necesitas

Sin estos nombres no puedes ni diagnosticar ni negociar un SLO.

| Métrica | Qué mide | Por qué importa |
|---|---|---|
| **TTFT** (time to first token) | Desde que llega la petición hasta el primer token. Incluye **encolamiento + prefill** | Es la responsividad percibida. Con streaming, es *la* métrica de UX |
| **ITL** (inter-token latency) | El hueco entre dos tokens consecutivos | Determina si el texto fluye o sale a tirones |
| **TPOT** (time per output token) | Promedio de los ITL de una petición | La versión agregada de lo mismo |
| **E2E latency** | TTFT + tiempo total de generación | Lo que importa cuando necesitas la respuesta completa antes de actuar |
| **TPS de sistema** | Tokens/segundo sumando todos los usuarios | Planeación de capacidad y costo |
| **TPS de usuario** | Tokens/segundo que percibe una persona (≈ `1 / ITL`) | Experiencia individual; baja al subir la concurrencia |
| **RPS** | Peticiones completadas por segundo | Capacidad para cargas de peticiones cortas |
| **Goodput** | % de peticiones que cumplen **todos** los SLOs a la vez | La única métrica honesta: throughput alto con SLOs incumplidos no sirve |

Fórmulas útiles:

```text
E2E latency = TTFT + tiempo total de generación
TPOT        = (E2E − TTFT) / (tokens_salida − 1)
TPS_usuario ≈ 1 / ITL
Goodput     = (peticiones que cumplen TTFT < t₁ Y TPOT < t₂ Y E2E < t₃) / total
```

**Mide percentiles, no promedios.** El promedio esconde a los usuarios desafortunados. Usa **p50** para la experiencia típica, **p95** para el SLA y **p99** para el peor caso realista. Un p50 de 800 ms con p99 de 12 segundos es un sistema que se siente roto para una fracción visible de la gente.

#### 3. Prompt caching: la palanca de mejor retorno

Los proveedores cachean el **prefijo** de tu prompt: si dos peticiones empiezan igual, la segunda no vuelve a pagar el prefill de esa parte. Es dinero *y* latencia a la vez, y normalmente solo requiere reordenar el prompt.

Panorama a mediados de 2026 (verifica siempre la documentación vigente, esto cambia rápido):

| | Activación | Mínimo | Descuento de lectura | Costo de escritura | TTL |
|---|---|---|---|---|---|
| **OpenAI** | Automática | ~1,024 tokens de prefijo estable | 50% en modelos previos, ~90% en la familia GPT-5.x | Gratis | Minutos |
| **Anthropic** | Explícita (breakpoints de caché) | ~1,024 tokens | ~90% (lecturas a 10% del precio de entrada) | 1.25× (TTL 5 min) o 2× (TTL 1 h) | 5 min por defecto, 1 h opcional |
| **Google (Gemini)** | Explícita (context caching) | ~32K tokens | ~90% en Gemini 2.5+ | — | Cuota de almacenamiento por hora |

**La regla de oro: lo estático primero, lo dinámico al final.** El caché funciona por prefijo exacto, así que basta un carácter distinto al inicio para invalidarlo todo.

```text
✅ ORDEN CORRECTO                    ❌ ORDEN QUE ROMPE EL CACHÉ
┌────────────────────────┐          ┌────────────────────────┐
│ system prompt (fijo)   │ cacheado │ "Hoy es 26/07/2026..." │ ← cambia
│ few-shot examples      │ cacheado │ system prompt          │   siempre
│ documentos / esquemas  │ cacheado │ few-shot examples      │
├────────────────────────┤          │ documentos             │
│ historial reciente     │ variable │ pregunta del usuario   │
│ pregunta del usuario   │ variable └────────────────────────┘
└────────────────────────┘             (0% de hit rate)
```

**Anti-patrones que destruyen el hit rate**, y son sorprendentemente comunes:

- Poner la fecha y hora, un UUID de sesión o el nombre del usuario **al principio** del system prompt.
- Reordenar herramientas o documentos entre peticiones (serializa siempre en el mismo orden).
- Cambiar el system prompt en cada deploy sin necesidad.
- Cachear contenido por debajo del mínimo de tokens: no pasa nada, simplemente no se activa.
- No medir. Casi todos los proveedores reportan los tokens cacheados en la respuesta: **instrumenta ese número** o no sabrás si funciona.

#### 4. Caché semántico: alto retorno, riesgo real

Distinto del anterior: aquí no cacheas un prefijo, cacheas **respuestas completas** indexadas por el embedding de la pregunta. Si llega una pregunta semánticamente equivalente, respondes sin llamar al modelo: costo cero, latencia de milisegundos.

```python
# Caché semántico: el patrón mínimo y sus dos parámetros críticos
UMBRAL = 0.97          # conservador para empezar
TTL    = 3600          # segundos; depende del tipo de pregunta

emb = embed(pregunta)
hit = vector_store.search(emb, top_k=1, filtro=no_expirados())
if hit and hit.score > UMBRAL:
    metricas.incr("cache.hit")
    return hit.respuesta                      # $0, ~10-50 ms

respuesta = pipeline_completo(pregunta)       # camino normal
vector_store.add(emb, respuesta, ttl=TTL)
metricas.incr("cache.miss")
return respuesta
```

**El hit rate depende brutalmente del caso de uso:**

| Caso | Hit rate típico |
|---|---|
| FAQ / soporte con vocabulario acotado | 40-70% (hasta 80% en dominios muy repetitivos) |
| Asistente general con consultas diversas | 15-35% |

**Y aquí está el trade-off que casi nadie documenta:** el umbral controla una relación precisión-recall con consecuencias de correctitud reales.

| Umbral | Hit rate | Riesgo de respuesta equivocada |
|---|---|---|
| ~0.97 | 5-10% | < 0.5% — recomendado para el primer despliegue |
| 0.93-0.95 | > 30% | **3-7% de los hits devuelven la respuesta incorrecta** |
| < 0.90 | Alto | Inaceptable en la mayoría de dominios |

Un 3-7% de respuestas incorrectas servidas con total confianza puede ser catastrófico en un dominio legal o médico, y perfectamente tolerable en un buscador de documentación interna. **Es una decisión de producto, no de ingeniería.**

Dos detalles operativos:

- **El TTL debe variar por tipo de pregunta.** Precios y disponibilidad: horas. Políticas y FAQs estables: días. Un TTL único garantiza o respuestas rancias o hit rate bajo.
- **El caché tiene un punto de equilibrio.** Por debajo de ~30% de hit rate, el costo de embeddear cada pregunta empieza a comerse el ahorro. Y una caída súbita del hit rate significa que la distribución de preguntas cambió: hay que resembrar.

Opciones open source: **GPTCache**, **Redis** con búsqueda vectorial, o cualquier índice vectorial que ya tengas.

#### 5. Routing y cascadas: manda cada pregunta al modelo más barato que la resuelva

La diferencia de precio entre un modelo pequeño y uno frontier es de **10-30× por token**. Si logras que la mayoría del tráfico vaya al pequeño, el precio mezclado colapsa hacia el extremo barato.

Dos arquitecturas:

- **Router (a priori):** un clasificador barato mira la pregunta y decide el destino *antes* de llamar. Latencia mínima añadida, requiere que el clasificador sea bueno.
- **Cascada (a posteriori):** llamas al modelo barato, evalúas la respuesta, y **escalas** al caro solo si no pasa el umbral. Más robusto, pero las escalaciones pagan doble.

Los resultados publicados son notables:

- **FrugalGPT** (Chen, Zaharia y Zou, Stanford — [arXiv:2305.05176](https://arxiv.org/abs/2305.05176)) demostró cascadas con hasta **98% de reducción de costo** preservando o mejorando la precisión.
- **RouteLLM** (UC Berkeley, ICLR 2025 — [arXiv:2406.18665](https://arxiv.org/abs/2406.18665)) entrenó routers con datos de preferencia y logró **>85% de reducción de costo** en MT-Bench manteniendo el 95% del desempeño del modelo fuerte, enviando solo el **14%** de las consultas al modelo grande.

El rango realista según distribución y método está entre **40% y 98%**.

```python
# Cascada con verificación: el patrón práctico
respuesta = modelo_barato(pregunta)

if verificador.confia(respuesta):        # heurística, clasificador o self-check
    return respuesta                     # ~85% de los casos

return modelo_caro(pregunta)             # escalación
```

**El verificador es el componente difícil**, no el routing. Opciones, de más barata a más cara: reglas y heurísticas (longitud, presencia de la palabra "no sé", validez del JSON), un clasificador entrenado con tus propios datos, o un LLM pequeño como juez. Si el verificador se equivoca mucho hacia arriba, pagas doble sin ganar nada.

#### 6. Recortar el contexto: la palanca que ataca costo y TTFT a la vez

- **Ventana deslizante + resumen:** conserva los últimos N turnos completos y sustituye lo anterior por un resumen generado una vez y reutilizado. Convierte el crecimiento cuadrático en lineal.
- **Top-k más pequeño en RAG:** cada chunk son cientos de tokens en cada llamada. Bajar de 20 a 6 chunks con un buen re-ranker suele mejorar la calidad *y* el costo simultáneamente — más contexto no es mejor contexto. (Ver [Tema Complementario 2](comp2-rag-avanzado.md).)
- **Compresión de contexto:** extrae de cada chunk solo las frases relevantes a la pregunta con un modelo barato antes de pasarlo al modelo caro.
- **System prompts concisos:** revísalos. Suelen acumular instrucciones que ya no aplican, y cada palabra se paga en cada llamada de por vida.
- **Poda de la definición de tools:** los esquemas de funciones viajan en cada petición. Veinte herramientas con descripciones largas pueden ser miles de tokens fijos; carga solo las relevantes al contexto.

#### 7. Controlar la salida

Los tokens de salida son los caros y los lentos. Tres controles directos:

- **`max_tokens` siempre configurado.** No como límite de calidad, como cortacircuitos contra bucles de generación.
- **Formatos concisos.** JSON compacto en vez de prosa; pedir la lista sin preámbulo ("Aquí está la lista que solicitaste…") ahorra tokens en cada respuesta. La salida estructurada además elimina reintentos por formato inválido, que son costo puro.
- **Esfuerzo de razonamiento ajustado a la tarea.** El razonamiento produce ganancias reales en planeación multi-paso y lógica encadenada, y ganancias marginales en tareas que un modelo rápido resuelve de una pasada. Pagar razonamiento profundo para clasificar un ticket es quemar dinero y segundos.

#### 8. Batch y asincronía

Para cargas que no necesitan respuesta inmediata, las **APIs batch** cuestan típicamente **50% menos** a cambio de una ventana de procesamiento de hasta 24 horas. Los volúmenes admitidos son grandes (decenas de miles de peticiones por trabajo, hasta ~100,000 en algunos proveedores) y el descuento suele aplicar tanto a entrada como a salida.

| Úsala para | No la uses para |
|---|---|
| Clasificar un millón de registros históricos | Chat, búsqueda en vivo, cualquier cosa interactiva |
| Generar embeddings de un corpus completo | Flujos donde el usuario espera |
| Enriquecer un catálogo, extraer entidades | Procesos con dependencias en cadena y SLA corto |
| Evaluaciones nocturnas del golden set | — |

Reformular un trabajo de "en línea" a "nocturno" es una decisión de producto que corta la factura a la mitad sin tocar una línea de modelo. Vale la pena preguntarse en cada feature si realmente necesita ser síncrona.

#### 9. Latencia percibida vs latencia real

La percepción es lo que decide si el producto se siente rápido, y a veces es más barata de arreglar que la latencia real.

- **Streaming.** No reduce el tiempo total, pero convierte una espera de 6 segundos en un TTFT de 600 ms y texto que fluye. Es imprescindible en chat y cuesta prácticamente nada implementarlo.
- **Paralelización.** Llamadas independientes (multi-query, varias tools, verificaciones) deben ir con `asyncio.gather` o equivalente. Es el error más común y el más fácil de corregir.
- **Menos round-trips de agente.** Cada ciclo tool → modelo suma latencia completa. Diseña herramientas que devuelvan todo lo necesario de una vez en lugar de tres tools que el agente tiene que encadenar.
- **Trabajo fuera del camino crítico.** El logging, la evaluación continua y la verificación de groundedness pueden correr después de emitir la respuesta.
- **Feedback visual honesto.** Mostrar "buscando en 3 fuentes…" mientras corre el retrieval cambia la percepción sin cambiar un milisegundo.

#### 10. Self-hosting: cuando la palanca está en el motor de inferencia

Si sirves modelos abiertos en tu propia infraestructura, las palancas cambian por completo — y son enormes.

| Técnica | Qué hace | Ganancia reportada |
|---|---|---|
| **Continuous batching** | Mete peticiones nuevas al lote en cuanto una termina, en vez de esperar al lote completo | Ganancias de throughput de varios múltiplos con alta concurrencia |
| **PagedAttention** | Gestiona el KV cache en bloques no contiguos, como la memoria virtual de un SO. Elimina la fragmentación | 2-4× throughput ([Kwon et al., SOSP'23](https://arxiv.org/abs/2309.06180)) |
| **Speculative decoding** | Un modelo pequeño "borrador" propone varios tokens y el grande los verifica de una pasada | 2-3× de aceleración típica |
| **Cuantización** (FP8 / INT8 / INT4) | Menos bits por peso: menos memoria, más ancho de banda efectivo | Más batch en la misma GPU; combinada con especulación se reportan mejoras mayores |
| **Chunked prefill** | Intercala trozos de prefill con decode para que un prompt largo no congele a los demás | Domina el trade-off throughput-latencia ([Sarathi-Serve](https://arxiv.org/abs/2403.02310)) |

Dos ideas que vale la pena interiorizar:

- **PagedAttention resolvió un problema de desperdicio, no de cómputo.** Los sistemas previos reservaban memoria contigua para el contexto máximo de cada petición y desperdiciaban la mayor parte por fragmentación. Al paginar el KV cache, cabe mucho más batch en la misma GPU — y más batch es directamente más throughput y menor costo por token.
- **El decoding especulativo es *lossless* en calidad.** El borrador solo afecta la velocidad, nunca la salida final, porque el modelo grande verifica cada token. Eso significa que puedes cuantizar agresivamente el borrador sin degradar el resultado.

El motor de referencia open source es **vLLM**, que implementa todo lo anterior. Ver también [Tema Complementario 10](comp10-contenedores-despliegue.md).

#### 11. Capacidad reservada vs pago por uso

| | Pago por uso (por tokens) | Capacidad reservada / aprovisionada |
|---|---|---|
| Costo | Variable, proporcional al consumo | Fijo (por hora/mes), independiente del uso |
| Latencia | Variable: compites por capacidad compartida | Estable y predecible |
| Riesgo | Picos de factura inesperados | Pagar capacidad ociosa |
| Cuándo | Desarrollo, cargas irregulares, arranque | Producción con volumen sostenido y SLA de latencia |

El punto de equilibrio se calcula: si tu consumo sostenido de tokens por hora, valorado a precio de lista, supera el costo por hora de la capacidad reservada, la reserva conviene. **La razón para reservar suele ser la latencia predecible, no el ahorro** — y un patrón común es híbrido: reserva para la carga base, pago por uso para los picos.

#### 12. FinOps: atribución, presupuestos y kill switch

No puedes controlar lo que no puedes atribuir.

- **Etiqueta cada llamada** en el punto de invocación con `tenant_id`, `user_id`, `feature` y `environment`. Sin esto solo tienes una factura mensual sin explicación.
- **Enruta todo por un gateway** (LiteLLM, Portkey, o el proxy que uses). Ahí centralizas atribución, límites, reintentos y failover entre proveedores.
- **Presupuestos por feature y por tenant.** Lleva el gasto acumulado y degrada progresivamente antes de cortar: apretar cuotas es mejor experiencia que un `429` súbito. Deja una ruta de override para el on-call.
- **Falla en abierto ante fallos del propio gateway.** Si la contabilidad se cae, deja pasar la petición y alerta; no tumbes el producto por un problema de medición.
- **Espera concentración extrema.** Es habitual que un puñado de tenants genere la mayoría del gasto. Cuando puedes verlo, puedes tarificarlo, limitarlo o enrutarlo a un modelo más pequeño.

Instrumenta con las convenciones de OpenTelemetry para GenAI (`gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`, `gen_ai.client.operation.duration`) y tendrás costo y latencia en el mismo tablero. Ver [Tema Complementario 6](comp6-observabilidad-opentelemetry.md).

---

### Presupuesto de latencia de referencia

Órdenes de magnitud para diseñar, no cifras para citar. Define el SLO **antes** de construir:

| Caso de uso | TTFT objetivo | E2E objetivo | Qué es innegociable |
|---|---|---|---|
| Voz en tiempo real | < 300 ms | continuo | TTFT y ITL constante; sin espacio para pipelines largos |
| Chat interactivo | < 1 s | 2-6 s con streaming | Streaming obligatorio |
| Autocompletado / sugerencias | < 200 ms | < 500 ms | Modelo pequeño y caché agresivo |
| Búsqueda con respuesta generada | < 1.5 s | < 8 s | Paralelizar retrieval y mostrar fuentes primero |
| Agente que ejecuta tareas | 2-5 s | 10-60 s | Feedback de progreso visible por paso |
| Generación de informes | Irrelevante | Minutos | Correr en segundo plano y notificar |
| Procesamiento masivo | Irrelevante | Horas | Usar batch API |

Y el reparto típico de un pipeline RAG conversacional, para saber dónde mirar primero:

```text
Reescritura de query    ▓▓                    100-400 ms
Búsqueda híbrida        ▓                      20-100 ms   ← paralelizable
Re-ranking              ▓▓                    100-300 ms
Prefill (contexto)      ▓▓▓▓             ∝ tokens de entrada  ← recortar contexto
─────────────────────── TTFT ──────────────────────────
Decode (streaming)      ▓▓▓▓▓▓▓▓    ∝ tokens de salida       ← limitar max_tokens
```

---

### Cuándo y cómo usar estas palancas

#### La regla que evita meses perdidos

> **Mide antes de optimizar.** Con tracing identifica qué paso es caro y cuál es lento — casi nunca son el mismo. Optimizar a ciegas produce complejidad sin ahorro, y peor: cada palanca de esta lista cambia el comportamiento del sistema, así que **cada una debe pasar por tu suite de evaluación** antes de llegar a producción. Un caché semántico mal calibrado no es un ahorro, es un bug silencioso. (Ver [Tema Complementario 3](comp3-llmops-genaiops.md).)

Los cuatro KPI mínimos: **costo por conversación**, **tokens p95**, **latencia p95** (desglosada en TTFT y E2E) y **cache hit rate**.

#### Tabla de decisión: síntoma → palanca

| Si observas... | Aplica | Esfuerzo | Riesgo |
|---|---|---|---|
| Factura alta con system prompt largo y repetido | **Prompt caching** (reordenar el prompt) | Horas | Casi nulo |
| La conversación se encarece turno a turno | **Ventana deslizante + resumen** | Días | Perder contexto relevante |
| Muchas preguntas repetidas o equivalentes | **Caché semántico** | Días | **Respuestas incorrectas si el umbral es laxo** |
| La mayoría de las tareas son simples pero usas el modelo caro | **Routing / cascada** | 1-2 semanas | Escalaciones mal calibradas pagan doble |
| Carga offline sin urgencia | **Batch API** | Horas | Ninguno si de verdad no es urgente |
| TTFT alto | **Recortar contexto**, caché de prefijo, modelo más chico | Días | Menos recall en RAG |
| El texto sale lento token a token | **Modelo más pequeño**, cuantización, speculative decoding | Variable | Calidad (salvo en especulación, que es lossless) |
| Se siente lento aunque el total esté bien | **Streaming** + feedback de progreso | Horas | Ninguno — hazlo siempre |
| Latencia total alta con llamadas independientes | **Paralelizar** | Horas | Ninguno |
| El agente da muchas vueltas | **Rediseñar tools** para menos round-trips | Días | Ninguno |
| Respuestas larguísimas que nadie lee | **`max_tokens`** + formato conciso | Horas | Truncar respuestas legítimas |
| Modelo de razonamiento en tareas triviales | **Bajar el esfuerzo** o cambiar de modelo | Horas | Calidad en tareas difíciles |
| Latencia impredecible con volumen sostenido | **Capacidad reservada** | Semanas (contrato) | Pagar capacidad ociosa |
| No sabes quién gasta | **Gateway + atribución por tenant** | 1-2 semanas | Ninguno |
| Self-hosting con GPUs infrautilizadas | **Continuous batching + PagedAttention** | Semanas | Complejidad operativa |

#### Orden de adopción recomendado

| Fase | Qué haces | Por qué en ese orden |
|---|---|---|
| **0. Instrumentar** | Tokens por llamada, costo por conversación, TTFT/E2E p95, desglose por paso | Sin esto todo lo demás es adivinar |
| **1. Gratis** | Streaming, `max_tokens`, paralelizar, reordenar el prompt para el caché, podar el system prompt | Horas de trabajo, cero riesgo, efecto inmediato |
| **2. Contexto** | Ventana deslizante + resumen, bajar top-k de RAG, podar esquemas de tools | Ataca costo y TTFT a la vez |
| **3. Modelo** | Evaluar el modelo pequeño en tus casos reales; si pasa, cambiar | Suele ser la mayor reducción individual |
| **4. Caché semántico** | Empezar con umbral conservador (~0.97) y bajarlo midiendo falsos positivos | Alto retorno, pero riesgo de correctitud real |
| **5. Routing / cascada** | Router o cascada con verificador, medido contra el golden set | Complejidad significativa; solo si 1-4 no alcanzaron |
| **6. Infraestructura** | Capacidad reservada, self-hosting, motor optimizado | Compromisos de plazo y costo operativo |

#### Cuándo NO optimizar

- **El volumen no lo justifica.** Con un gasto de decenas de dólares al mes, una semana de ingeniería en routing nunca se paga. Haz solo la fase 1 y vuelve cuando el tráfico crezca.
- **Todavía no sabes si el producto sirve.** Optimizar un piloto que puede cancelarse es trabajo tirado. Usa el modelo bueno, valida la hipótesis, optimiza después.
- **La calidad todavía no llega al mínimo.** Abaratar un sistema que aún no responde bien es acelerar en la dirección equivocada. Primero calidad, luego costo.
- **El ahorro es menor que el costo de mantenerlo.** Un caché semántico requiere monitoreo, ajuste de TTL y vigilancia de falsos positivos, para siempre. Si ahorra el 3%, no vale.
- **Estás optimizando el paso que no domina.** Recortar 200 ms de retrieval cuando el decode se lleva 4 segundos es ruido. Ataca siempre el término dominante.
- **No tienes evaluación.** Cada palanca cambia el comportamiento. Sin golden set no puedes distinguir "abaraté el sistema" de "degradé el sistema y todavía no me entero".

#### Cómo presentar el caso de negocio

La conversación con quien aprueba presupuesto no es sobre tokens, es sobre **costo unitario y margen**:

```text
Costo por conversación  =  gasto mensual del modelo / conversaciones del mes
Costo por tarea resuelta = gasto mensual / conversaciones que resolvieron el problema
```

La segunda métrica es la que importa: un modelo barato que necesita tres intentos es más caro que uno bueno que acierta a la primera. Modela el escenario a 10× del tráfico actual — es donde una arquitectura que hoy funciona puede volverse insostenible, y es el argumento que justifica invertir hoy.

---

### Errores comunes

- **Optimizar sin medir.** El error dominante. Complejidad añadida sin ahorro verificable.
- **Poner contenido variable al inicio del prompt.** Destruye el caché de prefijo y ni siquiera aparece como error.
- **No instrumentar los tokens cacheados.** Crees que el caching funciona y llevas meses sin un solo hit.
- **Umbral de caché semántico demasiado laxo.** Sirves respuestas equivocadas con confianza total, y no lo detectas porque el usuario no siempre reclama.
- **TTL único para todo el caché.** O sirves precios rancios o tiras hits válidos.
- **Ignorar el crecimiento del historial.** El costo por conversación se dispara con la longitud y nadie lo ve en la métrica promedio.
- **Confundir latencia real con percibida.** Sin streaming, un sistema perfectamente rápido se siente lento.
- **Llamadas independientes en serie.** El arreglo más barato de esta lista y el que más se olvida.
- **Cambiar a un modelo más barato sin evaluar.** Ahorras 80% y pierdes el 30% de las respuestas correctas; el ahorro real es negativo cuando cuentas el soporte.
- **Pagar razonamiento profundo por defecto.** El esfuerzo alto multiplica costo y TTFT en tareas que no lo necesitan.
- **No poner `max_tokens`.** Un bucle de generación puede costar cientos de dólares en una tarde.
- **Reservar capacidad antes de conocer el patrón de carga.** Pagar por GPU ociosa es peor que pagar por token.
- **Optimizar el modelo cuando el problema es la arquitectura.** El re-ranker mal configurado que manda 20 chunks al prompt cuesta más que cualquier diferencia de precio entre modelos.

---

### Fuentes para profundizar

Todas de acceso público y gratuito, sin registro ni paywall:

1. **[Understand LLM latency and throughput metrics — Anyscale Docs](https://docs.anyscale.com/llm/serving/benchmarking/metrics)** — La explicación más clara y agnóstica de TTFT, ITL, TPOT, TPS de sistema vs de usuario, RPS, goodput y percentiles, con las fórmulas exactas y qué influye en cada métrica. Es el vocabulario base de todo el tema.
2. **[Efficient Memory Management for LLM Serving with PagedAttention — Kwon et al., SOSP'23 (arXiv:2309.06180)](https://arxiv.org/abs/2309.06180)** — El paper de vLLM. Explica por qué el KV cache es el cuello de botella real del serving y cómo paginarlo multiplica el throughput 2-4×. Lectura obligada si haces self-hosting, y muy útil aunque no lo hagas: te enseña qué está pasando del otro lado de la API.
3. **[FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance — Chen, Zaharia y Zou (arXiv:2305.05176)](https://arxiv.org/abs/2305.05176)** — El trabajo fundacional. Organiza las estrategias en tres familias (*prompt adaptation*, *LLM approximation* y *LLM cascade*) y demuestra igualar el desempeño del mejor modelo individual con hasta **98% menos costo** — o mejorar su precisión 4% al mismo costo. Formaliza la idea de "el modelo más barato que resuelva el caso".
4. **[RouteLLM: Learning to Route LLMs with Preference Data — UC Berkeley, ICLR 2025 (arXiv:2406.18665)](https://arxiv.org/abs/2406.18665)** — Routers entrenados con datos de preferencia: >85% de reducción de costo manteniendo 95% del desempeño, con solo 14% del tráfico al modelo fuerte. Código en [lm-sys/RouteLLM](https://github.com/lm-sys/RouteLLM).
5. **[Documentación de vLLM](https://docs.vllm.ai/)** — El motor de inferencia open source de referencia: continuous batching, PagedAttention, cuantización, speculative decoding y prefix caching, con guías de tuning. [Repositorio](https://github.com/vllm-project/vllm) (Apache 2.0).
6. **[How continuous batching enables 23x throughput in LLM inference — Anyscale](https://www.anyscale.com/blog/continuous-batching-llm-inference)** — El artículo que popularizó el batching continuo, con benchmarks y la explicación visual de por qué el batching estático desperdicia GPU.
7. **[Fast Inference from Transformers via Speculative Decoding — Leviathan et al. (arXiv:2211.17192)](https://arxiv.org/abs/2211.17192)** — El paper original del decoding especulativo. La propiedad clave: es *lossless*, el borrador solo afecta la velocidad y nunca la salida.
8. **[Taming Throughput-Latency Tradeoff in LLM Inference with Sarathi-Serve (arXiv:2403.02310)](https://arxiv.org/abs/2403.02310)** — Chunked prefill: cómo evitar que un prompt largo congele a todos los demás usuarios. El tratamiento más riguroso de la tensión throughput vs latencia.
9. **[Semantic caching — Redis (guía y técnicas de optimización)](https://redis.io/blog/10-techniques-for-semantic-cache-optimization/)** — Guía práctica de umbrales, TTL, normalización de consultas y monitoreo de hit rate. Alternativa open source pura: [GPTCache](https://github.com/zilliztech/GPTCache).
10. **[LiteLLM](https://github.com/BerriAI/litellm)** — Gateway open source que unifica 100+ proveedores tras una sola API, con presupuestos, límites por clave, caché, failover y logging de costos. La pieza que hace posible la atribución y el routing sin acoplarte a un proveedor.
11. **[Batch API — documentación de OpenAI](https://developers.openai.com/api/docs/guides/batch)** — Referencia del patrón batch (50% de descuento, ventana de 24 h, formato JSONL). Anthropic y Google ofrecen equivalentes con la misma economía; el concepto es portable.
12. **[Token Economics: Managing AI Value in SaaS Model Token Costs — FinOps Foundation](https://www.finops.org/wg/token-economics-saas/)** — Cubre el ciclo completo desde la perspectiva financiera: fundamentos de la economía de tokens, atribución y visibilidad, las seis palancas de optimización de mayor impacto, y un marco de gobernanza *crawl-walk-run*. Es la referencia cuando la conversación deja de ser técnica y pasa a ser de márgenes y pricing.
