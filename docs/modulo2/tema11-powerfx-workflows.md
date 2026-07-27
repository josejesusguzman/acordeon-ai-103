# Ejemplos de uso de Power Fx en workflows

### Descripción
**Power Fx** es el lenguaje low-code estilo Excel que actúa como "pegamento" de los workflows de Foundry: manipula datos, evalúa condiciones y controla el flujo sin código complejo. Aparece donde haya decisiones (If/Else), asignación de variables (Set) o loops (For-Each).

> [!NOTE]
> Unidad de referencia: [Apply Power Fx in Workflows](https://learn.microsoft.com/en-us/training/modules/build-agent-workflows-microsoft-foundry/6-apply-power-fx?pivots=text) · Lenguaje completo: [Power Fx overview](https://learn.microsoft.com/en-us/power-platform/power-fx/overview)

---

## 1. Fundamentos del lenguaje

### Qué es una fórmula
Una fórmula Power Fx es una **expresión que evalúa a un valor** (como una celda de Excel, pero sin el `=` inicial). No se escriben "programas" con statements imperativos: se declara *qué* valor se quiere, no *cómo* calcularlo paso a paso.

```text
Upper(Local.Input)                    → "HOLA"
Local.Confidence > 0.8                → true / false
Local.Precio * 1.16                   → número con IVA
```

### Reglas de sintaxis esenciales

| Regla | Ejemplo |
|---|---|
| Strings van entre comillas dobles | `"Escalate"` |
| Comilla dentro de string: se duplica | `"Dijo ""hola"""` |
| `=` es **comparación**, no asignación | `Local.Categoria = "tecnico"` |
| `<>` es "distinto de" | `Local.Estado <> "cerrado"` |
| Acceso a propiedades con punto | `Local.Ticket.Amount` |
| Registros con llaves | `{Nombre: "Ana", Edad: 30}` |
| Tablas/listas con corchetes | `[10, 20, 30]` |
| Comentarios | `// línea` y `/* bloque */` |
| Las funciones se anidan libremente | `Upper(Trim(Local.Input))` |

> [!TIP]
> El separador de argumentos depende de la configuración regional: en locale inglés es `,` (el usado en la documentación y en estos ejemplos); en locale español puede ser `;` con decimal `,`.

### Tipos de datos principales

| Tipo | Literal / ejemplo | Nota |
|---|---|---|
| Text | `"hola"` | Concatenable con `&` |
| Number | `3.14`, `42` | Decimal con punto (locale en) |
| Boolean | `true`, `false` | Resultado de comparaciones |
| Date/Time | `Today()`, `Now()` | Funciones, no literales |
| Record | `{Id: 1, Monto: 250}` | Conjunto de campos con nombre |
| Table | `[1, 2, 3]` o `Table({Id:1}, {Id:2})` | Colección de registros |
| Blank | `Blank()` | "Vacío/null"; se detecta con `IsBlank` |

### Variables en workflows
- **`System.`** — contexto del workflow/conversación (solo lectura): actividad actual, último mensaje, información del usuario. Ej.: `System.LastMessage.Text`, `System.User.DisplayName`.
- **`Local.`** — datos capturados o creados durante la ejecución (inputs del usuario, structured outputs de agentes, resultados de nodos Set), usables en nodos posteriores.

---

## 2. Operadores

| Categoría | Operadores | Ejemplo |
|---|---|---|
| Aritméticos | `+  -  *  /  ^` | `Local.Precio * 0.9` |
| Comparación | `=  <>  <  >  <=  >=` | `Local.Confidence >= 0.8` |
| Lógicos | `&&` / `And`, `\|\|` / `Or`, `!` / `Not` | `Local.Score > 0.8 && !IsBlank(Local.Email)` |
| Concatenación | `&` | `Local.Nombre & " " & Local.Apellido` |
| Pertenencia | `in` (ignora mayúsculas), `exactin` | `"urgente" in Local.Asunto` |
| Acceso | `.` | `Local.Cliente.Correo` |

> [!IMPORTANT]
> `&` concatena texto (equivale a `Concatenate`). No confundir con `&&`, que es el AND lógico.

---

## 3. Tabla de fórmulas del módulo oficial

| Propósito | Fórmula | Nota |
|---|---|---|
| Texto a mayúsculas | `Upper(Local.Input)` | Transforma un string |
| Texto a minúsculas | `Lower(Local.Input)` | |
| Longitud de un string | `Len(Local.Input)` | Número de caracteres |
| Chequeo condicional | `Local.Confidence > 0.8` | true/false, para nodos If/Else |
| Lógica If/Else | `If(Local.Confidence > 0.8, "Proceed", "Escalate")` | Devuelve uno de dos valores |
| Sumar lista | `Sum([10, 20, 30])` | |
| Sumar columna de tabla | `Sum(Local.ItemList, Amount)` | Suma la propiedad `Amount` de cada registro |
| Contar elementos | `Count(Local.ItemList)` | |
| ¿Está vacío? | `IsBlank(Local.Input)` | true si la variable está vacía |
| ¿Tabla vacía? | `IsEmpty(Local.ItemList)` | true si no hay registros |
| Iterar elementos | `ForAll(Local.ItemList, Upper(Name))` | Aplica fórmula a cada ítem |
| Concatenar texto | `Concatenate(Local.FirstName, " ", Local.LastName)` | Une strings |

---

## 4. Funciones clave por categoría (ampliación)

### Texto
| Función | Sintaxis | Ejemplo → resultado |
|---|---|---|
| `Left / Right / Mid` | `Left(texto, n)` · `Mid(texto, inicio, n)` | `Left("ticket-4521", 6)` → `"ticket"` |
| `Trim` | `Trim(texto)` | Quita espacios sobrantes |
| `Substitute` | `Substitute(texto, viejo, nuevo)` | `Substitute("a-b-c", "-", "/")` → `"a/b/c"` |
| `Split` | `Split(texto, separador)` | Devuelve tabla de fragmentos |
| `Find` | `Find(buscar, dentroDe)` | Posición (Blank si no está) |
| `StartsWith / EndsWith` | `StartsWith(texto, prefijo)` | `StartsWith(Local.Folio, "INV")` |
| `Text` | `Text(valor, formato)` | `Text(1234.5, "#,##0.00")` → `"1,234.50"` |
| `Value` | `Value(texto)` | `"3.14"` → número `3.14` |

`Text()` y `Value()` son los conversores clave: Power Fx **no mezcla tipos implícitamente**, así que para insertar un número en un mensaje se usa `Text(...)` y para operar con un texto numérico se usa `Value(...)`.

### Lógica y condiciones
| Función | Sintaxis | Uso |
|---|---|---|
| `If` | `If(cond, siTrue [, cond2, res2, ...], siFalse)` | Acepta pares condición/resultado encadenados (elseif) |
| `Switch` | `Switch(expr, caso1, res1, caso2, res2, default)` | Comparar una expresión contra varios valores exactos |
| `And / Or / Not` | `And(c1, c2)` | Alternativa a `&& \|\| !` |
| `IsBlank` | `IsBlank(x)` | Variable/valor vacío |
| `IsEmpty` | `IsEmpty(tabla)` | Tabla sin registros |
| `Coalesce` | `Coalesce(a, b, ...)` | Primer valor no-blank: valor por defecto |
| `IfError / IsError` | `IfError(expr, fallback)` | Manejo de errores de evaluación |

```text
// If encadenado (elseif):
If(Local.Score > 0.9, "Auto",
   Local.Score > 0.7, "Revisar",
   "Escalar")

// Switch equivalente por valor exacto:
Switch(Local.Categoria,
   "facturacion", "AgenteFacturas",
   "tecnico",     "AgenteTecnico",
   "AgenteGeneral")   // default

// Valor por defecto si el usuario no escribió nada:
Coalesce(Local.Nombre, "invitado")
```

### Tablas y agregación
| Función | Sintaxis | Uso |
|---|---|---|
| `Sum / Average / Min / Max` | `Sum(tabla, columna)` | Agregan una columna numérica |
| `CountRows` | `CountRows(tabla)` | Total de registros (la más general) |
| `Count / CountA` | `Count(tabla)` | `Count` cuenta números; `CountA` no-blanks |
| `CountIf` | `CountIf(tabla, cond)` | `CountIf(Local.Tickets, Priority = "alta")` |
| `Filter` | `Filter(tabla, cond)` | Subconjunto que cumple la condición |
| `LookUp` | `LookUp(tabla, cond [, resultado])` | Primer registro que cumple |
| `First / Last / FirstN / LastN` | `First(tabla)` | Devuelve registro(s) |
| `Sort / SortByColumns` | `Sort(tabla, expr [, SortOrder.Descending])` | Ordenar |
| `Distinct` | `Distinct(tabla, columna)` | Valores únicos |
| `ForAll` | `ForAll(tabla, fórmula)` | Evalúa la fórmula por registro; devuelve tabla |

Dentro de `Filter`, `ForAll`, `CountIf`, etc., los **campos del registro actual se referencian directo por nombre** (o con `ThisRecord.` para desambiguar):

```text
Filter(Local.Tickets, Priority = "alta" && Status <> "cerrado")
ForAll(Local.Tickets, ThisRecord.Id & ": " & Upper(ThisRecord.Subject))
LookUp(Local.Clientes, Id = Local.ClienteId, Email)
```

### Fechas y matemáticas
| Función | Ejemplo |
|---|---|
| `Now() / Today()` | Fecha-hora actual / fecha de hoy |
| `DateAdd` | `DateAdd(Today(), 7, TimeUnit.Days)` → en una semana |
| `DateDiff` | `DateDiff(Local.Creado, Now(), TimeUnit.Hours)` → horas transcurridas |
| `Text` con formato de fecha | `Text(Now(), "dd/mm/yyyy hh:mm")` |
| `Round / RoundUp / RoundDown` | `Round(Local.Total, 2)` |
| `Abs / Mod / Sqrt / Power` | `Mod(Local.N, 2) = 0` → ¿es par? |

---

## 5. Dónde se usan en el workflow

1. **Nodos If/Else (puntos de decisión):** evalúan condiciones sobre variables o **structured outputs** de agentes. Ejemplo clásico — escalamiento por confianza:
   ```text
   If(Local.Confidence > 0.8, "Proceed", "Escalate")
   ```
   Si el agente clasificador devolvió `{"categoria": "reembolso", "confidence": 0.65}`, la rama "Escalate" lleva a un nodo human-in-the-loop. La condición puede ser compuesta:
   ```text
   Local.Confidence > 0.8 && Local.Categoria <> "legal"
   ```

2. **Nodos For-Each (loops):** iteran colecciones aplicando las mismas acciones a cada ítem — por ejemplo, procesar una lista de tickets sin duplicar nodos:
   ```text
   ForAll(Local.Tickets, ...)   // dentro del loop se usa el ítem actual (ThisRecord)
   ```

3. **Asignación de variables (Set):** capturar y transformar datos entre nodos:
   ```text
   Set: Local.NombreCompleto = Concatenate(Local.Nombre, " ", Local.Apellido)
   Set: Local.TotalFacturas  = Sum(Local.Facturas, Monto)
   Set: Local.EsUrgente      = "urgente" in Lower(Local.Asunto)
   ```

---

## 6. Mini-escenarios prácticos

- **Validar entrada del usuario antes de llamar al agente:**
  `If(IsBlank(Trim(Local.Input)), "PedirDatos", "ContinuarFlujo")`
- **Enrutar por categoría del structured output:**
  `Switch(Local.Categoria, "facturacion", "AgenteFacturas", "tecnico", "AgenteTecnico", "AgenteGeneral")`
- **Detectar palabra clave en el mensaje (sin importar mayúsculas):**
  `"cancelar" in Local.Input`
- **Contar solo pendientes de alta prioridad:**
  `CountIf(Local.Tickets, Priority = "alta" && Status = "pendiente")`
- **Tomar el registro relevante de una tabla:**
  `LookUp(Local.Ordenes, Id = Local.OrdenId, Total)`
- **Normalizar un correo capturado:**
  `Lower(Trim(Local.Email))`
- **SLA vencido (más de 24 h desde creación):**
  `DateDiff(Local.Creado, Now(), TimeUnit.Hours) > 24`
- **Resumir montos para el reporte final:**
  `Concatenate("Procesadas ", Text(CountRows(Local.Items)), " solicitudes por $", Text(Sum(Local.Items, Amount), "#,##0.00"))`
- **Fallback seguro si el agente no devolvió confianza:**
  `Coalesce(Local.Confidence, 0) > 0.8`

---

## 7. Errores comunes (gotchas)

| Error | Corrección |
|---|---|
| Usar `=` para asignar | `=` solo compara; la asignación la hace el nodo **Set** |
| Confundir `IsBlank` con `IsEmpty` | `IsBlank` → valores/variables; `IsEmpty` → tablas sin registros |
| Concatenar número sin convertir | `"Total: " & Local.Total` puede fallar → `"Total: " & Text(Local.Total)` |
| Usar `Count` para contar registros | `Count` cuenta columnas numéricas; para registros usa `CountRows` |
| Comparación sensible a mayúsculas | `Local.Cat = "Tecnico"` falla con `"tecnico"` → compara con `Lower(...)` o usa `in` |
| Anidar Ifs para multi-rama | Usa la forma encadenada de `If(...)` o `Switch(...)` |

### Beneficios
Power Fx permite que el workflow reaccione dinámicamente a inputs, salidas de agentes y datos almacenados con fórmulas legibles tipo Excel: lógica compleja, mantenible y sin desplegar código.
