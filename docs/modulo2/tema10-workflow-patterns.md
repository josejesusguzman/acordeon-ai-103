# Workflow patterns en Microsoft Foundry: diferencias y cuándo usar cada uno

### Descripción
Los **workflows** de Microsoft Foundry orquestan agentes y otros componentes como un grafo de nodos (agentes, condiciones, loops, entrada humana) con variables compartidas. Foundry ofrece **patrones predefinidos**; el examen espera que sepas distinguirlos y elegir.

> [!NOTE]
> Módulo de referencia: [Build agent-driven workflows using Microsoft Foundry](https://learn.microsoft.com/es-es/training/modules/build-agent-workflows-microsoft-foundry/) (unidad *Identify Workflow Patterns*) y [Build a workflow in Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/workflow)

> [!IMPORTANT]
> Foundry **retira el visual designer de workflows el 1 de diciembre de 2026**. Los patrones no desaparecen: se migran a **Microsoft Agent Framework** (YAML declarativo o código, desplegado como hosted agent), a **Azure Logic Apps** (si quieres seguir en un lienzo visual) o a **A2A** (para handoffs ligeros entre dos agentes). El YAML que exportas del designer es el artefacto portable.

### Los 3 patrones predefinidos

1. **Sequential (secuencial):**
   - Camino fijo, paso a paso: cada nodo se ejecuta en orden y pasa su salida al siguiente.
   - Ideal para pipelines y procesos multi-etapa: validar entrada → enriquecer datos → generar respuesta final.
   - **Fortaleza:** predecible y fácil de razonar; el mejor punto de partida.

2. **Human-in-the-loop:**
   - El workflow **pausa** en puntos definidos para pedir aprobación o input humano; hace la pregunta, espera respuesta y reanuda según lo respondido.
   - Ideal para: aprobaciones, confirmaciones, contexto que solo una persona puede aportar, y escalamiento de casos de baja confianza.
   - **Fortaleza:** equilibra automatización con supervisión.

3. **Group chat:**
   - Orquestación dinámica entre múltiples agentes: el control cambia de agente según contexto, reglas o resultados intermedios; los agentes construyen sobre las salidas de los demás.
   - Ideal para: soporte multi-dominio, colaboración de especialistas, requests complejos sin camino fijo.
   - **Fortaleza:** flexibilidad; **costo:** menos predecible.

### Piezas con las que se construyen (conceptos de la unidad *Understand Workflows*)
- **Nodos:** agentes (*Invoke agent*), lógica (*If/Else*, *Go to*, *For-Each*), transformación de datos (*Set variable*, *Parse value*), chat básico (*Send message*, *Ask a question*) y fin.
- **Variables:** *system* (prefijo `System.`: contexto de la conversación, p. ej. `System.LastMessage.Text`) y *local* (prefijo `Local.`: datos capturados durante la ejecución).
- **Structured outputs:** los agentes devuelven JSON tipado (JSON Schema) que las condiciones evalúan para enrutar.
- **Power Fx:** el lenguaje de expresiones que evalúa condiciones y manipula datos (ver tema siguiente).

---

## En qué casos se usa cada patrón

| Escenario | Patrón | Por qué |
|---|---|---|
| Proceso repetible con etapas claras (ETL conversacional, redacción→revisión→publicación) | Sequential | El orden nunca cambia; cada etapa consume la salida de la anterior |
| Aprobación de gastos, publicación de contenido, acciones irreversibles | Human-in-the-loop | Hay un punto donde la responsabilidad debe ser humana |
| Ticket que puede ser de facturación, técnico o ventas y requiere especialistas colaborando | Group chat | El camino no se conoce de antemano; depende del contenido |
| Lista de elementos a procesar uno por uno (tickets, facturas) | Sequential + For-Each | Mismo pipeline aplicado N veces |
| Ítems de baja confianza deben revisarse por un humano | Cualquiera + escalamiento (If confianza < umbral → humano) | Automatiza lo seguro, supervisa lo dudoso |
| Escalamiento, fallback o handoff entre expertos | Group chat | El control se cede dinámicamente según resultados intermedios |

**Señales para decidir:**

- ¿Puedes dibujar el proceso como una flecha recta? → **Sequential**.
- ¿Alguna decisión tiene consecuencias que nadie quiere delegar a un modelo (dinero, publicación, borrado)? → inserta **Human-in-the-loop** justo antes.
- ¿La primera pregunta que te haces es "depende de qué pida el usuario"? → **Group chat**.
- ¿Necesitas predictibilidad y auditoría por encima de flexibilidad? → evita group chat: encadena sequential + if/else aunque el grafo quede más largo.

### Caso ficticio 1 — Sequential: reclamaciones de Contoso Seguros
Contoso Seguros recibe cientos de reclamaciones por correo. El proceso es siempre el mismo, así que es un pipeline de tres agentes:

1. **Agente Clasificador** lee la reclamación y devuelve JSON estructurado: `{tipo: "auto", urgencia: "alta", poliza: "C-4412"}`.
2. **Agente Verificador** toma ese JSON, valida la póliza contra la knowledge base de pólizas y añade `{cobertura_aplica: true}`.
3. **Agente Redactor** genera la carta de respuesta al cliente con los datos anteriores.

Nadie decide rutas: cada agente recibe la salida del anterior vía variables. Si mañana se añade "detectar fraude", se inserta un nodo más en la cadena.

### Caso ficticio 2 — Human-in-the-loop: viáticos de Fabrikam
Fabrikam automatiza reembolsos de viáticos. Un **Agente Extractor** lee el recibo y devuelve `{monto: 620, categoria: "hotel", confianza: 0.93}`. Un nodo **If/Else** con Power Fx evalúa: `Local.Reembolso.monto > 500 || Local.Reembolso.confianza < 0.8`.

- Rama *false*: se aprueba automático y un **Send message** confirma al empleado.
- Rama *true*: un nodo **Ask a question** pausa el workflow y pregunta al gerente: *"Reembolso de $620 (hotel) de Ana López. ¿Aprobar? (sí/no)"*. El workflow queda en espera; con la respuesta guardada en `Local.Decision`, otro If/Else ejecuta el pago o notifica el rechazo.

Este es exactamente el ejemplo típico de examen: **Sequential + If/Else (Power Fx) + Human-in-the-loop** solo en la rama que lo necesita.

### Caso ficticio 3 — Group chat: mesa de ayuda de Northwind Software
Northwind tiene un solo chat de soporte pero tres dominios: **Facturación**, **Técnico** y **Ventas**. Un cliente escribe: *"Me cobraron dos veces la licencia Pro y además el instalador falla en Windows 11; ¿me conviene mejor el plan Enterprise?"*.

Ningún camino fijo cubre eso. En un workflow **Group chat**, los tres agentes especialistas comparten la conversación: el orquestador cede el control primero al de Facturación (duplicado de cobro), luego al Técnico (instalador), y el de Ventas construye sobre lo anterior para recomendar el plan — cada uno viendo las salidas de los demás. La respuesta final integra los tres dominios sin que el diseñador haya previsto esa combinación.

---

## Tutorial 1: Implementar un workflow Sequential

Requisitos comunes a los tres tutoriales: proyecto de Microsoft Foundry con modelo desplegado y rol **Contributor** (o superior) en el proyecto.

**Paso 1 — Entra al designer.** Inicia sesión en [Microsoft Foundry](https://ai.azure.com) con el toggle **New Foundry** activado → menú superior **Build** → **Create new workflow** → **Sequential**.

![Toggle de New Foundry](https://learn.microsoft.com/en-us/azure/foundry/media/version-banner/new-foundry.png)

**Paso 2 — Asigna agentes a los nodos.** El template trae nodos de agente en cadena. Selecciona cada nodo y elige un agente existente o crea uno nuevo (nombre, descripción, modelo, prompt, tools). Para el caso Contoso: Clasificador → Verificador → Redactor. Para añadir más nodos usa el icono **+** del lienzo → **Invoke agent**.

**Paso 3 — Configura salida estructurada (el pegamento del pipeline).** En la configuración del agente: **Details** → icono de parámetros → **Text format: JSON Schema**:

![Configurar formato JSON Schema en el agente](https://learn.microsoft.com/en-us/azure/foundry/media/workflows/select-parameters.png)

Pega tu esquema (p. ej. `{tipo, urgencia, poliza}`) en **Add response format** y guarda:

![Añadir response format JSON](https://learn.microsoft.com/en-us/azure/foundry/media/workflows/response-format.png)

**Paso 4 — Guarda la salida en una variable.** En **Action settings** → **Save output json_object/json_schema as** → **Create new variable** (p. ej. `Reclamacion`). Los nodos siguientes la leen como `Local.Reclamacion`:

![Guardar la salida del agente como variable](https://learn.microsoft.com/en-us/azure/foundry/media/workflows/save-output.png)

**Paso 5 — Guarda y ejecuta.** Pulsa **Save** (Foundry **no guarda automáticamente**; cada guardado crea una versión inmutable) y luego **Run Workflow**. Verifica en el visualizador que cada nodo se complete, que el chat muestre lo esperado y que las variables contengan los JSON correctos.

---

## Tutorial 2: Implementar Human-in-the-loop

**Paso 1 — Crea el workflow.** **Create new workflow** → **Human in the loop** (o añade estos nodos a cualquier workflow existente).

**Paso 2 — Añade el nodo de pregunta.** Icono **+** → **Ask a question**. Escribe la pregunta al humano y en **Save user response as** define la variable (p. ej. `Decision`). Aquí es donde el workflow **pausa y espera**:

![Nodo Ask a question con variable de respuesta](https://learn.microsoft.com/en-us/azure/foundry/media/workflows/ask-a-question-node.png)

**Paso 3 — Enruta según la respuesta.** Icono **+** → **If/Else**. En **Condition** escribe la expresión Power Fx; al teclear `System.` o `Local.` el editor autocompleta las variables disponibles (p. ej. `Lower(Local.Decision) = "sí"` o, para el caso Fabrikam, `Local.Reembolso.monto > 500`):

![Condición If/Else con variables del sistema](https://learn.microsoft.com/en-us/azure/foundry/media/workflows/if-else-condition.png)

**Paso 4 — Define cada rama.** En **Next Action** de cada rama añade lo que corresponda: un **Send message** de confirmación, un agente que ejecute la acción, o un **Go to** para reintentar. Puedes usar Power Fx en los mensajes, p. ej. `{Upper(Local.Decision)}`:

![Send message usando una variable con Power Fx](https://learn.microsoft.com/en-us/azure/foundry/media/workflows/variable-message.png)

**Paso 5 — Prueba la pausa/reanudación.** **Save** → **Preview**/**Run Workflow**. Envía un mensaje, comprueba que el workflow se detiene en la pregunta, responde como lo haría el aprobador y verifica que toma la rama correcta:

![Prueba del workflow en el panel de preview](https://learn.microsoft.com/en-us/azure/foundry/media/workflows/type-question.png)

---

## Tutorial 3: Implementar Group chat

**Paso 1 — Crea el workflow.** **Create new workflow** → **Group chat**. El lienzo es el mismo de los tutoriales anteriores; cambia la orquestación: en lugar de una cadena fija, los agentes participan en una conversación compartida donde el control rota según contexto.

**Paso 2 — Añade los especialistas.** Añade cada agente (Facturación, Técnico, Ventas para el caso Northwind) con **Invoke agent**. Lo crítico aquí son las **descripciones e instrucciones de cada agente**: el orquestador las usa para decidir a quién ceder el turno. Sé explícito: *"Responde SOLO temas de facturación: cobros, reembolsos, facturas. Si el tema es técnico o comercial, indícalo y no respondas."*

**Paso 3 — Acota la dinámica.** Group chat es el patrón menos predecible; contrólalo con: instrucciones de terminación claras (cuándo se considera resuelta la conversación), límites de turnos, y agentes que declaren explícitamente cuándo un tema no es suyo. Si necesitas garantías duras (p. ej. "Facturación siempre revisa primero"), considera volver a Sequential + If/Else.

**Paso 4 — Guarda, ejecuta y observa la rotación.** **Save** → **Run Workflow**. Lanza una pregunta multi-dominio y observa en el visualizador cómo el control pasa de un agente a otro y cómo cada uno construye sobre las salidas anteriores. Prueba también preguntas de un solo dominio para verificar que no intervienen especialistas innecesarios (cada turno extra cuesta tokens y latencia).

> [!TIP]
> Activa el **YAML Visualizer View** (toggle en el designer) en cualquiera de los tres tutoriales: verás el workflow como YAML editable y podrás **exportarlo** — es tu seguro de migración a Agent Framework antes del retiro del designer (dic-2026), y en el examen refuerza la idea de que el patrón es declarativo, no solo dibujo.

---

### Ejemplo típico de examen
"Un workflow procesa solicitudes de reembolso; si el monto > $500 o la confianza del agente < 0.8 debe aprobarlo un gerente; el resto se aprueba automático."
→ **Sequential + If/Else (Power Fx) + Human-in-the-loop** para la rama de aprobación (es el caso Fabrikam de arriba, implementado con el Tutorial 2).

### Troubleshooting rápido
- No aparece la opción de workflows o no puedes editar → te falta rol **Contributor** en el proyecto.
- Los cambios "se pierden" → no pulsaste **Save** (no hay autoguardado).
- Error Power Fx "Name isn't valid" → falta el prefijo `System.` o `Local.`.
- Salida inesperada → revisa que cada nodo de agente tenga agente asignado y que el JSON Schema guardado sea válido.

### Beneficios
Los patrones dan un vocabulario de diseño: empiezas identificando si tu proceso es fijo (sequential), supervisado (human-in-the-loop) o colaborativo (group chat), y el lienzo de Foundry te da los nodos exactos para materializarlo sin código complejo. Y como el resultado es YAML declarativo, ese diseño sobrevive al designer: los mismos patrones se ejecutan en Microsoft Agent Framework como hosted agents.

Sources: [Build a workflow in Microsoft Foundry - Microsoft Learn](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/workflow), [Microsoft Agent Framework workflow orchestrations - Microsoft Learn](https://learn.microsoft.com/en-us/agent-framework/workflows/orchestrations/), [Build agent-driven workflows using Microsoft Foundry - Microsoft Learn](https://learn.microsoft.com/es-es/training/modules/build-agent-workflows-microsoft-foundry/)
