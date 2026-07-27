# Explicación técnica de Azure AI Search

### Descripción
**Azure AI Search** es el motor de búsqueda administrado de Azure y la columna vertebral de casi todo RAG serio (**Foundry IQ corre sobre él**). Técnicamente combina un índice invertido (keyword), búsqueda vectorial (embeddings) y re-ranking semántico, más un pipeline de ingesta con enriquecimiento por IA y, en su capa más nueva, **agentic retrieval** con knowledge bases.

> [!NOTE]
> Referencias: [AI knowledge mining con Azure AI Search](https://learn.microsoft.com/es-es/training/modules/ai-knowledge-mining/) y [Agentic retrieval overview](https://learn.microsoft.com/en-us/azure/search/agentic-retrieval-overview)

---

## 1. Arquitectura de ingesta (cómo entran los datos)

```text
Data source (Blob, SQL, Cosmos...) 
   └─> Indexer (extrae y programa actualizaciones)
         └─> Skillset (enriquecimiento IA: OCR, entidades, embeddings, chunking)
               └─> Index (documentos buscables con campos tipados)
                     └─> Knowledge store (opcional: proyecciones para analytics)
```

1. **Data source:** conexión a datos (Blob Storage, SQL, Cosmos DB, ADLS…).
2. **Indexer:** el "crawler" que extrae contenido y refresca el índice según programación (con detección de cambios incremental cuando la fuente lo soporta).
3. **Skillset:** cadena de **skills cognitivas** aplicadas a cada documento: OCR, detección de idioma, NER, key phrases, y las dos skills críticas para RAG: **Text Split (chunking)** y **embedding** (vectorización con Azure OpenAI). Esta pareja dentro del indexer es la **vectorización integrada**: chunking + embeddings automáticos en la ingesta, sin pipeline externo. Se pueden crear **custom skills** (Azure Functions) para lógica propia.
4. **Index:** colección de documentos JSON con campos tipados.
5. **Knowledge store (opcional):** proyecciones de los datos enriquecidos hacia Blob/tablas para analytics fuera de la búsqueda (knowledge mining clásico).

### Anatomía del índice

| Atributo de campo | Qué habilita | Costo |
|---|---|---|
| `searchable` | Búsqueda full-text sobre el campo | Índice invertido (espacio) |
| `filterable` | `$filter` exacto | Estructura adicional |
| `sortable` / `facetable` | Orden / agregaciones de navegación | Memoria |
| `retrievable` | Que el campo regrese en resultados | — |
| Campo vectorial | `Collection(Edm.Single)` + dimensiones + **vector profile** | RAM (el índice vectorial vive en memoria) |

El **vector profile** define: el algoritmo (**HNSW** con parámetros `m`, `efConstruction`, `efSearch`, o KNN exhaustivo para recall exacto en índices chicos), el **vectorizer** (para vectorizar la *query* en tiempo de consulta con el mismo modelo de embeddings) y opcionalmente **compresión**: cuantización escalar o binaria reduce drásticamente la RAM, con *oversampling* + re-scoring con vectores completos para recuperar precisión.

---

## 2. Los modos de búsqueda (el corazón técnico)

| Modo | Cómo funciona | Fortaleza |
|---|---|---|
| **Full-text (BM25)** | Índice invertido + scoring por frecuencia de términos y rareza (TF-IDF evolucionado) | Exactitud léxica (códigos, nombres, SKUs) |
| **Vector (HNSW)** | Embeddings + vecinos más cercanos por similitud (coseno) en un grafo navegable | Significado semántico, sinónimos, multilingüe |
| **Híbrida** | BM25 + vectorial en paralelo, fusión con **RRF** | Lo mejor de ambos: default recomendado para RAG |
| **Semantic ranker** | Re-ranking con modelos de lenguaje sobre el top-50 + *captions/answers* extractivos | Mejora precisión del top final |
| **Agentic retrieval** | Descompone la conversación en subconsultas paralelas y fusiona resultados | Preguntas complejas de agentes (ver sección 3) |

Detalles que caen en examen:
- **RRF (Reciprocal Rank Fusion):** cada documento suma `1/(k + posición)` en cada lista de resultados (keyword y vector); no compara scores incompatibles, compara *posiciones*. Por eso la híbrida es robusta.
- **Semantic ranker = L2:** la búsqueda (BM25/vector/híbrida) es el ranking L1 que produce candidatos; el ranker semántico re-ordena solo el **top 50** con un modelo de lenguaje y puede devolver `captions` (extractos resaltados) y `answers` (respuesta extractiva directa). Requiere una **semantic configuration** en el índice y se factura aparte.
- **HNSW es aproximado (ANN):** cambia recall por velocidad; `efSearch` alto = más precisión y más latencia.

---

## 3. Agentic retrieval y Foundry IQ (la capa 2025-2026)

El pipeline multi-consulta para preguntas complejas de chat/agentes. Es el motor de **Foundry IQ** (la capa de conocimiento administrada y permission-aware de Foundry) y también se usa directo por API.

### Componentes

| Componente | Rol |
|---|---|
| **Knowledge base** | Orquesta el pipeline: fuentes, parámetros de consulta, modelo |
| **Knowledge source** | El contenido: **indexed** (un índice de tu servicio) o **remote** (consultado en tiempo real: web, SharePoint…) |
| **Semantic ranker** | Re-ranking L2 interno de cada subconsulta |
| **LLM (Azure OpenAI)** | Planea las subconsultas (query planning) |

### Flujo (4 pasos)

1. **Retrieve:** tu app llama a la knowledge base con la pregunta + historial de conversación.
2. **Query planning:** el LLM descompone la conversación en subconsultas enfocadas (corrige typos, expande sinónimos, resuelve referencias al contexto). El **reasoning effort** lo controla: `minimal` (sin LLM, consulta directa — barato), `low` (default), `medium` (más expansión).
3. **Query execution:** las subconsultas corren **en paralelo** (keyword/vector/híbrida) contra las knowledge sources; cada una pasa por re-ranking semántico.
4. **Synthesis:** resultados fusionados en una respuesta unificada + referencias para citación + activity log.

### Cuándo usarlo y qué cuesta
- Úsalo para preguntas con **múltiples partes** ("hotel cerca de la playa, con transporte al aeropuerto y restaurantes vegetarianos cerca"), dependientes del historial, o mal escritas. Agrega latencia vs una consulta simple — es el precio de la cobertura.
- **Facturación por tokens** (no por consulta como el pipeline clásico): AI Search cobra tokens de retrieval (re-ranking de subconsultas) y Azure OpenAI cobra los tokens del query planning. Para controlar costo: menos knowledge sources, reasoning effort más bajo, contenido bien organizado.

---

## 4. Query features que debes conocer

- **Filtros OData:** `$filter=categoria eq 'legal' and año gt 2023` (pre-filtra antes de rankear).
- **Security trimming:** el mismo mecanismo de filtros implementa permisos: un campo `group_ids` filterable + `$filter=group_ids/any(g: search.in(g, 'g1,g2'))` con los grupos del usuario — el patrón estándar de RAG seguro.
- **Facetas:** agregaciones para navegación (contar por categoría).
- **Scoring profiles:** boosting por campo (título > cuerpo), por frescura o por magnitud (popularidad).
- **Analyzers:** tokenización por idioma (`es.microsoft`) que afecta cómo se indexa Y cómo se busca; también hay analyzers custom.
- **Sintaxis:** `simple` (default) vs `full` Lucene (wildcards, regex, fuzzy `~`, proximidad).

### Ejemplo: búsqueda híbrida en Python

```python
from azure.search.documents import SearchClient
from azure.search.documents.models import VectorizedQuery

results = search_client.search(
    search_text="política de vacaciones",              # keyword (BM25)
    vector_queries=[VectorizedQuery(
        vector=embedding_de_la_pregunta,               # vector (semántico)
        k_nearest_neighbors=50,
        fields="content_vector")],
    query_type="semantic",                             # re-ranking semántico (L2)
    semantic_configuration_name="default",
    select="title,chunk,url",
    top=5
)
for r in results:
    print(r["title"], r["@search.reranker_score"])
```

> [!TIP]
> Con un **vectorizer** configurado en el índice puedes usar `VectorizableTextQuery(text="política de vacaciones", ...)` y el servicio genera el embedding de la consulta por ti — sin llamar a OpenAI desde tu código.

---

## 5. Capacidad y escalamiento (lo operativo)

- **Réplicas** escalan consultas (QPS) y dan alta disponibilidad (≥2 lectura, ≥3 escritura).
- **Particiones** escalan almacenamiento e indexación.
- **Search Units = réplicas × particiones** — es lo que pagas.
- **Tiers:** Free (probar) → Basic → Standard S1-S3 (producción) → Storage Optimized L1/L2 (mucho volumen, más latencia). El tier fija límites de índices, storage por partición y disponibilidad de features (semantic ranker y agentic retrieval requieren Basic+ y región soportada).

---

## 6. Decisiones de diseño que importan en RAG

1. **Chunking:** tamaño ~500-1000 tokens con solapamiento 10-20%; chunks demasiado grandes diluyen la relevancia, demasiado pequeños pierden contexto.
2. **Híbrido + semantic ranker** como default: keyword atrapa términos exactos, vector atrapa significado, el ranker pule el top.
3. **Metadatos filtrables** (fecha, departamento, permisos) para seguridad y precisión — security trimming desde el diseño del índice.
4. **Vectorización integrada** en el indexer: mismo modelo de embeddings para ingesta y consulta (si difieren, el espacio vectorial no coincide y el recall se derrumba).
5. **Compresión vectorial** (cuantización escalar/binaria) cuando la RAM manda: millones de vectores caben en tiers menores con pérdida mínima usando re-scoring.
6. **Relevancia = 80% del éxito del RAG:** si el retrieval falla, ningún prompt lo arregla.
7. **Escalera de complejidad:** consulta híbrida simple → + semantic ranker → agentic retrieval. Sube un escalón solo cuando las preguntas lo exijan: cada nivel agrega calidad, latencia y costo.

## Regla mental para el examen
- "¿Códigos/SKUs exactos?" → **keyword (BM25)**. "¿Sinónimos/significado?" → **vector**. "¿RAG en general?" → **híbrida + semantic ranker**.
- "¿Cómo se fusiona la híbrida?" → **RRF**. "¿Qué re-ordena el semantic ranker?" → el **top 50** (L2).
- "¿Chunking + embeddings automáticos en la ingesta?" → **integrated vectorization** (Text Split + embedding skill).
- "¿Preguntas multi-parte de un agente con historial?" → **agentic retrieval** (knowledge base + sources, cobrado por tokens).
- "¿Capa de conocimiento administrada de Foundry?" → **Foundry IQ** (agentic retrieval por debajo).
- "¿Más QPS?" → réplicas. "¿Más datos?" → particiones.

### Beneficios
Entender AI Search "por dentro" (ingesta→skills→índice; BM25 vs vector vs híbrido vs agentic) te permite diagnosticar el 90% de los problemas de RAG y responder las preguntas técnicas de arquitectura del examen.
