# Diferencia entre Work IQ y Foundry IQ

### Descripción
Microsoft agrupa bajo el nombre "IQ" varias capas de contexto para agentes: **Work IQ**, **Foundry IQ**, **Fabric IQ** (y Web IQ). No compiten entre sí: cada una aporta un tipo de contexto distinto, y Foundry IQ actúa como el punto de integración desde el que un agente puede consumirlas.

> [!NOTE]
> Referencia: [What is Foundry IQ?](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/what-is-foundry-iq) y [Foundry IQ FAQ](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/foundry-iq-faq)

### Aspectos Clave

1. **Work IQ — contexto de CÓMO trabaja tu organización (Microsoft 365):**
   - Capa de inteligencia sobre los datos de trabajo de Microsoft 365: correos, calendario, mensajes de Teams, archivos, reuniones y patrones de colaboración.
   - Vive dentro del **límite de confianza de Microsoft 365** y mantiene un modelo semántico continuo de la organización: quién trabaja con quién, en qué proyectos, con qué documentos.
   - Es lo que alimenta a Microsoft 365 Copilot y a los agentes que necesitan contexto organizacional ("prepara el resumen para MI reunión de mañana con el equipo X").
   - **Cómo lo consume un agente de Foundry:** no como índice, sino como **agente par vía protocolo Agent-to-Agent (A2A)**. Tu agente emite un tool call (`work_iq_preview`), Foundry enruta la petición en lenguaje natural a Work IQ, y este hace retrieval, razonamiento y síntesis contra los datos M365 del usuario.
   - **Identidad siempre delegada (On-Behalf-Of):** toda petición corre en el contexto del usuario firmado; no existe modo app-only. El agente jamás ve datos que el usuario no podría ver — respeta permisos, sensitivity labels e information barriers de M365 automáticamente.
   - **Nada que indexar ni mantener:** Microsoft mantiene el índice; Work IQ no almacena tus datos, los recupera bajo demanda dentro del trust boundary de M365.
   - **Requisito duro:** cada usuario que invoque Work IQ necesita **licencia de Microsoft 365 Copilot**.

2. **Foundry IQ — capa de CONOCIMIENTO empresarial para agentes:**
   - Plataforma administrada de knowledge bases (sobre Azure AI Search) que conecta contenido: documentos, políticas, manuales, FAQs, contratos, wikis en Blob, SharePoint, OneLake, Web e índices.
   - Su motor de **retrieval agéntico** planifica queries, selecciona fuentes, busca en paralelo, aplica permisos y devuelve respuestas fundamentadas con citas.
   - Es la pieza que usas al construir TUS agentes en Microsoft Foundry (vía MCP).
   - **Sus tres componentes:** la **knowledge base** (orquesta el retrieval y define parámetros como el *retrieval reasoning effort*: minimal/low/medium), los **knowledge sources** (conexiones a contenido indexado o remoto) y el **agentic retrieval** (un LLM descompone la pregunta en subqueries paralelas, hace reranking semántico y unifica la respuesta con citas).
   - **Pipeline automatizado y reutilizable:** chunking, embeddings y metadatos se generan solos; los indexers se programan para refresco incremental; y una misma KB puede servir a **múltiples agentes** (Foundry Agent Service, Agent Framework o cualquier app vía API).
   - **Permission-aware:** sincroniza ACLs de las fuentes soportadas, respeta sensitivity labels de Microsoft Purview y puede ejecutar queries bajo la identidad Entra del llamador.

3. **La familia completa (para no confundirse en el examen):**

| Capa | Tipo de contexto | Fuente | Pregunta que responde |
|---|---|---|---|
| **Work IQ** | Organizacional / colaboración | Microsoft 365 (correo, Teams, reuniones, archivos) | "¿Cómo trabaja esta gente y en qué andan?" |
| **Foundry IQ** | Conocimiento / contenido | Blob, SharePoint, OneLake, Web, AI Search | "¿Qué dicen nuestros documentos y políticas?" |
| **Fabric IQ** | Datos de negocio (semántica analítica) | Microsoft Fabric / OneLake | "¿Qué dicen nuestras métricas y tablas?" |
| Web IQ | Señales externas en vivo | Web/Bing | "¿Qué está pasando afuera ahora?" |

4. **Cómo se relacionan:** al configurar un agente en Foundry, Foundry IQ es el punto de integración: puedes registrar como fuentes de conocimiento a Work IQ (contexto organizacional), Fabric IQ (datos de negocio) y la Web, y su motor de retrieval se encarga de consultar lo necesario con permisos y citas.

---

## Cuándo usar Work IQ y cuándo Foundry IQ

La pregunta que decide casi todos los casos: **¿el conocimiento es "lo que está pasando en el trabajo del usuario" o "lo que la organización tiene documentado"?**

| Criterio | Work IQ | Foundry IQ |
|---|---|---|
| Naturaleza del dato | Dinámico, personal, colaborativo (correo, reuniones, chats) | Curado, documental, corporativo (manuales, políticas, specs) |
| ¿Quién construye el índice? | Nadie: Microsoft ya lo mantiene | Tú: creas knowledge sources y knowledge base |
| Alcance de la respuesta | Depende del usuario firmado (sus permisos, su bandeja) | Igual para todos los usuarios autorizados |
| Fuentes | Solo Microsoft 365 | Azure Blob, SharePoint, OneLake, web, índices propios |
| Identidad | Siempre delegada (OBO), nunca app-only | Managed identity o identidad del llamador |
| Licenciamiento | Licencia M365 Copilot por usuario | Consumo Azure (AI Search + tokens Azure OpenAI) |
| Control del retrieval | Caja negra (Work IQ decide cómo buscar) | Configurable (reasoning effort, output mode, fuentes) |
| Estado | Preview (tool en Foundry) | GA parcial (portal en preview) |

**Reglas rápidas de decisión:**

- La respuesta cambia según **quién** pregunta → **Work IQ** ("¿qué me pidió mi manager?", "¿qué reuniones tengo mañana?").
- La respuesta debe ser **idéntica y auditable** para todos → **Foundry IQ** ("¿cuál es la política de vacaciones?", "¿qué dice el manual técnico?").
- El contenido está **fuera de M365** (blobs, web, sistemas propios) → **Foundry IQ** (Work IQ no puede verlo).
- Necesitas **controlar y monitorear el retrieval** (formato de citas, activity log, tuning) → **Foundry IQ**.
- No todos los usuarios tienen licencia Copilot → **Foundry IQ**.
- El agente necesita ambas cosas (contexto personal + documentación corporativa) → **combínalos**: son tools independientes en el mismo agente.

### Casos de uso Work IQ

1. **Asistente ejecutivo personal:** "Resume mis correos sobre el Proyecto Contoso y dime qué quedó pendiente de la reunión del martes." Imposible con un índice estático: el dato es de hoy y es del usuario.
2. **Contexto de proyecto mientras programas:** vía el [Work IQ CLI/MCP](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/work-iq/cli), tu asistente de código consulta specs en SharePoint, requisitos discutidos por correo y feedback de reuniones con clientes para alinear la implementación con lo acordado.
3. **Onboarding contextual:** "¿Quién trabaja en Project Alpha y qué documentos debería leer primero?" — Work IQ razona sobre personas, archivos compartidos y actividad reciente.
4. **Preparación de reuniones:** "¿Qué issues levantó Alex en la reunión de ayer con Contoso y cuáles bloquean el rollout?"

### Casos de uso Foundry IQ

1. **Asistente de RRHH / políticas internas:** knowledge base sobre el manual del empleado en Blob/SharePoint; todos reciben la misma respuesta citada.
2. **Soporte técnico sobre documentación de producto:** manuales, KBs y release notes indexados; el retrieval agéntico descompone preguntas complejas ("¿diferencias de configuración entre la v2 y la v3?") en subqueries paralelas.
3. **Agente de compliance:** documentos regulatorios con citas a documento y sección, ACLs sincronizadas y sensitivity labels de Purview respetadas al momento del query.
4. **Knowledge base compartida multi-agente:** una sola KB (p. ej. toda la documentación corporativa) alimenta al agente de soporte, al de ventas y al interno de investigación — cada uno con sus propias instrucciones de retrieval.

### Caso combinado

Un "asistente del empleado" completo usa ambos: *"¿Cuántos días de vacaciones me quedan y qué dijo mi manager sobre tomarlas en diciembre?"* → Foundry IQ responde la política oficial (con cita al manual) y Work IQ recupera el hilo de correo con el manager. En las instrucciones del agente debes indicar además **qué tool usar para qué tipo de pregunta**.

---

## Tutorial 1: Implementar Foundry IQ (portal, sin código)

Objetivo: knowledge base funcional consultable desde un agente. Requisitos: suscripción Azure, servicio **Azure AI Search** (tier Basic+, en una [región con agentic retrieval](https://learn.microsoft.com/en-us/azure/search/search-region-support)), cuenta de **Blob Storage**, proyecto de **Microsoft Foundry** con un modelo de embeddings (`text-embedding-3-large`) y un LLM (`gpt-4o-mini`, `gpt-5-mini`, etc.) desplegados.

**Paso 1 — Configura accesos (una vez).** En el portal de Azure: habilita RBAC en tu servicio de Search, créale una managed identity del sistema y asígnate **Search Service Contributor**, **Search Index Data Contributor** y **Search Index Data Reader**. A la managed identity del servicio de Search asígnale **Storage Blob Data Contributor** (en la cuenta de Storage) y **Cognitive Services User** (en el recurso de Foundry).

**Paso 2 — Sube tus documentos.** En tu Storage account → **Data storage** → **Containers**, crea un contenedor y sube los documentos (puedes probar con los [JSON de ejemplo de NASA](https://github.com/Azure-Samples/azure-search-sample-data/tree/main/nasa-e-book/earth-at-night-json)).

**Paso 3 — Crea el knowledge source.** En tu servicio de Search → **Agentic retrieval** → **Knowledge sources** → **Add knowledge source** → **Azure blob (Indexed)**. Nómbralo, selecciona el contenedor, marca **Authenticate using managed identity** y en **Enable text vectorization** añade un vectorizer apuntando a tu deployment de embeddings en Foundry. Al crearlo, Azure AI Search genera automáticamente el data source, skillset, index e indexer (chunking + embeddings incluidos).

![Configuración del knowledge source](https://learn.microsoft.com/en-us/azure/search/media/get-started-portal-agentic-retrieval/create-knowledge-source.png)

**Paso 4 — Crea la knowledge base.** En **Agentic retrieval** → **Knowledge bases** → **Add knowledge base**. Nómbrala, en **Chat completion model** añade tu deployment de LLM (autenticación *System assigned identity*) y selecciona el knowledge source del paso 3. Por defecto el portal usa *answer synthesis* (respuesta en lenguaje natural con citas); el modo *extractive data* devuelve el contenido crudo.

![Configuración de la knowledge base](https://learn.microsoft.com/en-us/azure/search/media/get-started-portal-agentic-retrieval/create-knowledge-base.png)

**Paso 5 — Prueba en el playground.** Envía una pregunta compleja que requiera varios documentos y revisa: (a) la respuesta sintetizada **con citas**, y (b) el **activity log** (icono de debug), que muestra el query planning, las subqueries paralelas ejecutadas y los tokens consumidos — tu primera herramienta de monitoreo de retrieval.

**Paso 6 — Conecta la KB a un agente.** En [Microsoft Foundry](https://ai.azure.com) (con el toggle **New Foundry** activado) → tu proyecto → **Build** → pestaña **Agents**: crea o selecciona un agente, conéctale la knowledge base y añade tus instrucciones de retrieval (ver tema 8). Guía detallada: [Connect a knowledge base to Foundry Agent Service](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/foundry-iq-connect).

![Toggle de New Foundry](https://learn.microsoft.com/en-us/azure/foundry/media/version-banner/new-foundry.png)

---

## Tutorial 2: Implementar Work IQ en un agente de Foundry

Objetivo: agente de Foundry que responde "resume mis correos sobre X" delegando en Work IQ. Requisitos: licencia **Microsoft 365 Copilot** (tuya y de cada usuario final), proyecto de Foundry con modelo desplegado, roles **Foundry User** y **Foundry Project Manager**, y un **Global Administrator** de Entra para el consentimiento.

**Paso 1 — Provisiona el service principal de Work IQ (una vez por tenant).** Un Global Admin sigue el [paso 1 del quickstart de la Work IQ API](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/work-iq-api-quickstart?tabs=entra-admin#step-1-create-the-work-iq-service-principal-graph-explorer) en Graph Explorer. Sin esto, "Work IQ" no aparecerá al buscar permisos de API. (Un error de conflicto significa que ya existe: continúa.)

**Paso 2 — Registra una app en Entra.** En [entra.microsoft.com](https://entra.microsoft.com) → **Entra ID** → **App registrations** → **New registration** (cuentas solo de tu directorio). Copia el **Application (client) ID**. Luego, en **API permissions** → **Add a permission** → **APIs my organization uses**, busca **Work IQ**:

![Búsqueda de Work IQ en permisos de API de Entra](https://learn.microsoft.com/en-us/azure/foundry/agents/media/tools/work-iq/entra-api-permissions-search.png)

Selecciona **Delegated permissions** → **WorkIQAgent.Ask** → **Add permissions**, y después **Grant admin consent** (requiere Global Admin):

![Permiso delegado WorkIQAgent.Ask](https://learn.microsoft.com/en-us/azure/foundry/agents/media/tools/work-iq/entra-work-iq-permission.png)

En **Certificates & secrets** crea un client secret (copia el valor de inmediato: solo se muestra una vez) y anota tu **Directory (tenant) ID**.

**Paso 3 — Crea la conexión en Foundry.** En tu proyecto de Foundry → **Settings** → **Connections** → **New connection** → **Work IQ**:

| Campo | Valor |
|---|---|
| Client ID / secret | Los del paso 2 |
| Authorization URL | `https://login.microsoftonline.com/{tenant-id}/oauth2/v2.0/authorize` |
| Token / Refresh URL | `https://login.microsoftonline.com/{tenant-id}/oauth2/v2.0/token` |
| Scopes | `api://workiq.svc.cloud.microsoft/WorkIQAgent.Ask,offline_access` |

![Diálogo de conexión Work IQ en el portal de Foundry](https://learn.microsoft.com/en-us/azure/foundry/agents/media/tools/work-iq/edit-connection-portal.png)

> [!WARNING]
> Los campos de la conexión **no se pueden editar** después de crearla. Si te equivocas, bórrala y créala de nuevo. Al guardarla, Foundry muestra una **OAuth redirect URL**: añádela en tu app de Entra (**Authentication** → **Add a platform** → **Web**).

**Paso 4 — Añade el tool al agente (Python).**

```python
from azure.identity import DefaultAzureCredential
from azure.ai.projects import AIProjectClient

project = AIProjectClient(endpoint=PROJECT_ENDPOINT, credential=DefaultAzureCredential())
workiq_conn = project.connections.get("workiq-conn")

agent = project.agents.create_version(
    agent_name="workiq-agent",
    definition={
        "model": "gpt-4o-mini",
        "instructions": (
            "Eres un asistente con acceso al contexto de trabajo M365 del usuario vía Work IQ. "
            "Usa Work IQ para preguntas sobre correos, reuniones, documentos y personas."
        ),
        "tools": [{"type": "work_iq_preview", "project_connection_id": workiq_conn.id}],
    },
)
```

**Paso 5 — Prueba.** Envía "Summarize my recent emails about Project Contoso". El agente emite el tool call, Foundry lo enruta vía A2A con identidad OBO y Work IQ devuelve la síntesis respetando los permisos M365 del usuario. Errores típicos: `403` → falta licencia Copilot o admin consent; respuesta vacía → el índice de Work IQ tarda 15–30 min tras asignar la licencia.

> [!TIP]
> Para probar Work IQ sin montar un agente completo: `npm install -g @microsoft/workiq`, luego `workiq accept-eula` y `workiq ask -q "¿Qué reuniones tengo mañana?"`. El mismo paquete funciona como servidor MCP para VS Code / GitHub Copilot.

---

### Regla mental
- ¿El agente necesita saber de **correos, reuniones, Teams, gente**? → **Work IQ**.
- ¿El agente necesita **documentos, políticas, manuales, contenido indexado**? → **Foundry IQ**.
- ¿Datos tabulares/analíticos con semántica de negocio? → **Fabric IQ**.
- ¿La respuesta depende de **quién pregunta**? → Work IQ. ¿Debe ser **igual para todos y auditable**? → Foundry IQ.

### Beneficios
Distinguir las capas evita arquitecturas equivocadas: no indexes correos en una knowledge base (eso es Work IQ) ni pidas a Copilot que sirva tu manual de producto a clientes externos (eso es Foundry IQ). Cada contexto en su capa, y Foundry IQ como pegamento. Y cuando el agente necesita ambas cosas, no elijas: Work IQ y Foundry IQ conviven como tools independientes en el mismo agente, cada uno respondiendo el tipo de pregunta que le corresponde.

Sources: [What is Foundry IQ - Microsoft Learn](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/what-is-foundry-iq), [Connect agents to Microsoft 365 with Work IQ - Microsoft Learn](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/work-iq), [Quickstart: Agentic retrieval in the Azure portal - Microsoft Learn](https://learn.microsoft.com/en-us/azure/search/get-started-portal-agentic-retrieval), [Microsoft Work IQ CLI - Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/work-iq/cli), [Making Sense of Microsoft's AI Strategy - James Serra](https://www.jamesserra.com/archive/2026/02/making-sense-of-microsofts-ai-strategy-work-iq-fabric-iq-foundry-iq/)
