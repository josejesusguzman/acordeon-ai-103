# Tema Complementario 1: Embeddings y bases de datos vectoriales a fondo

### Descripción
Los embeddings son la tecnología que hace posible RAG, la búsqueda semántica, la deduplicación, la clasificación por similitud, el *semantic caching* y la memoria de agentes. Entenderlos "por dentro" —qué son geométricamente, cómo se indexan, cómo se comprimen y por qué fallan— y conocer las bases vectoriales más allá de Azure AI Search te permite diseñar, dimensionar y depurar cualquier sistema de recuperación en lugar de tratarlo como una caja negra.

---

### Aspectos Clave

#### 1. Qué es un embedding (y qué NO es)

Un embedding es un vector de números reales (p. ej. 1536 o 3072 dimensiones con `text-embedding-3`) que ubica un fragmento de texto en un **espacio vectorial** donde la *distancia geométrica* aproxima la *distancia semántica*. Textos con significado parecido caen cerca; textos distintos caen lejos.

- **No es un resumen ni una compresión reversible.** No puedes reconstruir el texto original desde el vector (aunque existen ataques de inversión parciales: trata los vectores como datos sensibles).
- **No es una tabla de sinónimos.** El significado emerge del entrenamiento **contrastivo**: al modelo se le muestran pares positivos (pregunta ↔ respuesta correcta) y negativos, y se le entrena para acercar los primeros y alejar los segundos. Por eso los embeddings modernos funcionan bien para *recuperación*: fueron entrenados exactamente para esa tarea.
- **Cada dimensión no significa nada por sí sola.** No hay una dimensión "formalidad" o "tema legal". El significado está distribuido; solo las *relaciones entre vectores* son interpretables.

#### 2. Métricas de similitud: cuál usar y por qué

| Métrica | Fórmula | Rango | Cuándo |
|---|---|---|---|
| **Coseno** | `a·b / (‖a‖‖b‖)` | −1 a 1 | Default para texto. Ignora la magnitud, solo compara dirección |
| **Producto punto** | `a·b` | ℝ | Más rápido; **equivale al coseno si los vectores están normalizados** |
| **Euclidiana (L2)** | `‖a−b‖` | ≥ 0 | Equivale al coseno (en orden de ranking) si están normalizados |

**Clave práctica:** los modelos de OpenAI, Cohere y la mayoría de los modernos devuelven vectores **ya normalizados a norma 1**. En ese caso las tres métricas producen *el mismo ranking* y puedes usar producto punto por velocidad. Si truncas dimensiones (MRL), **debes re-normalizar** o el coseno se distorsiona.

> Ojo con la intuición de los números: un coseno de 0.75 puede ser "muy relacionado" en un modelo y "casi nada" en otro. Los umbrales absolutos **no son transferibles entre modelos**; calibra siempre con tus propios datos.

#### 3. Propiedades y limitaciones que debes conocer

- **Son específicos del modelo.** NUNCA compares vectores de modelos distintos, ni siquiera versiones distintas del mismo modelo. Si cambias de modelo de embeddings, **re-indexas todo el corpus**. Versiona el nombre del modelo como metadato del índice.
- **Matryoshka (MRL).** `text-embedding-3-small/large` fueron entrenados con *Matryoshka Representation Learning*: la pérdida se calcula simultáneamente a varias dimensionalidades (p. ej. 3072, 1024, 512, 256…), lo que obliga al modelo a **concentrar la información más importante al principio del vector**. Resultado: puedes quedarte con un prefijo del vector y perder muy poca calidad. `text-embedding-3-large` truncado a 256 dims supera a `text-embedding-ada-002` completo (1536) en MTEB.
  - Matiz importante: si pides el vector con el parámetro `dimensions` de la API, el resultado **no es exactamente** el prefijo del vector largo — la API trunca *y re-normaliza*.
- **Asimetría pregunta ↔ documento.** Una pregunta ("¿cómo reinicio mi contraseña?") y su respuesta (un manual) no se "parecen" léxicamente. De ahí técnicas como **HyDE** (buscar con una respuesta hipotética) o modelos con *prefijos de instrucción* (`query:` / `passage:`, como en E5, BGE o Qwen3-Embedding).
- **Dilución por longitud.** El embedding captura el significado *global* del fragmento. Un texto de 4000 tokens produce un vector "promedio" que no representa bien ninguno de sus detalles → **por eso el chunking importa tanto** (ver punto 4).
- **Entidades exactas se pierden.** SKUs, códigos de error, números de versión, nombres propios raros, flags de CLI: el espacio semántico los aplana ("v2.1.3" y "v2.1.4" quedan casi encima). Esto **no se arregla con un mejor modelo**; se arregla con búsqueda híbrida (punto 7).
- **Sesgo de idioma y dominio.** Un modelo multilingüe general puede fallar en jerga médica, legal o de tu empresa. Mide antes de asumir.
- **Anisotropía.** Los embeddings tienden a concentrarse en un cono estrecho del espacio: por eso casi cualquier par de textos da coseno "alto" (0.6–0.8). Lo que importa es el *ranking relativo*, no el valor absoluto.

#### 4. Del texto al vector: el pipeline de indexación

```text
Documento crudo
  └─> Extracción (OCR / parseo de PDF, DOCX, HTML)
       └─> Limpieza (quitar boilerplate, navegación, footers)
            └─> Chunking (respetando estructura: títulos, secciones, tablas)
                 └─> Enriquecimiento (metadatos, título del documento, resumen contextual)
                      └─> Embedding (batch, con reintentos y control de rate limit)
                           └─> Indexación (vector + campos filtrables + texto original)
```

**Chunking — reglas prácticas actuales:**

| Tipo de contenido | Tamaño sugerido | Solape |
|---|---|---|
| FAQ / Q&A corto | ~256 tokens | 0–10 % |
| Documentación general | **~512 tokens (default razonable)** | 10–15 % |
| Legal / técnico denso | ~1024 tokens | 10–20 % |

- **Parent-child (jerárquico)** es el patrón dominante en producción: indexas chunks *pequeños* para precisión de búsqueda, pero entregas al LLM el chunk *padre* (o el documento) para contexto.
- **Contextual retrieval:** antepón 1–2 frases que sitúen el chunk en su documento ("Este fragmento del manual de RRHH 2026, sección Vacaciones, explica…"). Mejora el recall notablemente y cuesta poco.
- Estudios recientes muestran que **la configuración de chunking influye tanto o más en la calidad final que la elección del modelo de embeddings**. Es la palanca más barata y la que más se descuida.

#### 5. Índices vectoriales: cómo escalan

Comparar la consulta contra millones de vectores uno a uno (**kNN exacto / exhaustivo**) es O(N·d) — exacto pero lento. Por eso se usan índices **ANN (Approximate Nearest Neighbor)**, que aceptan perder algo de *recall* a cambio de latencia.

| Algoritmo | Idea | Fuerte en | Débil en | Dónde lo ves |
|---|---|---|---|---|
| **kNN exhaustivo** | Fuerza bruta | Recall 100 %, ideal como *ground truth* y para índices pequeños o muy filtrados | Latencia y CPU a escala | Azure AI Search (`exhaustiveKnn`), pgvector sin índice |
| **HNSW** | Grafo multinivel navegable (tipo *skip list* en el espacio vectorial) | Latencia baja + recall alto; el estándar de facto | Consume mucha **RAM**; borrados costosos | Azure AI Search, pgvector, Qdrant, Redis, Elasticsearch |
| **IVF (+ PQ)** | Particiona en celdas + comprime con *product quantization* | Poca RAM, corpus enormes | Recall algo menor; requiere entrenar el índice | FAISS, pgvector (`ivfflat`), Milvus |
| **DiskANN** | Grafo optimizado para **SSD**, no para RAM | Costo bajo por vector a escala masiva | Latencia algo mayor que HNSW puro en memoria | Azure Cosmos DB, `pgvectorscale` |

**Parámetros de HNSW (los tres que importan):**

| Parámetro | Qué controla | Subirlo… | Default en Azure AI Search |
|---|---|---|---|
| `m` | Enlaces bidireccionales por nodo | ↑ recall, ↑ RAM, ↑ tamaño de índice | `4` (rango 4–10) |
| `efConstruction` | Vecinos explorados **al construir** | ↑ calidad del grafo, ↑ tiempo de indexación (no afecta latencia de consulta) | `400` (rango 100–1000) |
| `efSearch` | Vecinos explorados **al consultar** | ↑ recall, ↑ latencia (no afecta RAM) | `500` (rango 100–1000) |

> Regla mental: `efConstruction` se paga **una vez** (indexación), `efSearch` se paga **en cada consulta**, `m` se paga **en memoria para siempre**. Pasar `efSearch` de 100 a 400 puede llevar el recall de ~90 % a ~98 % duplicando la latencia.
>
> **`m` y `efConstruction` no se pueden cambiar sin reconstruir el índice; `efSearch` sí es ajustable.** Decídelos con cuidado.

#### 6. Compresión: cómo pagar menos por el mismo recall

Este es el tema donde más ha avanzado el ecosistema y donde más dinero se ahorra.

- **Cuantización escalar (SQ, int8):** cada float32 se mapea a un entero de 8 bits usando el rango (típicamente percentil 1–99) dividido en 256 niveles → **~4× menos tamaño de índice vectorial**.
- **Cuantización binaria (BQ, 1 bit):** cada componente se reduce a 0/1 → **hasta ~28× menos** (benchmarks de Microsoft reportan ~96 % de reducción del índice vectorial). Funciona especialmente bien con **dimensiones > 1024** y con modelos cuyos embeddings están centrados en cero (OpenAI, Cohere, Mistral lo están).
- **Truncamiento MRL (`truncationDimension`):** ortogonal a la cuantización — recorta dimensiones aprovechando Matryoshka. Recomendación de Azure: **≥ 1024 dimensiones** al combinarlo con BQ; por debajo de ~1000 la calidad se degrada.
- **Oversampling + rescoring:** la compresión pierde información, así que se recupera un `k` ampliado (`k × oversampling`, default `4` en Azure) sobre los vectores comprimidos y luego se **re-puntúan** esos candidatos con los vectores originales de precisión completa. Recuperas casi todo el recall a costa de un poco de latencia. *Solo funciona con HNSW*, no con kNN exhaustivo.

**Matemática de dimensionamiento (1 millón de chunks):**

| Configuración | Bytes por vector | RAM aprox. (solo vectores) |
|---|---|---|
| `text-embedding-3-large`, 3072 dims, float32 | 12 288 B | ~12.3 GB |
| Mismo, int8 (SQ) | 3 072 B | ~3.1 GB |
| Mismo, binario (BQ) | 384 B | ~0.4 GB |
| MRL a 1024 dims + BQ | **128 B** | **~0.13 GB (≈96× menos)** |

*(Suma aparte el overhead del grafo HNSW, aproximadamente `m × 2 × 4–8 bytes` por nodo, más el almacenamiento del texto y los metadatos.)*

#### 7. Búsqueda híbrida y re-ranking: por qué "solo vectores" no basta

Los vectores y BM25 (keyword) **fallan en direcciones opuestas**: los vectores no distinguen `ORDER-2847-XZ` de `ORDER-2847-XY`; BM25 no entiende que "olvidé mi contraseña" y "reset de credenciales" son lo mismo. La combinación gana casi siempre.

**RRF (Reciprocal Rank Fusion)** — cómo se fusionan dos rankings sin tener que normalizar puntuaciones incomparables:

```text
score(d) = Σ  1 / (k + rank_i(d))
          i∈listas
```

- Usa la **posición**, no la puntuación cruda → inmune a que BM25 dé 12.4 (sin límite superior) y el coseno 0.83 (rango 0.333–1.00 en Azure).
- `k` es una constante amortiguadora —Azure AI Search usa un valor pequeño, típicamente **60**— que evita que el primer resultado domine. **Cuidado:** este `k` **no** es el `k` de "número de vecinos más cercanos" de la consulta vectorial; son parámetros distintos con el mismo nombre.
- Un documento que aparece en **ambas** listas sube; uno que solo aparece en una, sube menos.
- Puedes **ponderar** cada consulta vectorial (`weight`, default 1.0) para que pese más o menos en la fusión, y activar `"debug": "all"` para ver las sub-puntuaciones y entender por qué salió cada resultado.

**Pipeline recomendado en Azure AI Search:**

```text
Consulta ─┬─> BM25 (campos de texto) ──┐
          └─> vectorial (HNSW)      ───┴─> RRF (top ~50)
                                          └─> semantic ranker (cross-encoder de Bing) ─> top 5–8
```

El **semantic ranker** es un re-ranker de segunda etapa (modelo de deep learning multilingüe) que reordena los candidatos ya fusionados. Según los benchmarks de Microsoft, *híbrido + semantic ranker* es la configuración que produce los mejores resultados de relevancia.

#### 8. Filtros: el detalle que rompe el recall silenciosamente

Filtrar por metadatos (departamento, fecha, permisos del usuario) interactúa mal con los índices ANN:

- **Post-filtering:** el índice devuelve top-k y luego filtras → puedes quedarte con **0 resultados** aunque existan documentos válidos.
- **Pre-filtering:** filtras primero y buscas solo en el subconjunto → correcto, pero puede degradar a búsqueda exhaustiva si el subconjunto es grande.
- Azure AI Search expone `vectorFilterMode` (`preFilter` / `postFilter`). **Prefiere `preFilter` cuando el filtro es selectivo** (p. ej. permisos por usuario) y valida siempre con consultas reales.
- Para seguridad (*trimming* por ACL), el filtro **debe** aplicarse en el motor, nunca en el código posterior.

#### 9. Panorama de modelos de embeddings (mediados de 2026)

El mercado se movió rápido: ya no es "OpenAI o nada".

| Modelo | Dims | Rasgo distintivo |
|---|---|---|
| `text-embedding-3-small` / `-large` | 1536 / 3072 (truncables por MRL) | Default en Azure OpenAI; excelente relación calidad/precio |
| Cohere `embed-v4` | Configurable | **Multimodal** (texto + imágenes + documentos intercalados); fuerte en RAG empresarial |
| Google `gemini-embedding-001` | 3072 | Lidera varias tablas MTEB en inglés; espacio compartido multimodal |
| `Qwen3-Embedding` (0.6B/4B/8B) | Variable | **Open source** líder en MTEB multilingüe; se puede autohospedar |
| `BGE-M3`, `E5`, `NV-Embed-v2` | Variable | Open source maduros; buenos para on-premise o datos sensibles |

**Cómo elegir sin caer en el ranking-chasing:** las tablas MTEB miden promedios sobre tareas genéricas. Lo que importa es tu corpus. Toma 50–100 preguntas reales con su documento correcto, mide **recall@5 y nDCG@10** con 2–3 modelos candidatos, y decide con esos números. Considera además: idioma, longitud máxima de entrada, latencia, costo por millón de tokens, si necesitas autohospedaje, y **el costo de re-indexar** si migras después.

#### 10. Opciones de base vectorial en el ecosistema Azure

| Opción | Motor | Cuándo usarla | Cuándo NO |
|---|---|---|---|
| **Azure AI Search** | HNSW + eKNN | Default empresarial: híbrido + semantic ranker + *integrated vectorization* + skillsets + seguridad por ACL | Si solo necesitas un `WHERE` con vectores en una app pequeña (sobrecosto) |
| **Cosmos DB (vector search)** | DiskANN | Ya usas Cosmos como BD operacional; vectores junto a los datos; escala masiva con costo bajo (latencia de un dígito–20 ms a ~10 M vectores por partición) | Si necesitas ranking híbrido sofisticado listo para usar |
| **PostgreSQL + `pgvector`** | HNSW / IVFFlat | Equipo SQL-céntrico, costos bajos, filtros relacionales ricos, *joins* con datos de negocio. Cómodo hasta ~1–5 M vectores | A decenas de millones con QPS alto sin `pgvectorscale` |
| **Redis (Azure Managed Redis)** | HNSW / FLAT | Latencia mínima, **semantic caching**, memoria de sesión de agentes | Corpus grandes y persistentes (todo vive en RAM) |
| **Qdrant / Milvus / Pinecone / Weaviate** | Varios | Multi-cloud, features específicas (multi-tenancy, cuantización avanzada, *sparse+dense* nativo) | Si añade un servicio más que operar sin necesidad real |
| **Foundry IQ / agentic retrieval** | Sobre AI Search | Capa de conocimiento gestionada para agentes, con permisos y múltiples bases | Cuando necesitas control fino del pipeline |

**Criterio de decisión resumido:** ¿ya tienes una BD donde viven los datos? Empieza ahí (Cosmos, PostgreSQL). ¿Necesitas relevancia de primer nivel, híbrido y seguridad documental? Azure AI Search. ¿Necesitas latencia sub-milisegundo para caché? Redis. ¿Necesitas portabilidad entre nubes? Especializada.

#### 11. Ejemplos en Python

**a) Similitud coseno desde cero + efecto de truncar dimensiones (MRL):**

```python
import numpy as np

def cos_sim(a, b):
    return np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b))

def embed(text, dims=None):
    kwargs = {"model": "text-embedding-3-large", "input": text}
    if dims:
        kwargs["dimensions"] = dims          # truncamiento Matryoshka
    return np.array(openai_client.embeddings.create(**kwargs).data[0].embedding)

q  = "¿Cómo reinicio mi contraseña?"
d1 = "Olvidé mi password, ¿qué hago?"        # mismo significado
d2 = "El pedido ORDER-2847-XZ va retrasado"  # sin relación

for dims in (3072, 1024, 256):
    a, b, c = embed(q, dims), embed(d1, dims), embed(d2, dims)
    print(f"{dims:>5} dims -> relevante: {cos_sim(a,b):.3f} | ruido: {cos_sim(a,c):.3f}")

# Observa que la SEPARACIÓN entre ambos se mantiene aun recortando a 256 dims:
# eso es exactamente lo que MRL te compra.
```

**b) Índice de Azure AI Search con HNSW + cuantización binaria + MRL:**

```json
{
  "name": "kb-index",
  "fields": [
    { "name": "id",      "type": "Edm.String", "key": true },
    { "name": "content", "type": "Edm.String", "searchable": true },
    { "name": "depto",   "type": "Edm.String", "filterable": true },
    { "name": "vector",  "type": "Collection(Edm.Single)",
      "searchable": true, "retrievable": false,
      "dimensions": 3072, "vectorSearchProfile": "perfil-bq" }
  ],
  "vectorSearch": {
    "algorithms": [{
      "name": "hnsw-cfg", "kind": "hnsw",
      "hnswParameters": { "m": 4, "efConstruction": 400, "efSearch": 500, "metric": "cosine" }
    }],
    "compressions": [{
      "name": "bq-cfg", "kind": "binaryQuantization",
      "truncationDimension": 1024,
      "rescoringOptions": {
        "enableRescoring": true,
        "defaultOversampling": 10,
        "rescoreStorageMethod": "discardOriginals"
      }
    }],
    "profiles": [{ "name": "perfil-bq", "algorithm": "hnsw-cfg", "compression": "bq-cfg" }]
  }
}
```

> `content` es `searchable` para que BM25 funcione en la misma consulta (híbrido). `vector` es `retrievable: false` porque devolver 3072 floats por documento infla la respuesta sin aportar nada.

#### 12. Cómo evaluar (sin esto, todo lo anterior es adivinar)

Construye un **conjunto dorado**: 50–200 preguntas reales, cada una con el/los chunk(s) que deberían recuperarse. Luego mide:

| Métrica | Qué te dice |
|---|---|
| **Recall@k** | ¿El documento correcto está entre los k recuperados? *La métrica que más importa en RAG* — si no está, el LLM no puede acertar |
| **MRR / nDCG@k** | ¿Está *arriba* en la lista? Penaliza tener lo correcto en la posición 20 |
| **Latencia p95** | Lo que siente el usuario, no el promedio |
| **Recall vs. kNN exhaustivo** | Cuánta calidad te está costando el índice ANN (mide con `exhaustiveKnn` como referencia) |

Cambia **una sola variable a la vez** (modelo → chunking → `efSearch` → compresión → híbrido → re-ranker) y registra el delta. Sin esto no sabrás nunca a qué atribuir una mejora o una regresión.

#### 13. Errores comunes

- Indexar documentos completos sin chunking → recall pésimo.
- No limpiar el texto: boilerplate HTML, menús y pies de página ensucian el vector.
- **Confiar solo en vectores** para términos exactos (SKUs, códigos, nombres) → usa **búsqueda híbrida**.
- No versionar el modelo de embeddings por índice → algún día alguien mezcla vectores incompatibles y nadie entiende por qué el recall se cae.
- Comparar puntuaciones de coseno entre modelos o fijar umbrales absolutos ("si < 0.8, descarta") sin calibrar.
- Aplicar filtros **después** de la búsqueda vectorial → resultados vacíos o fugas de permisos.
- Dimensionar la RAM sin contar el grafo HNSW ni el texto original.
- Usar el mismo modelo para query y documento cuando el modelo exige prefijos de instrucción distintos.
- Ajustar `efSearch` para maximizar recall en desarrollo y descubrir la latencia en producción.
- Olvidar la **estrategia de actualización**: ¿qué pasa cuando un documento cambia o se borra? (Los grafos HNSW toleran mal los borrados masivos; planifica reconstrucciones periódicas.)

---

### Cuándo y cómo usar este tema

#### Cuándo SÍ conviene usar embeddings + base vectorial

- **Búsqueda por significado sobre texto no estructurado:** bases de conocimiento, tickets, manuales, políticas, contratos, transcripciones.
- **RAG:** el caso canónico — recuperar contexto relevante para que el LLM responda con fundamento.
- **Preguntas formuladas en lenguaje natural**, con vocabulario distinto al de los documentos (el usuario dice "no puedo entrar", el manual dice "error de autenticación").
- **Corpus grande** (más de unos pocos miles de documentos) donde leer todo no cabe en el contexto ni en el presupuesto.
- **Deduplicación, agrupamiento y clasificación por similitud**, recomendaciones de contenido, detección de tickets duplicados.
- **Semantic caching:** si una pregunta nueva es semánticamente igual a una ya respondida, devuelves la respuesta cacheada y ahorras una llamada al LLM.
- **Memoria de agentes:** recuperar interacciones pasadas relevantes en conversaciones largas.
- **Contenido multimodal** (imágenes, diagramas, PDFs escaneados) con modelos como Cohere `embed-v4` o Gemini Embedding.

#### Cuándo NO (o cuándo no es suficiente)

- **El corpus es pequeño** (decenas de documentos, o cabe entero en la ventana de contexto): pásalo directo al modelo. Añadir una base vectorial es complejidad sin retorno.
- **Las consultas son identificadores exactos** (SKU, número de factura, código de error): BM25 o un simple `WHERE` gana en precisión, costo y explicabilidad.
- **La pregunta es agregativa o analítica** ("¿cuántas ventas hubo en Q2?", "¿cuál es el promedio?"): eso es SQL / *text-to-SQL*, no recuperación semántica. Los vectores no cuentan ni suman.
- **Necesitas explicabilidad legal o de cumplimiento:** "salió porque el coseno es 0.83" no es una justificación aceptable en muchos contextos regulados; BM25 sí es auditable término a término.
- **Los datos cambian por segundo:** re-embeber y re-indexar tiene un costo y una latencia que no siempre compensa.
- **Preguntas "globales" sobre todo el corpus** ("¿cuáles son los temas dominantes?"): el top-k semántico no puede responderlas → GraphRAG u otras técnicas (ver Tema Complementario 2).
- **No has medido nada todavía:** si BM25 puro resuelve el 90 % de tus consultas, empieza por ahí y añade vectores donde demuestres que falla.

#### Cómo aplicarlo: receta de implementación

1. **Define el conjunto dorado antes de escribir código.** 50 preguntas reales con su respuesta correcta. Sin esto no puedes decidir nada.
2. **Establece la línea base con BM25 puro.** Mide recall@5. Ese es el número a superar.
3. **Elige modelo de embeddings** por evaluación sobre TU corpus, no por el ranking MTEB. Considera idioma, costo, latencia y si necesitas autohospedaje.
4. **Diseña el chunking respetando la estructura** del documento (títulos, secciones, tablas). Empieza en ~512 tokens con 10–15 % de solape y ajusta midiendo.
5. **Enriquece los chunks:** título del documento, sección, fecha, departamento, permisos. Todo lo que puedas necesitar como filtro va como campo filtrable, no dentro del texto.
6. **Indexa con HNSW** y los defaults del motor. No optimices parámetros todavía.
7. **Activa búsqueda híbrida (BM25 + vectorial con RRF) desde el día uno.** Es la mejora de relevancia con mejor relación esfuerzo/beneficio.
8. **Añade re-ranking semántico** sobre el top-50. Segunda mejora más rentable.
9. **Ahora sí optimiza:** ajusta `efSearch` buscando el punto donde el recall se estanca; activa cuantización (SQ, o BQ si tus dims > 1024) con `oversampling` y rescoring; considera truncamiento MRL a ≥ 1024.
10. **Instrumenta en producción:** registra consulta, documentos recuperados, puntuaciones y si el usuario quedó satisfecho. Las consultas fallidas reales son el mejor conjunto de pruebas que tendrás.
11. **Documenta el contrato del índice:** modelo de embeddings + versión, dimensiones, métrica, estrategia de chunking, fecha de última reconstrucción. Pégalo en el repositorio.

#### Árbol de decisión rápido

```text
¿Cabe todo el corpus en el contexto del modelo?
├── Sí  ─> pásalo directo, sin base vectorial
└── No
    └── ¿Las consultas son identificadores/términos exactos?
        ├── Mayoritariamente sí ─> BM25 / SQL primero; vectores como complemento
        └── No (lenguaje natural)
            └── ¿Ya tienes una BD donde viven los datos?
                ├── Cosmos DB   ─> vector search con DiskANN ahí mismo
                ├── PostgreSQL  ─> pgvector (hasta ~1–5 M vectores)
                └── Ninguna / necesitas relevancia máxima y seguridad documental
                    └── Azure AI Search (híbrido + semantic ranker)
                        └── ¿Latencia sub-ms para respuestas repetidas? ─> + Redis como semantic cache
```

---

### Fuentes para profundizar

Todas de acceso público y gratuito:

1. **[Comprender los embeddings — Azure OpenAI (Microsoft Learn)](https://learn.microsoft.com/es-es/azure/ai-foundry/openai/concepts/understand-embeddings)** — Punto de partida oficial en español: qué son, modelos disponibles y cómo llamarlos.
2. **[Búsqueda vectorial en Azure AI Search — información general (Microsoft Learn)](https://learn.microsoft.com/es-es/azure/search/vector-search-overview)** — Conceptos, límites, tipos de campo y flujo completo de indexación y consulta.
3. **[Comprimir vectores mediante cuantización escalar o binaria (Microsoft Learn)](https://learn.microsoft.com/es-es/azure/search/vector-search-how-to-quantization)** — La referencia práctica de SQ, BQ, `oversampling` y `rescoringOptions`, con JSON listo para copiar.
4. **[Truncar dimensiones mediante compresión MRL (Microsoft Learn)](https://learn.microsoft.com/es-es/azure/search/vector-search-how-to-truncate-dimensions)** — Cómo y cuándo usar `truncationDimension`, y por qué no bajar de ~1024 con cuantización binaria.
5. **[Puntuación de la búsqueda híbrida — RRF (Microsoft Learn)](https://learn.microsoft.com/es-es/azure/search/hybrid-search-ranking)** — Explicación oficial de Reciprocal Rank Fusion y cómo se combina con el semantic ranker.
6. **[Malkov & Yashunin — "Efficient and robust approximate nearest neighbor search using HNSW graphs" (arXiv, 2016/2018)](https://arxiv.org/abs/1603.09320)** — El paper original de HNSW. PDF libre; lee al menos las secciones 3 y 4 para entender `m`, `efConstruction` y `efSearch`.
7. **[Kusupati et al. — "Matryoshka Representation Learning" (arXiv, 2022)](https://arxiv.org/abs/2205.13147)** — El paper detrás del parámetro `dimensions` de `text-embedding-3` y de la compresión MRL de Azure.
8. **[Pinecone Learn — Hierarchical Navigable Small Worlds (HNSW)](https://www.pinecone.io/learn/series/faiss/hnsw/)** — La mejor explicación visual y con código (FAISS) de HNSW, incluyendo gráficas del trade-off recall / latencia / memoria.
9. **[MTEB Leaderboard (Hugging Face)](https://huggingface.co/spaces/mteb/leaderboard)** — Tabla viva de modelos de embeddings, filtrable por idioma, tarea y dominio. Úsala como punto de partida, nunca como decisión final.
10. **[pgvector (GitHub)](https://github.com/pgvector/pgvector)** — README excelente y conciso: HNSW vs. IVFFlat, operadores de distancia, tuning y limitaciones. Lectura obligada si consideras PostgreSQL.
11. **[Cosmos DB + DiskANN — "Cost-Effective, Low Latency Vector Search with Azure Cosmos DB" (arXiv, 2025)](https://arxiv.org/abs/2505.05885)** — Cómo Microsoft integró DiskANN en una BD operacional; útil para entender el trade-off RAM vs. SSD a escala.
