# Tema Complementario 2: Arquitecturas RAG avanzadas

### Descripción

El RAG "ingenuo" (embed → buscar top-k → pegar en el prompt) se queda corto con preguntas complejas, corpus grandes o conversaciones largas. Estas técnicas son el siguiente nivel que un ingeniero intermedio debe manejar, y son **independientes del proveedor**: los mismos patrones aplican con Azure AI Search, Elasticsearch, Qdrant, Weaviate, pgvector o un índice que escribas tú.

La literatura ([Gao et al., *RAG for LLMs: A Survey*](https://arxiv.org/abs/2312.10997)) organiza la evolución en tres paradigmas, y conviene tenerlos como mapa mental:

| Paradigma | Qué hace | Su límite |
|---|---|---|
| **Naive RAG** | indexar → recuperar top-k → generar | La query cruda es mala query; el chunk sin contexto no se encuentra; no hay verificación |
| **Advanced RAG** | agrega pre-retrieval (reescritura, routing) y post-retrieval (re-ranking, compresión) alrededor del mismo flujo lineal | Sigue siendo un solo paso de búsqueda: no itera ni razona |
| **Modular RAG** | módulos intercambiables + control de flujo: búsqueda iterativa, adaptativa, recursiva, con memoria | Complejidad, latencia y costo reales |

**La idea central:** RAG no es un componente, es una *canalización* con al menos ocho puntos de falla independientes. Pasar de 70% a 90%+ de respuestas útiles casi nunca es "mejorar el prompt": es identificar cuál de esos puntos está roto y mover exactamente esa palanca.

---

### El mapa de fallas: síntoma → causa → palanca

Probablemente la tabla más útil del tema. Cuando alguien diga "el RAG no funciona", clasifícalo primero.

| # | Falla | Síntoma observable | Palanca |
|---|---|---|---|
| 1 | Contenido ausente | El corpus simplemente no tiene la respuesta | Ingesta / cobertura de fuentes |
| 2 | Query mala | Pregunta vaga, elíptica o con jerga interna | Query rewriting, HyDE, multi-query |
| 3 | Chunk sin contexto | El fragmento correcto existe pero no se recupera | Contextual retrieval, parent-child, late chunking |
| 4 | Recall bajo | El doc correcto no entra en el top-50 | Búsqueda híbrida, más candidatos, mejores filtros |
| 5 | Precisión baja | Entra en el top-50 pero no en el top-5 | Re-ranking (cross-encoder) |
| 6 | Ruido en el contexto | Muchos chunks irrelevantes distraen al modelo | Compresión de contexto, menos k, routing |
| 7 | Pregunta "global" | "¿Cuáles son los temas dominantes del corpus?" | GraphRAG, RAPTOR (resúmenes jerárquicos) |
| 8 | Alucinación con contexto correcto | La evidencia estaba ahí y el modelo la ignoró | Prompt de grounding, citas obligatorias, verificación |

> [!TIP]
> Antes de tocar arquitectura, mide. Sin un set de evaluación no sabes en qué fila estás, y cada técnica de abajo cuesta latencia y dinero.

---

### Aspectos Clave

#### 1. Query rewriting, expansión y descomposición

La pregunta cruda del usuario suele ser una mala query de búsqueda. Antes de buscar:

- **Contextualización conversacional:** reescribe con un LLM incorporando el historial. `"¿y el precio?"` → `"¿cuál es el precio del plan Enterprise de X?"`. Es la técnica con mejor retorno por línea de código en cualquier chatbot multiturno.
- **Multi-query:** genera 3-5 variantes de la pregunta, busca con todas en paralelo y fusiona con **RRF**.
- **HyDE (Hypothetical Document Embeddings):** el LLM genera una *respuesta hipotética* y buscas con el embedding de ESA respuesta, no de la pregunta. La intuición: en el espacio vectorial los documentos se parecen más a respuestas que a preguntas. Funciona notablemente bien sin datos etiquetados ([Gao et al., ACL 2023](https://arxiv.org/abs/2212.10496)). Ojo: el documento hipotético puede alucinar detalles — sirve como *sonda vectorial*, nunca como respuesta.
- **Descomposición multi-hop:** si la pregunta requiere combinar hechos ("¿el proveedor con más incidencias en 2025 sigue en el contrato marco?"), divídela en sub-preguntas secuenciales donde la respuesta de una alimenta la siguiente.
- **Step-back prompting:** para preguntas muy específicas, primero pregunta lo general ("¿qué reglas rigen X?") y usa eso para anclar la búsqueda específica.

```python
# Multi-query + RRF: el patrón mínimo viable, sin dependencias
def rrf(listas_de_resultados, k=60):
    """Reciprocal Rank Fusion. k=60 es el valor empírico estándar."""
    puntajes = {}
    for lista in listas_de_resultados:
        for rank, doc_id in enumerate(lista, start=1):
            puntajes[doc_id] = puntajes.get(doc_id, 0) + 1 / (rank + k)
    return sorted(puntajes, key=puntajes.get, reverse=True)

variantes = llm(f"Genera 4 reformulaciones distintas de esta pregunta: {pregunta}")
listas = [buscar_hibrido(v, top=50) for v in variantes]   # idealmente en paralelo
candidatos = rrf(listas)[:50]
```

**Costo real:** cada variante es una búsqueda más. Multi-query con 4 variantes = 4× carga de búsqueda + 1 llamada extra al LLM en el camino crítico. Úsalo cuando el recall sea el cuello de botella, no "por si acaso".

#### 2. Búsqueda híbrida: el piso, no el techo

Los vectores capturan significado; **BM25** captura términos exactos. El ejemplo canónico: si el usuario busca `"error TS-999"`, el embedding recupera documentación sobre códigos de error en general y falla el match exacto; BM25 lo encuentra literalmente. Los SKUs, nombres propios, números de póliza y códigos internos son territorio de keyword.

BM25 extiende TF-IDF considerando la longitud del documento y aplicando una función de saturación a la frecuencia de términos, para que las palabras comunes no dominen. No es un algoritmo viejo que toleramos: es el complemento correcto de los vectores, y prácticamente todo motor serio lo implementa (Lucene/Elasticsearch/OpenSearch, Qdrant con sparse vectors, Weaviate, Vespa, Azure AI Search, `rank_bm25` en Python).

**Cómo fusionar las dos listas.** Dos familias:

| Método | Cómo | Cuándo |
|---|---|---|
| **RRF** (rank-based) | `score = Σ 1/(rank + k)`, típicamente `k = 60` | Default seguro: no requiere calibrar escalas |
| **Suma ponderada** (score-based) | `α · score_vec + (1-α) · score_bm25` normalizados | Cuando puedes calibrar y quieres controlar el sesgo por dominio |

RRF gana por defecto porque **los puntajes de distintos métodos no son comparables**: BM25 no tiene límite superior, la similitud coseno vive en un rango acotado, y un puntaje de fusión vive en otro rango distinto. Por eso los umbrales absolutos ("descarta todo lo menor a 0.75") no son portables entre métodos ni entre modelos. RRF sortea el problema usando solo la *posición*.

> [!NOTE]
> Consecuencia práctica: si tu pipeline filtra por puntaje mínimo, ese umbral hay que re-calibrarlo cada vez que cambias el modelo de embeddings, el motor o la forma de fusión.

#### 3. Re-ranking en dos etapas

El patrón: recupera **muchos** candidatos con un método barato y re-rankea **pocos** con un método caro.

- **Etapa 1 (recall):** búsqueda híbrida + filtros → 50-150 candidatos. Los **bi-encoders** codifican query y documento por separado, así que el índice se precalcula. Rapidísimo, menos preciso.
- **Etapa 2 (precisión):** un **cross-encoder** procesa el par `(query, chunk)` juntos en una sola pasada del transformer. Ve las interacciones término a término, por eso es mucho más preciso — y por eso no se puede precalcular ni escalar a millones de documentos.

```text
  bi-encoder                          cross-encoder
  ─────────────                       ──────────────
  emb(query)  ·  emb(doc)             transformer([query ; doc]) → score
  ↑ precalculable, O(1) por doc       ↑ no precalculable, O(n) llamadas
  ↑ millones de docs                  ↑ decenas de docs
```

Los experimentos de Anthropic sobre [contextual retrieval](https://www.anthropic.com/engineering/contextual-retrieval) usaron **top-150 → re-ranker → top-20**, y el re-ranking mejoró *todas* las configuraciones que probaron. Es, en relación mejora/esfuerzo, la técnica más rentable de esta lista.

**El panorama de re-rankers (2026):**

| Familia | Ejemplos | Notas |
|---|---|---|
| **Cross-encoders open source** | `BAAI/bge-reranker-v2-m3`, `mxbai-rerank`, `Qwen3-Reranker`, `ms-marco-MiniLM` | Self-hosted, licencia abierta, corren en una GPU modesta. `bge-reranker-v2-m3` es el caballo de batalla multilingüe |
| **APIs administradas** | Cohere Rerank, Voyage rerank, Jina Reranker | Cero infraestructura, costo por llamada, latencia de red |
| **Late interaction** | ColBERTv2, `jina-colbert` | Un vector **por token** y comparación MaxSim. Precisión cercana al cross-encoder con menor costo de consulta, a cambio de un índice mucho más grande |
| **Ranker integrado del motor** | Semantic ranker de Azure AI Search, Vespa ranking profiles, Elastic Learned Sparse | Sin fricción si ya estás en ese stack |
| **Ultra ligero** | FlashRank | CPU, milisegundos, para cuando el presupuesto de latencia es brutal |

Los benchmarks estándar para comparar son **BEIR**, **MTEB** y **MIRACL** (multilingüe), con `nDCG@10` como métrica dominante. Advertencia importante: los rankings públicos se miden en corpus académicos que **no son el tuyo**. Sirven para armar la lista corta; la decisión se toma con tu golden set.

**Cuánto pasar al LLM:** los experimentos de Anthropic encontraron que 20 chunks superaba a 10 y a 5, pero eso es específico de su dataset. Más contexto sube el recall y también el ruido, el costo y el efecto "lost in the middle". Mídelo en tu caso.

#### 4. Chunking inteligente

Cortar por número de caracteres es la decisión de diseño más subestimada y más dañina de un RAG.

- **Respetar la estructura:** partir por títulos, secciones, celdas de tabla y límites de párrafo en lugar de por offset. Una tabla cortada a la mitad es basura en ambos lados.
- **Parent-child (small-to-big) y sentence-window:** indexas y buscas con chunks pequeños (precisión de recuperación) pero entregas al LLM el chunk *padre* o una ventana de vecinos (contexto suficiente para responder). Desacopla la unidad de búsqueda de la unidad de lectura. LlamaIndex lo empaqueta como *auto-merging retriever* y *sentence-window retriever*.
- **Chunking semántico:** corta donde la similitud entre oraciones consecutivas cae por debajo de un umbral, en lugar de cada N tokens. Barato y a veces suficiente.
- **Contextual retrieval:** antepón a cada chunk 50-100 tokens de contexto generados por un LLM que lo sitúan dentro del documento, *antes* de embeddear y *antes* de construir el índice BM25:

  ```text
  original:        "The company's revenue grew by 3% over the previous quarter."

  contextualizado: "This chunk is from an SEC filing on ACME corp's performance in
                    Q2 2023; the previous quarter's revenue was $314 million.
                    The company's revenue grew by 3% over the previous quarter."
  ```

  Resultados medidos por Anthropic (tasa de fallo de recuperación en top-20, `1 - recall@20`):

  | Configuración | Tasa de fallo | Reducción |
  |---|---|---|
  | Baseline (embeddings) | 5.7% | — |
  | + Contextual Embeddings | 3.7% | **−35%** |
  | + Contextual BM25 | 2.9% | **−49%** |
  | + Re-ranking | 1.9% | **−67%** |

  El costo de indexación es sorprendentemente bajo con prompt caching (cargas el documento completo una vez y lo referencias por cada chunk): ~**1 USD por millón de tokens de documento** en su medición, usando un modelo pequeño y rápido para generar el contexto. Lo importante es que **los beneficios se acumulan**: contextual embeddings + contextual BM25 + re-ranking + top-20 es la configuración ganadora, no una sola de ellas.

- **Late chunking:** invierte el orden. Pasas el documento **completo** por un modelo de embeddings de contexto largo y *después* haces pooling de los embeddings por token en fragmentos. Cada chunk queda con información contextual de todo el documento **sin llamadas extra al LLM** ([arXiv:2409.04701](https://arxiv.org/abs/2409.04701)). El nombre es un guiño deliberado a *late interaction*: es el punto medio entre chunking naive y ColBERT.
- **RAPTOR:** construye un **árbol** agrupando chunks por similitud, resumiéndolos con un LLM y repitiendo recursivamente. En consulta se "colapsa" el árbol y se busca en todos los niveles a la vez, así que recuperas tanto el detalle (hoja) como la síntesis (nodo alto) ([arXiv:2401.18059](https://arxiv.org/abs/2401.18059), ICLR 2024).

| Técnica | Costo de indexación | Costo de consulta | Resuelve |
|---|---|---|---|
| Estructural / parent-child | Nulo | Nulo | Chunks mutilados, falta de contexto |
| Chunking semántico | Bajo (embeddings) | Nulo | Cortes en mitad de una idea |
| Contextual retrieval | Medio (1 llamada LLM por chunk) | Nulo | Chunk sin referentes ("la compañía", "el trimestre") |
| Late chunking | Bajo (sin LLM) | Nulo | Lo mismo, sin costo de LLM |
| RAPTOR | Alto | Bajo | Preguntas que exigen síntesis multi-documento |

#### 5. GraphRAG

Además de vectores, construye un **grafo de conocimiento**: un LLM extrae entidades, relaciones y afirmaciones del corpus; luego se hace clustering jerárquico del grafo (algoritmo **Leiden**) y se generan **resúmenes de comunidad** de abajo hacia arriba.

Esto habilita un tipo de pregunta que el RAG vectorial simplemente no puede responder, porque la respuesta **no vive en ningún chunk**: *"¿cuáles son los temas dominantes en todo el corpus?"*, *"¿cómo se relacionan estos dos proyectos que nunca se mencionan juntos?"*. Baseline RAG falla en dos escenarios concretos y bien identificados: cuando hay que *conectar puntos* entre piezas dispersas de información, y cuando hay que *entender holísticamente* conceptos resumidos sobre una colección grande.

Modos de consulta del proyecto [microsoft/graphrag](https://github.com/microsoft/graphrag) (open source, MIT):

| Modo | Para qué | Cómo funciona |
|---|---|---|
| **Global Search** | Preguntas holísticas sobre todo el corpus | Recorre los resúmenes de comunidad (map-reduce) |
| **Local Search** | Preguntas sobre entidades concretas | Parte de la entidad y se expande a vecinos |
| **DRIFT Search** | Entidades concretas *con* contexto global | Local + información de comunidad |
| **Basic Search** | Lo que ya resolvía bien el RAG clásico | Top-k vectorial estándar |

**La advertencia de costos:** indexar con GraphRAG completo significa correr un LLM sobre todo el corpus para extraer el grafo y resumir cada comunidad. Es caro y hay que re-hacerlo cuando el corpus cambia. **LazyGraphRAG** existe precisamente por eso: difiere el trabajo del LLM al momento de la consulta, con costo de indexación equivalente al de RAG vectorial (≈0.1% del GraphRAG completo) y calidad comparable a Global Search con un costo de consulta órdenes de magnitud menor.

**Alternativas del ecosistema:** el patrón grafo + vectores no es exclusivo de un proyecto. Neo4j lo integra con búsqueda vectorial nativa, LlamaIndex tiene `PropertyGraphIndex`, y hay implementaciones como LightRAG y `nano-graphrag` para quien quiera algo más ligero. Y si tu dominio *ya* tiene un grafo o una ontología (catálogos de producto, historiales clínicos, cadenas de suministro), no necesitas que un LLM lo invente: úsalo.

#### 6. Agentic RAG

El salto conceptual: la recuperación deja de ser un paso fijo del pipeline y se convierte en una **decisión del agente**. El agente decide *si* buscar, *dónde* (múltiples índices y tools), *cuántas veces* (búsquedas iterativas hasta tener evidencia suficiente) y *si su respuesta se sostiene*.

Las cuatro capacidades que organizan estos sistemas ([Singh et al., *Agentic RAG: A Survey*, arXiv:2501.09136](https://arxiv.org/abs/2501.09136)):

1. **Comprensión y planeación de la consulta** — interpretar y elegir estrategia.
2. **Orquestación de tools y recuperación** — decidir cuándo y de dónde recuperar.
3. **Razonamiento multi-hop y descomposición** — partir el problema en sub-tareas.
4. **Auto-reflexión** — criticar la propia salida y reintentar si algo falla.

Patrones nombrados que conviene reconocer:

| Patrón | Idea | Cuándo importa |
|---|---|---|
| **Self-RAG** | El modelo emite tokens de reflexión que deciden si recuperar y si la generación está fundamentada | Corpus donde recuperar de más introduce ruido |
| **CRAG** (Corrective RAG) | Un evaluador califica lo recuperado; si es malo, corrige: reescribe la query, busca en la web, descarta | Corpus con cobertura irregular |
| **Adaptive-RAG** | Clasifica la dificultad de la pregunta y la enruta a una estrategia proporcional (sin recuperación / una pasada / iterativo) | La forma correcta de no pagar latencia agéntica en preguntas triviales |
| **RAPTOR + agente** | Recuperación jerárquica guiada por el agente | Preguntas que mezclan detalle y síntesis |

El esqueleto, sin framework:

```python
evidencia, intentos = [], 0
while intentos < 3:
    plan = llm(f"Dada la pregunta y la evidencia actual, "
               f"¿qué falta buscar? Responde 'SUFICIENTE' si ya alcanza.\n"
               f"Pregunta: {pregunta}\nEvidencia: {resumir(evidencia)}")
    if "SUFICIENTE" in plan:
        break
    evidencia += rerank(buscar_hibrido(plan, top=50))[:8]
    intentos += 1

respuesta = llm(prompt_con_grounding(pregunta, evidencia))
if not esta_fundamentada(respuesta, evidencia):     # verificador barato
    respuesta = "No encontré evidencia suficiente para responder."
```

**El presupuesto que nadie calcula:** cada iteración es una llamada al LLM más una búsqueda más un re-ranking. Tres iteraciones pueden triplicar la latencia y el costo frente a una sola pasada. Por eso Adaptive-RAG —clasificar primero la dificultad— no es un refinamiento opcional, es lo que hace viable el patrón en producción.

**Servicios administrados.** Varios proveedores empaquetan este patrón: la recuperación agéntica de Azure AI Search (planeación de subconsultas con LLM, ejecución paralela, reordenamiento semántico y citas, con un parámetro de *esfuerzo de razonamiento* — `minimal` / `low` / `medium` — que decide cuánto LLM se gasta en planear), Vertex AI Search, Amazon Bedrock Knowledge Bases. Todos comparten un rasgo económico que importa: el cobro pasa de ser **por consulta** a ser **por token**, y escala con el *volumen de texto reordenado*, no con el número de preguntas. Si vas por ahí, presupuesta sobre chunks reordenados × tokens por chunk. En Azure, esto es además el motor detrás de [Foundry IQ](../modulo2/tema6-foundry-iq.md).

#### 7. Routing, filtros y seguridad

Clasifica la pregunta *antes* de buscar (¿RRHH, legal, producto?) y busca solo donde corresponde, con filtros de metadatos: fecha, departamento, idioma, tipo de documento, versión, permisos. Menos ruido = mejores respuestas, menor costo y menor superficie de riesgo.

- **Filtros de seguridad (security trimming):** el filtro por permisos del usuario **no es una optimización, es un control de seguridad**. Si un usuario no debe ver un documento, ese documento no debe entrar al contexto del LLM — porque una vez ahí, el modelo lo puede citar. La implementación típica es guardar los identificadores de grupo/rol como metadato del chunk y filtrar por la identidad de quien pregunta. Sincronizar ACLs es tedioso y es exactamente el trabajo que no se puede saltar.
- **Prefiltro vs postfiltro:** filtrar *antes* de la búsqueda vectorial preserva el recall (el índice ANN busca dentro del subconjunto válido); filtrar *después* puede dejarte con 2 resultados de 50 porque los otros 48 se descartaron. En filtros selectivos, prefiltra — y verifica que tu motor realmente lo haga, porque no todos lo hacen igual.
- **Routing:** un clasificador barato (un LLM pequeño, o incluso un clasificador clásico entrenado) decide el destino. Bonus: el router también puede decidir "esto no necesita RAG" y responder directo.

#### 8. Compresión de contexto y caché semántico

Dos optimizaciones que casi siempre se olvidan:

- **Compresión de contexto:** en lugar de pegar los 20 chunks completos, extrae de cada uno solo las frases relevantes a la pregunta (con un modelo barato) o descarta los que no aportan. Reduce ruido, tokens y latencia a la vez. LangChain lo expone como `ContextualCompressionRetriever`; hacerlo a mano son 20 líneas.
- **Caché semántico:** antes de ejecutar el pipeline completo, busca si una pregunta semánticamente equivalente ya fue respondida. En dominios como soporte, donde la distribución de preguntas tiene una cola muy corta, esto elimina un porcentaje enorme del tráfico. Cuidado con el umbral de similitud: demasiado laxo y sirves la respuesta equivocada con toda confianza.

#### 9. Evaluación específica de RAG (la tríada)

No puedes optimizar lo que no mides. La **tríada RAG** es el diagnóstico mínimo:

| Métrica | Pregunta que responde | Si falla, el problema está en |
|---|---|---|
| **Context relevance** | ¿Lo recuperado es pertinente? | Búsqueda, chunking, filtros, embeddings |
| **Groundedness / faithfulness** | ¿La respuesta se apoya en lo recuperado? | Prompt de grounding, modelo, exceso de ruido |
| **Answer relevance** | ¿La respuesta atiende la pregunta? | Entendimiento de la pregunta, reescritura, routing |

Las tres se implementan típicamente con **LLM-as-a-judge**. Frameworks abiertos y gratuitos: **Ragas** (`context_precision`, `context_recall`, `faithfulness`, `response_relevancy`, `noise_sensitivity`), **TruLens** (que popularizó el término "RAG triad"), **DeepEval** y **Phoenix/Arize**.

Métricas complementarias que separan un eval de juguete de uno útil:

- **Recall@k / MRR / nDCG** sobre un set etiquetado de `(pregunta, chunk correcto)`. Es la única forma de medir la etapa de recuperación **aislada** del generador. Si no separas las dos, no sabes a quién culpar.
- **Noise sensitivity:** ¿cuánto se degrada la respuesta cuando metes chunks irrelevantes? Predice qué tan alto puedes subir k.
- **Tasa de abstención:** ¿el sistema dice "no lo sé" cuando la evidencia no está? Un RAG que nunca se abstiene está alucinando.
- **Costo y latencia p95 por pregunta.** Van en el mismo tablero que la calidad, o vas a "mejorar" el sistema hasta volverlo inusable.

**Cómo construir el set:** genera preguntas sintéticas desde tus propios documentos (Ragas tiene generadores para esto), revísalas a mano, y congela 100-200 casos como *golden set*. Incluye deliberadamente preguntas **sin respuesta en el corpus** para medir abstención. Cualquier cambio de arquitectura se juzga contra ese set, no contra la impresión de que "se siente mejor".

---

### Pipeline avanzado de referencia

```text
Pregunta + historial
  │
  ├─> ¿caché semántico?  ── hit ─────────────────────────────> responder
  │
  ├─> router / clasificador ─> ¿necesita RAG? ── no ─────────> responder directo
  │                            └─> ¿qué fuente(s)? ¿qué dificultad?
  │
  ├─> reescritura (LLM) ─> multi-query / HyDE / descomposición
  │
  ├─> búsqueda híbrida + PREfiltros (metadatos + permisos)
  │      · keyword (BM25) + vectorial (ANN), en paralelo
  │      · fusión con RRF  →  50-150 candidatos
  │
  ├─> re-ranker (cross-encoder)  →  top 5-20
  │
  ├─> ensamblado de contexto
  │      · parent chunks / ventana de vecinos
  │      · compresión: solo frases relevantes
  │      · IDs de cita por chunk
  │
  ├─> LLM genera con instrucciones de grounding + citas obligatorias
  │
  └─> verificación de groundedness
         ├─ pasa  ──> responder con citas
         └─ falla ──> re-buscar (nueva query) | abstenerse
```

Cada bloque es opcional e independiente. **Ese es el punto:** actívalos uno por uno, mide el delta, y quédate solo con los que pagan su latencia.

---

### Cuándo y cómo usar cada técnica

#### La regla que ahorra semanas

> **No empieces por aquí.** Construye primero un RAG con búsqueda híbrida, chunking estructural y un set de evaluación de 100 preguntas. Ese baseline resuelve más casos de los que la gente espera, y sin él no puedes saber si una técnica avanzada te ayudó o solo te encareció el pipeline.

#### Tabla de decisión: síntoma → qué activar

| Si observas... | Activa | Costo añadido | Riesgo |
|---|---|---|---|
| El usuario pregunta "¿y eso?" y el bot se pierde | **Reescritura conversacional** | 1 llamada LLM barata | Casi nulo — hazlo siempre en multiturno |
| Términos exactos (SKUs, códigos) no se encuentran | **Búsqueda híbrida** | Nulo | Nulo — es el default correcto |
| El doc correcto está en el top-50 pero no en el top-5 | **Re-ranking** | +100-300 ms | Bajo |
| El doc correcto no aparece en absoluto | **Multi-query + RRF**, luego **HyDE** | N× búsquedas + 1 LLM | Latencia |
| Chunks correctos pero sin referentes ("la compañía") | **Contextual retrieval** o **late chunking** | Indexación (una vez) | Hay que re-indexar todo |
| Respuestas incompletas en preguntas multi-parte | **Descomposición** / **agentic RAG** | Alto (iterativo) | Latencia visible al usuario |
| "¿Qué temas dominan el corpus?" no se puede responder | **GraphRAG** / **LazyGraphRAG** / **RAPTOR** | Indexación alta | Costo de re-indexado continuo |
| Mezcla de dominios y respuestas contaminadas | **Routing + filtros de metadatos** | Nulo | Router mal calibrado |
| Fuga de documentos que el usuario no debe ver | **Filtros de permisos** | Nulo | **Es seguridad, no opcional** |
| Costo alto con preguntas repetitivas | **Caché semántico** | Nulo | Umbral laxo → respuesta equivocada |
| Cita cosas que no están en el contexto | **Prompt de grounding + verificación** | 1 llamada extra | Bajo |
| Contexto larguísimo y el modelo ignora el medio | **Compresión de contexto**, bajar k | Nulo o negativo | Perder evidencia útil |

#### Orden de adopción recomendado

| Fase | Qué haces | Por qué en ese orden |
|---|---|---|
| **0. Instrumentar** | Golden set de 100-200 preguntas + tríada RAG + trazas de qué se recuperó | Sin esto, todo lo demás es adivinar |
| **1. Fundamentos** | Chunking estructural, búsqueda híbrida, prefiltros, prompt de grounding con citas | Costo cero o casi cero, ganancia grande |
| **2. Precisión** | Re-ranking con top-50 → top-10 | Mejor relación mejora/latencia de toda la lista |
| **3. Recall** | Reescritura conversacional; luego multi-query/HyDE si sigue faltando recall | Solo si la fase 2 no lo resolvió |
| **4. Contexto** | Contextual retrieval o late chunking, parent-child | Implica re-indexar: hazlo cuando ya sepas que hace falta |
| **5. Razonamiento** | Agentic RAG, descomposición, verificación con re-búsqueda | Cuando las preguntas reales son genuinamente complejas |
| **6. Estructura global** | GraphRAG / RAPTOR | Solo si tienes preguntas de síntesis sobre todo el corpus |

#### Cuándo NO usar RAG avanzado

Esta lista es tan importante como las técnicas:

- **El corpus cabe en el contexto.** Anthropic lo dice sin rodeos: si tu base de conocimiento es menor a ~200,000 tokens (unas 500 páginas), métela completa en el prompt y usa **prompt caching**. No necesitas RAG, ni chunking, ni re-ranker, ni evaluación de recuperación. La solución más simple suele ser la correcta.
- **Los datos son estructurados.** Si la respuesta vive en una tabla ("ventas del Q2 por región"), la herramienta correcta es **text-to-SQL** o una API, no búsqueda semántica. Un embedding no sabe sumar ni agrupar.
- **El problema es de formato o tono, no de conocimiento.** Eso es prompt engineering o fine-tuning, no recuperación. (Ver [Tema 7 del Módulo 1](../modulo1/tema7-prompt-vs-rag-vs-finetuning.md).)
- **La latencia es el requisito duro.** En voz en tiempo real o autocompletado, un pipeline con multi-query + re-ranker + verificación no cabe en el presupuesto. Recorta a búsqueda híbrida + re-ranker ligero, cachea agresivo y acepta menos recall.
- **El corpus cambia cada hora.** GraphRAG y RAPTOR requieren re-indexación costosa. Evalúa LazyGraphRAG o quédate en híbrido + re-ranking.
- **No tienes evaluación.** Sin golden set, agregar técnicas es agregar variables sin instrumentos: la forma más rápida de terminar con un pipeline caro que nadie sabe si mejoró.

#### Presupuesto de latencia orientativo

Órdenes de magnitud para razonar sobre el diseño, no números para citar:

| Etapa | Latencia típica | ¿Se puede sacar del camino crítico? |
|---|---|---|
| Caché semántico (lookup) | 5-20 ms | Ya es el atajo |
| Reescritura de query | 100-400 ms | No — bloquea la búsqueda |
| Búsqueda híbrida | 20-100 ms | Sí, paralelizable entre variantes |
| Re-ranking (50 chunks) | 100-300 ms | Interno al modelo |
| Generación (streaming) | 500 ms - 3 s | No, pero el streaming lo disimula |
| Verificación de groundedness | 200-800 ms | Sí — puede correr sobre la respuesta ya emitida |
| Iteración agéntica extra | +1 ciclo completo | Solo evitándola (Adaptive-RAG) |

Regla práctica: si una etapa no mejora la tríada RAG en tu golden set, no merece su latencia.

---

### Errores comunes

- **Agregar técnicas sin medir.** El error dominante: cinco técnicas activas y ninguna evidencia de que alguna ayudó.
- **Re-rankear muy pocos candidatos.** Si le pasas 10 al re-ranker, solo puede reordenar 10. El valor está en recuperar 50-150 y filtrar.
- **Poner umbrales absolutos de puntaje.** BM25, similitud coseno y RRF viven en escalas distintas e incomparables. Los umbrales no son portables entre métodos ni entre modelos.
- **Postfiltrar cuando debías prefiltrar.** Te quedas con 3 resultados de 50 y culpas al embedding.
- **Cambiar el modelo de embeddings sin re-indexar.** Vectores de modelos distintos no son comparables — ni entre versiones del mismo modelo.
- **Tratar los permisos como una feature del roadmap.** Si el chunk entra al contexto, el LLM lo puede citar. El filtro por identidad va desde el día uno.
- **Confiar en que el LLM se apegará al contexto.** Sin instrucciones explícitas de grounding, citas obligatorias y verificación posterior, va a rellenar huecos con conocimiento paramétrico.
- **Usar HyDE como respuesta.** El documento hipotético existe para buscar. Puede estar completamente equivocado en los hechos.
- **Elegir el re-ranker por el leaderboard.** BEIR y MTEB se miden en corpus que no son el tuyo. Sirven para la lista corta, no para la decisión.
- **Ignorar el costo de indexación.** GraphRAG completo y contextual retrieval sobre millones de chunks son facturas reales. Estima antes, no después.
- **No registrar qué se recuperó.** Sin trazas de los chunks entregados en cada respuesta, depurar una alucinación es imposible.

---

### Fuentes para profundizar

Todas de acceso público y gratuito, sin registro ni paywall:

1. **[Retrieval-Augmented Generation for Large Language Models: A Survey — Gao et al. (arXiv:2312.10997)](https://arxiv.org/abs/2312.10997)** — El survey de referencia. De aquí sale la taxonomía Naive → Advanced → Modular RAG y el desglose retrieval / generation / augmentation. Si solo lees una cosa de esta lista, que sea esta.
2. **[Introducing Contextual Retrieval — Anthropic Engineering](https://www.anthropic.com/engineering/contextual-retrieval)** — El estudio con números duros (−35% / −49% / −67% en tasa de fallo), el prompt de contextualización completo, el costo por millón de tokens y la nota honesta de cuándo NO usar RAG. El [cookbook](https://platform.claude.com/cookbook/capabilities-contextual-embeddings-guide) trae la implementación ejecutable.
3. **[Agentic Retrieval-Augmented Generation: A Survey — Singh et al. (arXiv:2501.09136)](https://arxiv.org/abs/2501.09136)** — Taxonomía de arquitecturas agénticas (single-agent, multi-agent, jerárquica, correctiva, adaptativa, basada en grafos), con Self-RAG, CRAG y Adaptive-RAG situados en el mapa.
4. **[GraphRAG — documentación oficial](https://microsoft.github.io/graphrag/)** — Proceso de indexación (Leiden, resúmenes de comunidad), los cuatro modos de consulta explicados con notebooks ejecutables, y guía de prompt tuning. Código en [microsoft/graphrag](https://github.com/microsoft/graphrag) (MIT), [paper](https://arxiv.org/pdf/2404.16130) y [anuncio de LazyGraphRAG](https://www.microsoft.com/en-us/research/blog/lazygraphrag-setting-a-new-standard-for-quality-and-cost/) con los números de costo.
5. **[RAG_Techniques — NirDiamant (GitHub)](https://github.com/NirDiamant/RAG_Techniques)** — Colección de notebooks ejecutables con casi todas las técnicas de este documento implementadas y comparadas. El mejor puente entre la teoría y el código.
6. **[Ragas — métricas disponibles](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/)** — Definiciones operativas de `faithfulness`, `context_precision`, `context_recall`, `noise_sensitivity` y `response_relevancy`, más generación de sets de prueba sintéticos. Open source ([repo](https://github.com/vibrantlabsai/ragas)).
7. **[The RAG Triad — TruLens](https://www.trulens.org/getting_started/core_concepts/rag_triad/)** — La explicación más clara de context relevance / groundedness / answer relevance y cómo encadenarlas como diagnóstico secuencial.
8. **[Advanced Retrieval Strategies + Query Transformations — LlamaIndex](https://developers.llamaindex.ai/python/framework/optimizing/advanced_retrieval/advanced_retrieval/)** — Catálogo práctico de patrones (HyDE, descomposición, auto-merging, sentence-window, recursive retrieval) con código. Complemento: el [post de LangChain sobre query transformations](https://www.langchain.com/blog/query-transformations).
9. **[Precise Zero-Shot Dense Retrieval without Relevance Labels (HyDE) — arXiv:2212.10496](https://arxiv.org/abs/2212.10496)** — El paper original, con [implementación de referencia](https://github.com/texttron/hyde).
10. **[Late Chunking: Contextual Chunk Embeddings — arXiv:2409.04701](https://arxiv.org/abs/2409.04701)** y **[RAPTOR — arXiv:2401.18059](https://arxiv.org/abs/2401.18059)** — Las dos alternativas al contextual retrieval: una sin costo de LLM, otra con jerarquía de resúmenes. [Código de RAPTOR](https://github.com/parthsarthi03/raptor); [explicación divulgativa de late chunking](https://jina.ai/news/late-chunking-in-long-context-embedding-models/).
11. **[awesome-rerankers (GitHub)](https://github.com/agentset-ai/awesome-rerankers)** — Lista curada y actualizada de modelos de re-ranking, librerías y benchmarks. Punto de partida para armar tu lista corta; modelos abiertos como [`BAAI/bge-reranker-v2-m3`](https://huggingface.co/BAAI/bge-reranker-v2-m3) se descargan y corren sin costo de API.
12. **[Puntuación de búsqueda híbrida (RRF) — Microsoft Learn](https://learn.microsoft.com/es-es/azure/search/hybrid-search-ranking)** *(español)* — La explicación más clara y accesible de `1/(rank + k)` con ejemplos numéricos, ponderación de consultas y por qué los puntajes de distintos métodos no se comparan. Útil aunque no uses Azure; imprescindible si presentas el AI-103.
