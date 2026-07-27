# Content Understanding vs modelos LLM multimodales vs Document Intelligence

### Descripción
Para "sacar información de documentos/imágenes/audio/video" Azure ofrece TRES caminos que se traslapan. Elegir mal cuesta dinero o precisión. Esta es la comparación que el examen (y la vida real) te va a pedir — con foco en las **diferencias entre Content Understanding y Document Intelligence** y los **ámbitos donde se implementa cada uno**.

> [!NOTE]
> Referencias: [Analyze content with Content Understanding](https://learn.microsoft.com/es-es/training/modules/analyze-content-ai/), [Extract data with Document Intelligence](https://learn.microsoft.com/es-es/training/modules/extract-data-with-document-intelligence/) y la guía oficial de decisión [Choose the right Foundry Tool for document processing](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/choosing-right-ai-tool)

> [!IMPORTANT]
> **Cambio clave 2026:** Content Understanding es ahora el servicio "paraguas" de contenido en Foundry Tools que **incorpora** las capacidades de Document Intelligence. DI no desaparece: si ya lo corres en producción, APIs, endpoints, SDKs y facturación siguen igual, sin migración. La decisión aplica a cargas NUEVAS: ¿modelos especializados de DI o analyzers generativos de CU?

### Los tres contendientes

1. **Azure AI Document Intelligence (DI):**
   - Modelos de IA **especializados, entrenados a propósito** para parsing de documentos: OCR de altísima precisión + modelos preconstruidos (facturas, recibos, IDs, W-2, hipotecas) + modelos custom entrenables con TUS formularios (desde 5 muestras etiquetadas).
   - Salida: JSON estructurado con campos, tablas, pares clave-valor, **bounding boxes** y confidence scores. Comportamiento **determinista**.
   - Fortalezas: precisión probada en documentos estructurados, **baja latencia**, costos predecibles por página, y es la **única opción on-premises/air-gapped** (containers).

2. **Azure AI Content Understanding (CU):**
   - Analyzers **potenciados por LLMs**: defines un esquema de campos (field schema) en lenguaje natural y lo aplicas a **documentos, imágenes, audio Y video** — **zero-shot, sin etiquetar ni entrenar nada**.
   - Tres modos de campo: **Extract** (valores literales del documento), **Classify** (categorías predefinidas: sentimiento de llamada, tipo de gráfico) y **Generate** (valores inferidos o generados: resumen, fecha de fin derivada de inicio + duración).
   - También da **confidence scores y grounding** (dónde salió cada valor) — ya no es exclusivo de DI.
   - Fortalezas: contenido no estructurado y de alta variación, campos **inferidos** con razonamiento, multimodalidad, clasificación + ruteo de documentos, salida en Markdown lista para RAG/agentes.

3. **LLM multimodal directo ("build your own" con Foundry models):**
   - Le mandas la imagen/documento en el prompt y pides lo que sea (structured outputs).
   - Fortalezas: control total de modelo, prompts e infraestructura; máxima flexibilidad de razonamiento.
   - Debilidades (tabla oficial): sin confidence scores ni grounding (o los construyes tú), OCR requiere preprocesamiento, chunking manual para archivos grandes, escalamiento y mantenimiento por tu cuenta.

---

## 1. Diferencias CU vs DI, dimensión por dimensión

| Dimensión | Document Intelligence | Content Understanding |
|---|---|---|
| **Tecnología** | Modelos especializados entrenados para documentos | IA generativa (LLMs de Foundry) con capa de contextualización |
| **Comportamiento** | Determinista, consistente | Generativo (más flexible, menos determinista) |
| **Datos de entrenamiento** | Custom requiere **muestras etiquetadas** (≥5) | **Zero-shot**: describes los campos en lenguaje natural |
| **Modalidades** | Solo documentos/imágenes de documentos | Documentos, imágenes, **audio y video** |
| **Tipo de documento ideal** | Estructurado/plantilla fija (formularios, IDs, facturas estándar) | No estructurado o de alta variación (contratos, notas médicas, políticas) |
| **Campos inferidos** | ❌ Solo lo que está en el documento | ✅ Infiere y genera (fin de contrato desde inicio+duración, jurisdicción desde direcciones) |
| **Confianza y grounding** | ✅ | ✅ (con `estimateFieldSourceAndConfidence`) |
| **Latencia** | Baja, estable | Baja-media |
| **On-premises / air-gapped** | ✅ **Containers (única opción hoy)** | ❌ |
| **Símbolos matemáticos / glifos especiales** | ✅ Mejor OCR fino | Menor precisión (recomendación oficial: quédate en DI si es crítico) |
| **Clasificar y rutear documentos mixtos** | Limitado | ✅ Segmentación + clasificación + ruteo a analyzers |
| **Salida para RAG/agentes** | JSON | JSON **y Markdown** con descripciones de figuras |
| **Mejora continua** | Reentrenar con más etiquetas | Refinar esquema + knowledge source con ejemplos |

**La distinción de fondo:** DI es un *especialista entrenado* (predecible, preciso, rígido); CU es un *analista generativo con proceso* (flexible, razona, multimodal). Ambos son servicios administrados con confianza y grounding — lo que el LLM directo no te da.

## 2. Ámbitos de implementación de Document Intelligence

Los dominios donde DI es la elección natural — documentos **estructurados con plantillas conocidas**, a escala:

- **Finanzas y contabilidad:** facturas y recibos estándar, órdenes de compra con formatos fijos — modelos prebuilt de alta precisión.
- **Identidad y KYC:** pasaportes, licencias, IDs (prebuilt-idDocument).
- **Impuestos y nómina:** W-2, 1040, formularios fiscales de plantilla anual.
- **Seguros y banca (formularios propios):** claims y solicitudes con layout fijo → **custom model** con ≥5 muestras etiquetadas por variante.
- **Onboarding corporativo/salud:** formularios de ingreso idénticos para todos (empleados, pacientes).
- **Sectores regulados con aislamiento:** gobierno, defensa, banca con requisitos **on-premises/air-gapped** → containers de DI (única opción).
- **Documentos científicos/técnicos** con fórmulas y símbolos donde un error de glifo es inaceptable.

## 3. Ámbitos de implementación de Content Understanding

Los dominios donde CU brilla — contenido **no estructurado, variable o multimodal**, con razonamiento:

- **Legal:** contratos y acuerdos de servicio (`prebuilt-contract`): partes, obligaciones, riesgos, campos inferidos.
- **Call centers (post-call analytics):** transcribir + clasificar sentimiento + resumir + KPIs desde grabaciones de audio.
- **Media y entretenimiento:** gestión de activos de video — escenas, caras, descripciones para catálogos.
- **Hipotecas y crédito:** paquetes de solicitud con documentos heterogéneos — ¿el solicitante entregó todo? ¿los datos son consistentes entre documentos?
- **Preparación fiscal compleja:** vista unificada desde múltiples documentos de fuentes distintas.
- **Salud:** cartas de referencia, notas de doctor, claims mixtos (notas + laboratorio + consultas telefónicas).
- **Verificación factura-contrato:** razonamiento multi-paso para validar consistencia entre documentos.
- **Ingesta para RAG/agentes:** Markdown con estructura preservada, figuras descritas, anotaciones manuscritas — integra con Agent Framework y LangChain.
- **RPA y clasificación:** clasificar el tipo de documento primero y rutearlo al analyzer correcto.
- **Onboarding multimedia:** PDF + imágenes de ID + video de entrevista en un solo flujo.

## 4. Los 5 escenarios oficiales (guía de decisión)

| # | Escenario | Ejemplos | Recomendación oficial |
|---|---|---|---|
| 1 | Formulario único estandarizado | Alta de empleados, intake de pacientes | Prebuilt (DI si estructurado; CU custom si necesitas campos propios sin etiquetar) |
| 2 | Pocas variantes conocidas | Claims por región, formato fiscal anual | CU prebuilt (generaliza sin etiquetas) o DI custom (≥5 muestras por variante) |
| 3 | Semi-estructurado de alta variación | Facturas de mil proveedores, recibos internacionales | **CU custom analyzer** (zero-shot; agrega ejemplos para mejorar) |
| 4 | No estructurado narrativo | Contratos, papers, cartas de referencia | **CU** (prebuilt-contract o custom) — infiere campos no explícitos |
| 5 | Multi-documento y mixed-media | Onboarding (PDF+ID+video), compliance (email+contrato+llamada) | **CU** multimodal (cross-referencia y valida consistencia) |

Referencia rápida adicional: ¿solo OCR/layout? → **CU prebuilt-read/layout** (más barato y rico). ¿Prebuilt estructurado (factura, ID, tax)? → **DI prebuilt**. ¿On-prem? → **DI containers**.

## 5. Tabla de decisión (consolidada)

| Escenario | Elige |
|---|---|
| Facturas/recibos/IDs estándar a escala | **Document Intelligence** (prebuilt) |
| Formularios propios con layout fijo, máxima precisión y auditoría | **Document Intelligence** (custom, etiquetado) |
| On-premises / air-gapped | **Document Intelligence** (containers) |
| Símbolos matemáticos/glifos críticos | **Document Intelligence** |
| Extraer el mismo esquema de PDFs + audios + videos | **Content Understanding** |
| Contratos y documentos narrativos con campos inferidos | **Content Understanding** |
| Alta variación de plantillas sin datos etiquetados | **Content Understanding** (zero-shot) |
| Clasificar y rutear documentos mixtos | **Content Understanding** |
| Analizar llamadas o videos (transcribir + clasificar + resumir) | **Content Understanding** |
| Preguntas abiertas sobre una imagen/documento ("¿qué riesgos ves?") | **LLM multimodal** |
| Control total de modelo/prompts/infraestructura propia | **LLM multimodal** (build your own) |
| Chat sobre documentos (RAG) | LLM + AI Search (y CU/DI para indexar) |

### Regla mental
- **Plantilla conocida + volumen + precisión determinista y auditable** → Document Intelligence.
- **No estructurado, variable, multimodal, campos inferidos, sin etiquetas** → Content Understanding.
- **Razonamiento abierto o control total del stack** → LLM multimodal directo.
- **¿On-prem?** → solo DI. **¿Audio/video?** → solo CU.

### El patrón combinado (arquitectura típica)
```text
Documentos/llamadas/videos
   └─> Content Understanding / Document Intelligence  (extracción estructurada confiable)
         └─> JSON a base de datos / índice de AI Search (CU también emite Markdown para RAG)
               └─> LLM/agente razona SOBRE los datos extraídos (chat, decisiones, resúmenes)
```
Extraes con el servicio especializado y razonas con el LLM: cada pieza en lo que hace mejor. Y dentro de la extracción, puedes mezclar: DI para los formularios de plantilla y CU para el resto del paquete.

### Beneficios
Esta separación de responsabilidades da precisión de servicio especializado con inteligencia de LLM, a costo controlado — y es la respuesta "correcta" en la mayoría de escenarios de examen que mezclan documentos e IA generativa.
