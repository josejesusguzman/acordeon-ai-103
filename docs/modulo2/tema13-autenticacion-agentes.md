# Métodos de autenticación de agentes

### Descripción
Un agente tiene DOS problemas de identidad: (1) cómo tu código/usuarios se autentican **hacia** el agente y los servicios de Azure, y (2) cómo el agente se autentica **hacia** las herramientas y APIs que usa. Resolver ambos sin regar claves por el código es parte del diseño de producción.

> [!NOTE]
> Contexto en Learn: [Foundry Agent Service](https://learn.microsoft.com/es-es/training/modules/develop-ai-agents-azure-vs-code/), [Environment setup](https://learn.microsoft.com/en-us/azure/ai-foundry/agents/environment-setup), [OpenAPI tools](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/openapi) y [Microsoft Entra Agent ID](https://learn.microsoft.com/en-us/entra/agent-id/)

---

## 1. Autenticación hacia Azure/Foundry (tu app → agente)

1. **API Keys:**
   - Simple: header con la key del recurso.
   - Riesgos: rotación manual, fuga en repos, sin identidad por usuario. Solo para prototipos.
2. **Microsoft Entra ID (recomendado):**
   - `DefaultAzureCredential` intenta en orden: variables de entorno → managed identity → Azure CLI → interactivo.
   ```python
   from azure.identity import DefaultAzureCredential
   from azure.ai.projects import AIProjectClient

   project = AIProjectClient(
       endpoint=PROJECT_ENDPOINT,
       credential=DefaultAzureCredential()   # sin keys en el código
   )
   ```
   - En local usa tu sesión `az login`; en producción usa **Managed Identity** del App Service/Container App: cero secretos.
   - Acceso controlado por **RBAC**.
3. **Managed Identity (system o user-assigned):**
   - Identidad administrada por Azure para tus recursos de cómputo; sin credenciales que guardar ni rotar. Es el estándar de producción.

### Roles RBAC de Foundry (renombrados en 2026)

| Rol (nuevo nombre) | Antes se llamaba | Permite |
|---|---|---|
| **Foundry Account Owner** | Azure AI Account Owner | Crear cuenta y proyectos |
| **Foundry Project Manager** | Azure AI Project Manager | Administrar el proyecto |
| **Foundry User** | Azure AI User | Crear y editar agentes |
| **Foundry Agent Consumer** | — | Solo invocar endpoints de agentes (sin crear/editar) |

**Mínimo privilegio en la práctica:** tu app de producción que solo llama al agente necesita **Foundry Agent Consumer**, no Foundry User.

---

## 2. Autenticación del agente hacia sus tools

1. **Conexiones del proyecto de Foundry (project connections):** guardas las credenciales (keys, tokens, connection strings) de servicios como AI Search o APIs externas como *connections* del proyecto; el agente las usa sin que aparezcan en el código. Si regeneras la key, solo actualizas la conexión.
2. **OpenAPI tools:** soportan tres esquemas de autenticación declarados en la definición de la tool: **anónimo**, **API key / Bearer token** (vía project connection) y **managed identity** (Entra ID, con un *audience* del servicio destino). Ver Tutorial B.
3. **Servidores MCP:** pasan headers de autenticación (por ejemplo `Authorization: Bearer …`) configurados en la conexión; con Foundry IQ el acceso puede ser **permission-aware** (respeta permisos del usuario final sobre los documentos).
4. **On-Behalf-Of (OBO) / identidad del usuario:** para que el agente actúe con los permisos DEL USUARIO (por ejemplo, leer solo el SharePoint que ese usuario puede ver), el token del usuario fluye hacia la tool. Crítico para no convertir al agente en un "super-usuario" que filtra datos.

---

## 3. Identidad propia del agente: Microsoft Entra Agent ID
- Los agentes creados en Foundry reciben una **identidad propia en Microsoft Entra** (Agent ID): aparecen en el directorio como "no human identities", se les aplican políticas, se auditan y se les puede revocar acceso como a cualquier cuenta.
- Beneficios: gobernanza centralizada (¿cuántos agentes hay y qué pueden hacer?), mínimo privilegio por agente y trazabilidad de sus acciones.
- Es el tercer nivel del modelo: usuario → app → **agente como principal propio**. La managed identity del *recurso* dice "este cómputo es de confianza"; el Agent ID dice "este *agente específico* hizo esta acción".

---

## 4. Tutorial A — Autenticar tu app hacia el agente con Microsoft Entra ID

Objetivo: eliminar API keys del código usando `DefaultAzureCredential`, con el **mismo código** en desarrollo local y producción.

### Paso 1 — Requisitos
- Proyecto de Foundry creado (setup básico o estándar) y un modelo desplegado.
- Azure CLI instalado (`az --version`).
- SDK: `pip install azure-ai-projects azure-identity`.

### Paso 2 — Asignar el rol RBAC
En el portal de Azure → recurso de Foundry → **Access control (IAM)** → **Add role assignment**:

![Asignación de roles en el portal de Azure](https://learn.microsoft.com/en-us/azure/foundry/agents/media/tools/role-assignment-portal.png)

- A tu cuenta de desarrollador: rol **Foundry User** (crear/editar agentes).
- A la identidad de la app productiva: **Foundry Agent Consumer** si solo invoca.

### Paso 3 — Desarrollo local: sesión de Azure CLI
```bash
az login                      # abre el navegador; tu sesión queda cacheada
az account show               # verifica suscripción activa
```

`DefaultAzureCredential` detectará esta sesión automáticamente — sin configurar nada más.

### Paso 4 — El código (idéntico local y producción)
```python
import os
from azure.identity import DefaultAzureCredential
from azure.ai.projects import AIProjectClient

project = AIProjectClient(
    endpoint=os.environ["FOUNDRY_PROJECT_ENDPOINT"],  # portal → proyecto → Overview
    credential=DefaultAzureCredential(),
)

openai = project.get_openai_client()
response = openai.responses.create(
    input="Hola, ¿qué puedes hacer?",
    extra_body={"agent_reference": {"name": "MiAgente", "type": "agent_reference"}},
)
print(response.output_text)
```

El endpoint tiene la forma `https://<recurso>.ai.azure.com/api/projects/<proyecto>` y se copia de la página **Overview** del proyecto. Nota: es config, no secreto — puede ir en una variable de entorno sin Key Vault.

### Paso 5 — Producción: Managed Identity
1. En tu App Service / Container App / Function: **Identity** → **System assigned** → **On** → Save.
2. En el recurso de Foundry → **IAM** → asigna a esa managed identity el rol **Foundry Agent Consumer** (o Foundry User si crea agentes).
3. Despliega el mismo código: `DefaultAzureCredential` encontrará la managed identity antes de intentar CLI. Cero secretos, cero rotación.

### Paso 6 — Verificar y depurar
```bash
# ¿Qué identidad estás usando localmente?
az ad signed-in-user show --query userPrincipalName
```

| Error | Causa → solución |
|---|---|
| `CredentialUnavailableError` | Sin `az login` local ni MI habilitada → revisa la cadena de credenciales |
| `401 Unauthorized` | Token de otra suscripción/tenant → `az login --tenant <id>` |
| `403 Forbidden` | Falta el rol RBAC o aún no propaga (~5 min) → verifica IAM |
| Funciona local, falla desplegado | MI sin rol en el recurso de Foundry → paso 5.2 |

---

## 5. Tutorial B — Autenticar las tools del agente (OpenAPI tool)

Objetivo: que el agente llame una API externa protegida, sin exponer credenciales. Tres variantes según lo que la API acepte.

### Variante 1 — API key vía project connection

**Paso 1 — Prepara el spec OpenAPI.** Debe incluir `securitySchemes` y `security` (sin esto, la key NO se inyecta):

```json
{
  "components": {
    "securitySchemes": {
      "apiKeyHeader": { "type": "apiKey", "name": "x-api-key", "in": "header" }
    }
  },
  "security": [ { "apiKeyHeader": [] } ]
}
```

Reglas: cada operación necesita `operationId` (solo letras, `-`, `_`); un solo esquema de API key por tool (¿varios? → varias tools); elimina del spec cualquier parámetro de API key (viaja por la conexión).

**Paso 2 — Crea la conexión** en el portal de Foundry: **Management center** → **Connected resources** → **+ New connection** → tipo **Custom keys**:

- **key** = el `name` del securityScheme (aquí `x-api-key`)
- **value** = tu API key real
- **Connection name** = p. ej. `my-api-connection` (lo usarás en el código)

**Paso 3 — Define la tool con la conexión:**

```python
openapi_connection = project.connections.get("my-api-connection")

openapi_key_auth_tool = {
    "type": "openapi",
    "openapi": {
        "name": "mi_api",
        "spec": openapi_spec,          # con securitySchemes + security
        "auth": {
            "type": "project_connection",
            "security_scheme": {"project_connection_id": openapi_connection.id},
        },
    },
}

agent = project.agents.create_version(
    agent_name="AgenteConAPI",
    definition=PromptAgentDefinition(
        model="gpt-4.1-mini",
        instructions="Usa la tool mi_api para responder.",
        tools=[openapi_key_auth_tool],
    ),
)
```

En tiempo de ejecución, Foundry inyecta el header `x-api-key: <valor de la conexión>` en cada llamada — la key nunca toca tu código ni el prompt.

**Bearer token:** mismo mecanismo con el securityScheme apuntando al header `Authorization`:

```json
"securitySchemes": { "bearerAuth": { "type": "apiKey", "name": "Authorization", "in": "header" } }
```

y en la conexión: key = `Authorization`, value = `Bearer <token>` (la palabra `Bearer` + espacio DEBE ir en el value).

### Variante 2 — Managed identity (APIs de Azure / Entra)

Para servicios que aceptan tokens de Entra (Storage, Graph, tu propia API registrada):

1. Habilita la **system-assigned managed identity** del recurso de Foundry:

   ![Managed identity en el portal de Azure](https://learn.microsoft.com/en-us/azure/foundry/agents/media/tools/managed-identity-portal.png)

2. En el recurso destino → **Access control (IAM)** → asigna a esa identidad el rol necesario (mínimo *Reader*, o el específico como *Storage Blob Data Reader*).
3. Define la tool indicando el **audience** (identificador OAuth2 del servicio destino):

```python
openapi_mi_auth_tool = {
    "type": "openapi",
    "openapi": {
        "name": "mi_storage",
        "spec": openapi_spec,
        "auth": {
            "type": "managed_identity",
            "security_scheme": {"audience": "https://storage.azure.com"},
        },
    },
}
```

| Servicio destino | Audience |
|---|---|
| Foundry Tools / Cognitive Services | `https://cognitiveservices.azure.com/` |
| Azure Resource Manager | `https://management.azure.com/` |
| Microsoft Graph | `https://graph.microsoft.com/` |
| Azure Storage | `https://storage.azure.com` |
| API propia registrada en Entra | su **Application ID URI** del app registration |

### Variante 3 — Anónimo (APIs públicas)

```python
from azure.ai.projects.models import OpenApiTool, OpenApiFunctionDefinition, OpenApiAnonymousAuthDetails

weather_tool = OpenApiTool(
    openapi=OpenApiFunctionDefinition(
        name="get_weather",
        spec=openapi_weather,               # p. ej. wttr.in
        description="Clima por ubicación.",
        auth=OpenApiAnonymousAuthDetails(),
    )
)
```

### Errores comunes del tutorial B

| Síntoma | Causa → solución |
|---|---|
| La API key no llega a la API | Falta `securitySchemes` o `security` en el spec, o el `name` no coincide con la key de la conexión |
| Tool no se registra | `operationId` ausente o con caracteres inválidos |
| 401 con Bearer | El value de la conexión no incluye `Bearer ` (con espacio) |
| 403 con managed identity | MI sin rol en el recurso destino, o audience equivocado |
| Key regenerada y todo falla | La conexión guarda la key vieja → actualízala en Connected resources |

---

## Buenas prácticas (checklist)
- [ ] Nada de keys hardcodeadas: `DefaultAzureCredential` + Managed Identity.
- [ ] Secretos inevitables → **project connections** (tools) o **Azure Key Vault** (app).
- [ ] RBAC de mínimo privilegio para usuarios Y agentes (*Foundry Agent Consumer* para apps que solo invocan).
- [ ] Tools sensibles con identidad del usuario (OBO), no con identidad global.
- [ ] Rotación y auditoría: logs de quién/qué agente accedió a qué.
- [ ] Redes: Private Link para que endpoints no queden expuestos a internet (standard setup con BYO VNet).

## Regla mental para el examen
- "¿Sin gestionar credenciales en producción?" → **Managed Identity**.
- "¿Mismo código local y en la nube?" → **DefaultAzureCredential**.
- "¿La tool llama una API con key sin exponerla?" → **project connection** + `securitySchemes` en el spec.
- "¿La tool llama una API de Azure/Graph?" → **managed identity** + **audience** correcto.
- "¿El agente debe respetar los permisos del usuario sobre los datos?" → **identidad del usuario / permission-aware retrieval**.
- "¿Gobernar la identidad de los agentes como cuentas?" → **Entra Agent ID**.

### Beneficios
Una estrategia de identidad correcta hace que el agente sea auditable y contenible: sabes quién es, qué puede tocar y puedes apagarlo — exactamente lo que un auditor (y el examen) quieren escuchar.
