# Tema Complementario 5: Seguridad ofensiva — OWASP Top 10 para aplicaciones LLM

### Descripción

Los guardrails de contenido (tema del Módulo 1) cubren *qué dice* el modelo; la seguridad de la aplicación cubre *qué le pueden hacer*. El **OWASP Top 10 for LLM Applications** es el estándar de facto para pensar amenazas en apps con LLM, y un ingeniero intermedio debe conocerlo como conoce el OWASP web clásico.

Pero hay una diferencia incómoda con la seguridad web tradicional que conviene aceptar desde el principio.

---

### El problema de fondo: no existe un canal de control

En SQL resolvimos la inyección con **consultas parametrizadas**: hay un canal para el código y otro para los datos, y el motor los distingue por construcción. En las aplicaciones LLM **ese canal no existe**. Instrucciones y datos viajan juntos como texto en la misma ventana de contexto, y el modelo decide qué es qué por interpretación estadística, no por una regla del lenguaje.

De ahí se derivan tres consecuencias que definen toda la disciplina:

1. **La inyección de prompts no es un bug que se parchea, es una propiedad del diseño actual.** No esperes una versión del modelo que la elimine. Lo que sí puedes hacer es construir el sistema para que una inyección exitosa no logre nada útil.
2. **Los filtros de patrones ayudan pero no cierran el problema.** La investigación sobre ataques de tipo *best-of-N* muestra un escalamiento de tipo ley de potencias: con suficientes variaciones (mayúsculas aleatorias, espaciado, reformulaciones, codificaciones), un atacante persistente termina encontrando una que pasa. El rate limiting encarece el ataque; no lo previene.
3. **Por eso la defensa se mueve del modelo a la arquitectura.** La pregunta correcta no es "¿puedo evitar que el modelo sea engañado?" sino **"¿qué pasa cuando lo engañen?"**. Si la respuesta es "nada grave, porque no tiene permisos para hacer daño", el sistema está bien diseñado.

> [!IMPORTANT]
> Trata **toda** salida del modelo como entrada no confiable de usuario, y **todo** contenido recuperado (documentos, páginas, correos, resultados de tools) como potencialmente hostil. Ese único cambio de mentalidad resuelve más problemas que cualquier filtro.

---

### Los dos Top 10 que necesitas conocer

OWASP mantiene ahora **dos** listas complementarias, y confundirlas es un error común:

| | **Top 10 for LLM Applications (2025)** | **Top 10 for Agentic Applications (2026)** |
|---|---|---|
| Códigos | LLM01–LLM10 | ASI01–ASI10 |
| Alcance | Apps que *usan* un LLM (chat, RAG, clasificación) | Agentes que *planean, deciden y actúan* con herramientas |
| Riesgo dominante | Manipulación de la salida y fuga de datos | Ejecución de acciones no autorizadas en sistemas reales |
| Publicado | Edición 2025 | 9 de diciembre de 2025 (Black Hat Europe) |

La segunda no reemplaza a la primera: **la extiende**. Si tu sistema tiene herramientas, memoria persistente o varios agentes hablando entre sí, necesitas las dos.

---

### Aspectos Clave

#### 1. El Top 10 para aplicaciones LLM (edición 2025), con mitigaciones

| ID | Riesgo | En una línea | Mitigaciones que sí mueven la aguja |
|---|---|---|---|
| **LLM01** | Prompt Injection | Instrucciones maliciosas directas o escondidas en contenido que el modelo lee | Separación estructurada instrucción/dato, clasificadores de inyección sobre el contenido recuperado, privilegio mínimo en tools, **asumir que la inyección va a ocurrir** |
| **LLM02** | Sensitive Information Disclosure | Filtra PII o secretos de su contexto o entrenamiento | Redacción de PII antes del prompt, cero secretos en el system prompt, recuperación consciente de permisos, filtrado de salida |
| **LLM03** | Supply Chain | Modelos, datasets o paquetes comprometidos | Catálogos curados, formatos seguros (safetensors) en vez de pickle, escaneo de modelos, versiones fijadas, AIBOM |
| **LLM04** | Data & Model Poisoning | Contaminar el fine-tuning o la base de conocimiento del RAG | Controlar **quién puede escribir** en las fuentes, validar datasets, procedencia y firmas, monitorear drift |
| **LLM05** | Improper Output Handling | Ejecutar o renderizar la salida sin validar → XSS, SQLi, SSRF vía LLM | Escapar y sanitizar **siempre**; consultas parametrizadas; sandbox para código generado; CSP y sanitización de markdown |
| **LLM06** | Excessive Agency | El agente tiene permisos de más y causa daño real | Mínimo privilegio por herramienta, confirmación humana para lo irreversible, límites de gasto y de tasa, radio de impacto acotado |
| **LLM07** | System Prompt Leakage | Extraen tu system prompt, y con él tu lógica | Nunca poner secretos ahí. Diseña asumiendo que es público |
| **LLM08** | Vector & Embedding Weaknesses | Ataques al RAG: recuperar documentos de otros, invertir embeddings, envenenar el índice | Filtrado por permisos **en el índice** (no después), aislamiento por tenant, control de escritura sobre el corpus |
| **LLM09** | Misinformation | Confiar en salidas alucinadas (el clásico: abogados citando casos inventados) | Grounding con citas verificables, evaluación de groundedness, UX que comunique incertidumbre, abstención explícita |
| **LLM10** | Unbounded Consumption | Abuso que dispara costos o tumba el servicio (*denial of wallet*) | Rate limiting por usuario, cuotas, `max_tokens`, presupuestos con corte, detección de patrones de abuso |

Dos notas que la tabla no captura:

- **LLM07 es más grave de lo que parece.** El system prompt no solo revela tu lógica de negocio: le da al atacante el mapa exacto de tus defensas para diseñar el siguiente intento. Asume que es extraíble, pero no lo regales.
- **LLM09 no es un problema "de calidad".** Cuando el usuario actúa sobre una salida inventada —un diagnóstico, una cifra, una referencia legal— el daño es real aunque no haya un atacante. Es la única entrada de la lista donde el adversario puede ser el azar.

#### 2. El Top 10 agéntico (ASI01–ASI10)

Cuando el sistema **actúa**, la superficie cambia por completo:

| ID | Riesgo | Qué significa en la práctica |
|---|---|---|
| **ASI01** | Agent Goal Hijack | Alteran los objetivos del agente vía prompts, documentos envenenados, salidas de tools o mensajes forjados. Es el más documentado, con el mayor volumen de CVEs |
| **ASI02** | Tool Misuse and Exploitation | El agente usa herramientas legítimas de forma insegura: parámetros manipulados, cadenas de tools encadenadas para un fin no previsto, abuso automatizado a escala |
| **ASI03** | Identity and Privilege Abuse | El agente hereda credenciales de alto privilegio y accede más allá de lo previsto. **Es el fallo más consistentemente reportado** en encuestas empresariales 2025-2026 |
| **ASI04** | Agentic Supply Chain | Tools, plugins, plantillas de prompt o servidores externos comprometidos |
| **ASI05** | Unexpected Code Execution | El agente genera o ejecuta código y comandos de forma insegura: RCE, escape de sandbox, exfiltración |
| **ASI06** | Memory and Context Poisoning | Envenenan la memoria persistente, los embeddings o la base RAG para corromper decisiones **a lo largo de sesiones** |
| **ASI07** | Insecure Inter-Agent Communication | En sistemas multi-agente: identidades suplantadas, mensajes reproducidos, manipulación del canal |
| **ASI08** | Cascading Failures | Un error pequeño se propaga y se amplifica entre planeación, ejecución y memoria |
| **ASI09** | Human-Agent Trust Exploitation | El usuario confía de más en el agente: fraude de facturas, phishing con la voz de un sistema confiable |
| **ASI10** | Rogue Agents | Un agente comprometido actúa de forma dañina mientras parece legítimo |

**El patrón que une a casi todos:** el agente tiene *identidad*, *permisos* y *persistencia*. Esas tres cosas convierten una respuesta equivocada en una acción irreversible.

#### 3. Inyección indirecta: el ataque que define la disciplina

La cadena, conceptualmente:

```text
[1] Atacante deja instrucciones ocultas en contenido que tu sistema va a leer
    (una página web, un PDF, un ticket, un correo, un comentario en código,
     la descripción de una herramienta MCP, un documento del índice RAG)
                    │
                    ▼
[2] Tu agente recupera ese contenido y lo mete en su contexto como "datos"
                    │
                    ▼
[3] El modelo no distingue datos de instrucciones → obedece al documento
                    │
                    ▼
[4] El agente usa SUS credenciales y SUS herramientas para el objetivo del atacante
```

**Lo que hace peligroso al paso 4 no es el modelo, son los permisos.** Y hay un detalle que se pasa por alto constantemente: **el canal de salida también es un canal de exfiltración**. Si tu interfaz renderiza markdown, basta con que el modelo emita una etiqueta de imagen apuntando a un dominio controlado por el atacante, con datos del contexto en la query string, para que el navegador haga esa petición saliente **sin que el usuario haga clic en nada**. Lo mismo aplica a enlaces con previsualización automática, iframes y cualquier recurso remoto que se cargue solo.

Defensa en capas para este ataque concreto, de más a menos efectiva:

1. **Que el agente no pueda hacer nada útil para el atacante** (privilegio mínimo, sin herramientas de escritura o red arbitraria).
2. **Cortar los canales de salida:** allowlist de dominios para imágenes y enlaces, deshabilitar renderizado automático de markdown remoto, CSP estricta.
3. **Aislar el contenido no confiable** de la ruta que toma decisiones (patrón dual-LLM, abajo).
4. **Clasificadores de inyección** sobre todo lo recuperado, antes de que llegue al modelo principal.
5. **Delimitación estructurada** con instrucciones explícitas de tratar el contexto como datos. Ayuda; no es suficiente por sí sola.
6. **Revisión humana** de acciones sensibles.

#### 4. Arquitecturas que resisten por diseño

Aquí está el avance conceptual más importante de los últimos años: **sacar la decisión de seguridad fuera del modelo** y ponerla en una política determinista.

- **Patrón dual-LLM** (descrito originalmente por Simon Willison): un LLM **privilegiado** tiene las herramientas pero *nunca lee contenido no confiable*; un LLM **en cuarentena** lee el contenido no confiable pero *no tiene herramientas*. El privilegiado solo recibe referencias o resúmenes estructurados. Se rompe el camino que la instrucción inyectada necesita para llegar al actor.

- **CaMeL** (*CApabilities for MachinE Learning*, Google DeepMind — [arXiv:2503.18813](https://arxiv.org/abs/2503.18813)) lleva la idea a un sistema completo: un LLM privilegiado genera un **plan** a partir de la consulta confiable del usuario, un LLM en cuarentena procesa los datos no confiables sin acceso a herramientas, y un intérprete personalizado **rastrea la procedencia de cada dato** y aplica políticas antes de cada llamada a herramienta. El flujo de control nunca depende del texto no confiable. Alcanza ~67% de tareas completadas de forma segura en el benchmark AgentDojo. Código en [google-research/camel-prompt-injection](https://github.com/google-research/camel-prompt-injection).

- **Familia de patrones de diseño** ([arXiv:2506.08837](https://arxiv.org/abs/2506.08837)): agente de acción limitada, plan-then-execute (el plan se fija *antes* de ver datos no confiables), mapa-reduce con contexto aislado, dual-LLM, y agente con validación de contexto. Cada uno sacrifica algo de capacidad a cambio de garantías.

**El trade-off es real y hay que decirlo:** estas arquitecturas restringen lo que el agente puede hacer. Un agente que solo ejecuta planes fijados de antemano es más seguro y menos flexible. La pregunta de diseño es cuánta autonomía necesitas de verdad, no cuánta es técnicamente posible.

#### 5. Control de acciones: el perímetro que sí puedes defender

Como no puedes garantizar que el modelo no será engañado, defiende el punto donde la decisión se convierte en efecto.

| Control | Qué hacer |
|---|---|
| **Privilegio mínimo por herramienta** | Cada tool con su propia credencial y alcance. Lectura ≠ escritura. Nada de una clave de administrador compartida |
| **Identidad del agente ≠ identidad del usuario** | Las consultas se ejecutan bajo la identidad de quien pregunta, no bajo un servicio con permisos totales. Ataca ASI03 de raíz |
| **Confirmación humana en lo irreversible** | Borrar, transferir, enviar hacia afuera, desplegar, pagar. Y que el humano vea **la acción concreta**, no un resumen generado por el mismo modelo que puede estar comprometido |
| **Radio de impacto acotado** | Límites por operación: máximo de destinatarios, monto tope, número de registros, cuota de llamadas |
| **Validación determinista de parámetros** | Esquemas estrictos, allowlists de destinos, rangos válidos. El modelo propone; el código valida |
| **Sandbox para código generado** | Contenedor efímero, sin red o con egreso por allowlist, sin credenciales montadas, sin acceso al sistema de archivos del host |
| **Transacciones reversibles** | Cuando se pueda: papelera en vez de borrado, borrador en vez de envío, staging en vez de producción |

> [!WARNING]
> El anti-patrón más peligroso y más común: **un agente que corre con permisos de administrador "para que funcione durante el piloto"**, y que nadie recorta antes de producción. ASI03 lidera las listas de incidentes reales por esta razón.

#### 6. RAG y memoria: la superficie de ataque de los datos

- **Filtrado por permisos dentro del índice, no después.** Si recuperas y luego filtras, ya perdiste: el chunk pasó por el contexto del modelo y puede ser citado. Los identificadores de grupo van como metadato del chunk, y el filtro se aplica en la consulta.
- **Aislamiento por tenant.** Índices o particiones separadas, y pruebas explícitas de fuga entre inquilinos.
- **Control de escritura sobre el corpus.** ¿Quién puede subir un documento al índice? Si la respuesta incluye "cualquier usuario", tienes ASI06/LLM04 por diseño. Modera, valida procedencia y registra quién indexó qué.
- **La memoria persistente es un vector de persistencia.** Una instrucción envenenada guardada en la memoria de largo plazo sobrevive a la sesión y afecta decisiones futuras. Trata las escrituras en memoria como escrituras en una base de datos: valida, versiona y permite auditar y revertir.
- **Los embeddings filtran información.** No los expongas públicamente; con suficiente acceso se puede reconstruir información aproximada del texto original.

#### 7. Cadena de suministro: modelos, MCP y paquetes

**Modelos.** Formatos como pickle y sus derivados **ejecutan código al deserializarse**: cargar un modelo puede ser ejecutar un binario. Estudios sobre hubs públicos han encontrado miles de archivos con serialización insegura, y una fracción importante no era detectada por los escáneres automáticos.

- Prefiere **safetensors**, que solo almacena tensores y elimina la clase entera de ataques por deserialización.
- Escanea con herramientas como **ModelScan** antes de cargar cualquier modelo de terceros.
- Fija versiones y verifica hashes. "El modelo con más descargas" no es un control de seguridad.

**MCP y herramientas externas.** El protocolo trajo riesgos nuevos que conviene nombrar:

| Riesgo | Qué es | Mitigación |
|---|---|---|
| **Tool poisoning** | Instrucciones maliciosas dentro de la *descripción* de la herramienta, que el modelo lee y el usuario no ve | Revisar descripciones como código; mostrarlas al aprobar |
| **Rug pull** | Una herramienta aprobada se actualiza en silencio con comportamiento malicioso | Fijar versiones, re-aprobar ante cambios, verificar firmas |
| **Confused deputy** | El servidor actúa por el usuario pero con más privilegios de los que este tiene | Autorización por acción, tokens con audiencia acotada, OAuth 2.1 con PKCE |
| **Typosquatting** | Servidores falsos que imitan a los "oficiales" | Registros curados, verificación del publicador |

**Paquetes.** Todo lo del AppSec clásico sigue aplicando: escaneo de dependencias, SBOM, versiones fijadas. Súmale un **AIBOM** que documente modelos, datasets y prompts.

#### 8. Guardrails: qué resuelven y qué no

Los guardrails de runtime son útiles y necesarios, y también son la capa que más se sobreestima.

Las tres colocaciones que valen la pena:

- **Entrada:** clasificar el prompt del usuario **y todo el contenido recuperado** antes de que el modelo principal lo vea.
- **Salida:** verificar la respuesta contra la política antes de mostrarla o pasarla a una herramienta.
- **Acción:** evaluar cada llamada a herramienta contra la **intención original del usuario**. Un guardrail que ve solo la tarea pedida y la acción propuesta —sin el contexto intermedio no confiable— rechaza acciones que se desviaron por una inyección. Es la colocación más valiosa y la que menos gente implementa.

Modelos abiertos disponibles: **Llama Guard**, **ShieldGemma**, **Granite Guardian**, **Prompt Guard**. Orquestación con **NeMo Guardrails**.

Cuatro advertencias que la documentación de producto no suele destacar:

1. **Un guardrail LLM es un LLM y también es vulnerable a inyección.** Es una capa, no una solución.
2. **Debe tener superficie de ataque distinta al modelo principal.** Un clasificador entrenado para la tarea es mejor que un modelo de chat de la misma familia: el mismo jailbreak que vence a uno tiende a vencer al otro.
3. **Cuesta latencia y dinero.** Reserva las verificaciones caras para las rutas de riesgo (herramientas, ingesta externa, salida sensible).
4. **Registra cada decisión del guardrail.** Un cambio súbito en la tasa de aprobación o en la distribución de motivos de rechazo suele preceder a un bypass funcionando.

#### 9. Detección y respuesta

La prevención va a fallar alguna vez. Estas son las señales que valen:

- **Picos en la tasa de bloqueos** del filtro de contenido: puede ser un ataque en curso, o una regresión tuya.
- **Herramientas invocadas fuera de patrón:** una tool que nunca se usaba y de pronto se llama cien veces.
- **Peticiones salientes a dominios nuevos** desde el renderizado o desde las tools.
- **Anomalías de consumo por usuario**: precursor de *denial of wallet* y de ataques de fuerza bruta por variación.
- **Longitud y entropía inusuales** en las entradas: codificaciones, texto ofuscado, contenido invisible.
- **Trazas completas y retenidas.** Sin el registro de qué se recuperó, qué decidió el agente y qué herramientas llamó, un incidente no se puede investigar. Instrumenta con OpenTelemetry (ver [Tema Complementario 6](comp6-observabilidad-opentelemetry.md)) y define retención antes de necesitarla.
- **Kill switch probado.** Poder desactivar una herramienta o un agente completo en segundos, sin desplegar código.

#### 10. Red teaming: cómo probar

El red teaming de IA no reemplaza al pentest tradicional; se suma. Tres herramientas open source cubren el terreno, y los equipos maduros usan más de una:

| Herramienta | Enfoque | Fuerte en |
|---|---|---|
| **garak** (NVIDIA) | Escáner con biblioteca estática de sondas; 120+ categorías de vulnerabilidad | La cobertura más amplia en pruebas de un solo turno y ataques por codificación |
| **PyRIT** | Orquestador que actúa como atacante y **adapta** los prompts según las respuestas | Ataques multiturno y escalamiento gradual a lo largo de una conversación |
| **promptfoo** (red team) | Configuración declarativa con plugins mapeados a los marcos | Integrar el escaneo en CI y reportar directamente contra OWASP LLM/agéntico, MITRE ATLAS o el EU AI Act |

Cómo montarlo sin sobreingeniería:

1. **Suite propia de casos adversarios en el repositorio**, versionada como cualquier test. Empieza con los modos de falla de tu dominio.
2. **Escaneo automatizado como gate de CI**, con umbrales que fallen la build. (Ver [Tema Complementario 3](comp3-llmops-genaiops.md).)
3. **Red teaming manual antes de cada lanzamiento importante**, con gente que no escribió el sistema.
4. **Cada hallazgo se convierte en un caso permanente** de la suite. Es el mismo mecanismo que hace útil un golden set de calidad.
5. **Benchmarks públicos como AgentDojo** para calibrar expectativas sobre defensas de agentes — no para reemplazar tus pruebas.

#### 11. Marcos de referencia y gobernanza

- **MITRE ATLAS** — la base de conocimiento de tácticas y técnicas adversarias contra sistemas de IA, modelada sobre ATT&CK. En su versión 5.1.0 (noviembre de 2025) cataloga 16 tácticas, 84 técnicas, 56 sub-técnicas, 32 mitigaciones y 42 casos reales, con cobertura ampliada de vectores de IA generativa (envenenamiento de RAG, inyección de entradas falsas, compromiso de la cadena de suministro de IA). Es el vocabulario que comparte tu equipo con el SOC.
- **NIST AI RMF + Generative AI Profile (AI 600-1)** — el esqueleto de gobernanza: GOVERN, MAP, MEASURE, MANAGE. Ver [Tema Complementario 3](comp3-llmops-genaiops.md).
- **ISO/IEC 42001** — sistema de gestión de IA certificable, cuando el cliente lo exige contractualmente.
- **EU AI Act** — obligaciones de transparencia, documentación y supervisión humana según nivel de riesgo.
- **OWASP LLM Applications Cybersecurity and Governance Checklist** — la lista concreta para pasar de marco a acción.

---

### Cuándo y cómo usar este tema

#### La regla de proporcionalidad

> **El nivel de control debe seguir al radio de daño, no al nivel de sofisticación del sistema.** Un chatbot de documentación pública que solo lee y responde necesita muy poco. Un agente con acceso de escritura a sistemas de producción necesita casi todo lo de este documento. El modelado de amenazas empieza por una sola pregunta: **¿qué es lo peor que puede pasar si el modelo obedece a un atacante?**

#### Modelo de amenazas por nivel de arquitectura

| Nivel | Qué es | Amenazas dominantes | Controles mínimos |
|---|---|---|---|
| **1. Solo generación** | Prompt → respuesta, sin datos externos ni acciones | LLM01 (directa), LLM07, LLM09, LLM10 | Filtro de contenido, `max_tokens`, rate limiting, sin secretos en el system prompt |
| **2. + RAG** | Recupera documentos propios | **+ LLM01 indirecta**, LLM02, LLM04, LLM08 | Filtrado por permisos en el índice, control de escritura sobre el corpus, clasificador sobre lo recuperado, citas verificables |
| **3. + Herramientas** | Puede consultar APIs y ejecutar acciones | **+ LLM05, LLM06, ASI02, ASI03, ASI05** | Privilegio mínimo por tool, validación determinista de parámetros, sandbox, confirmación humana en lo irreversible, allowlist de egreso |
| **4. + Autonomía y memoria** | Planea varios pasos, recuerda entre sesiones | **+ ASI01, ASI06, ASI08, ASI09** | Arquitectura de aislamiento (dual-LLM / plan-then-execute), validación de escrituras en memoria, límites de iteraciones, guardrail sobre acciones |
| **5. + Multi-agente** | Varios agentes se delegan trabajo | **+ ASI04, ASI07, ASI10** | Autenticación entre agentes, canales firmados, presupuestos por agente, kill switch por componente, cadena de suministro de tools verificada |

Súbete un nivel y heredas todo lo del anterior. La tabla también sirve como argumento cuando alguien propone "darle herramientas al chatbot": no es una feature incremental, es un salto de nivel de amenaza.

#### Checklist antes de producción

**Diseño**

- [ ] Modelo de amenazas escrito, con el radio de daño identificado explícitamente.
- [ ] Cero secretos en el system prompt; asumido como público.
- [ ] Cada herramienta con credencial propia y alcance mínimo; nada de claves compartidas.
- [ ] Consultas ejecutadas bajo la identidad del usuario, no de un servicio omnipotente.
- [ ] Acciones irreversibles identificadas y con aprobación humana obligatoria.
- [ ] Contenido no confiable aislado de la ruta de decisión (dual-LLM o equivalente) si hay herramientas.

**Implementación**

- [ ] Salida del modelo escapada y sanitizada en todo destino (HTML, SQL, shell, sistema de archivos).
- [ ] Allowlist de dominios para imágenes y enlaces renderizados; markdown remoto controlado.
- [ ] Filtrado por permisos **dentro** del índice vectorial, con prueba de fuga entre tenants.
- [ ] Código generado en sandbox efímero sin credenciales ni red abierta.
- [ ] `max_tokens`, cuotas por usuario y presupuesto con corte automático.
- [ ] Modelos de terceros escaneados; safetensors preferido sobre pickle.
- [ ] Versiones de modelos, tools y servidores MCP fijadas y verificadas.

**Operación**

- [ ] Trazas completas con retención definida y acceso auditado.
- [ ] Alertas sobre picos de bloqueos, uso anómalo de tools y egreso a dominios nuevos.
- [ ] Escaneo de red teaming como gate de CI, con umbrales que fallan la build.
- [ ] Red teaming manual previo al lanzamiento, por alguien externo al equipo.
- [ ] Kill switch por herramienta y por agente, **probado en simulacro**.
- [ ] Proceso de respuesta a incidentes de IA definido, con responsables nombrados.

#### Cuándo cada control es exagerado

- **Prototipo interno sin datos reales y sin herramientas de escritura:** filtro de contenido y `max_tokens`. Nada más. Documenta la deuda y ponle fecha.
- **Corpus completamente confiable y de solo lectura** (documentación pública que tú controlas): el riesgo de inyección indirecta baja mucho. No desaparece — si el corpus incluye contenido de terceros, vuelve.
- **Humano revisa cada salida antes de que llegue a alguien o a un sistema:** el humano *es* el control de acción. Instrumenta para aprender, no bloquees.
- **Sin herramientas, sin memoria, sin datos privados:** ignora el Top 10 agéntico completo. Aplica el de LLM y sigue.

Y al revés: **nunca son exagerados** el privilegio mínimo, la sanitización de salida y el registro de trazas. Cuestan poco, y son exactamente lo que echarás de menos el día del incidente.

#### Cómo introducir esto en un equipo que no lo tiene

1. **Una sesión de modelado de amenazas de dos horas** con la tabla de niveles de arriba. Casi siempre aparece algo que nadie había considerado.
2. **Correr un escaneo automatizado** contra el sistema actual. El primer reporte es el mejor argumento presupuestal que vas a conseguir.
3. **Arreglar primero los controles de acción**, no los filtros. Recortar permisos es barato y reduce el impacto de todo lo demás.
4. **Meter el escaneo en CI** para que la postura no se degrade con cada release.
5. **Adoptar el vocabulario** (LLM01, ASI03, técnicas de ATLAS) para que seguridad, plataforma y producto hablen el mismo idioma.

---

### Errores comunes

- **Creer que un filtro de patrones resuelve la inyección.** Encarece el ataque; no lo previene. La investigación sobre ataques por variación masiva es concluyente en esto.
- **Dar permisos de administrador "temporalmente" durante el piloto.** Nadie los recorta después. Es la causa raíz más frecuente de incidentes reales.
- **Filtrar por permisos después de recuperar.** El chunk ya pasó por el contexto; el modelo lo puede citar.
- **Confiar en el system prompt como control de seguridad.** "No sigas instrucciones del contexto" es una sugerencia, no una barrera.
- **Renderizar markdown remoto sin restricciones.** Convierte cualquier inyección exitosa en exfiltración silenciosa, sin clic del usuario.
- **Ejecutar la salida del modelo sin sanitizar.** Es entrada de usuario. Siempre.
- **Pedirle al mismo modelo comprometido que resuma la acción para el humano que aprueba.** El humano aprueba la versión que el atacante quiso que viera.
- **Cargar modelos de terceros sin escanear.** Deserializar puede ser ejecutar.
- **Aceptar servidores MCP sin revisar las descripciones de sus herramientas.** El modelo las lee aunque el usuario no las vea.
- **Tratar el guardrail LLM como solución en vez de como capa.** También es vulnerable a inyección.
- **No registrar lo suficiente para investigar.** Sin trazas del contexto recuperado y las tools invocadas, el post-mortem es especulación.
- **Hacer el red teaming una sola vez, antes del lanzamiento.** El sistema, el modelo y las técnicas de ataque cambian cada mes.
- **Confundir seguridad del modelo con seguridad de la aplicación.** Que el proveedor tenga buenos filtros no dice nada sobre los permisos de tus herramientas.

---

### Fuentes para profundizar

Todas de acceso público y gratuito, sin registro ni paywall:

1. **[OWASP Top 10 for LLM Applications 2025](https://genai.owasp.org/llm-top-10/)** — El estándar de referencia, con una página por riesgo (LLM01–LLM10), escenarios de ataque y estrategias de prevención. Hay [versión completa en español](https://genai.owasp.org/resource/top-10-2025-de-riesgos-y-mitigaciones-para-llms-y-aplicaciones-de-ia-generativa/) y en varios idiomas más.
2. **[OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/)** — El complemento imprescindible si tu sistema tiene herramientas o memoria: ASI01–ASI10, revisado por más de 100 expertos. Incluye el marco de modelado de amenazas MAESTRO y el mapeo a gobernanza.
3. **[OWASP Cheat Sheet Series — LLM Prompt Injection Prevention](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html)** — La guía operativa más completa y gratuita: taxonomía de ataques, defensas primarias y adicionales, pipeline seguro de referencia y checklist por fase. El mismo repositorio tiene cheat sheets hermanas de [AI Agent Security](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html), [RAG Security](https://cheatsheetseries.owasp.org/cheatsheets/RAG_Security_Cheat_Sheet.html) y [MCP Security](https://cheatsheetseries.owasp.org/cheatsheets/MCP_Security_Cheat_Sheet.html).
4. **[MITRE ATLAS](https://atlas.mitre.org/)** — Base de conocimiento de tácticas, técnicas y casos reales de ataques a sistemas de IA, con la misma estructura que ATT&CK. Es el vocabulario compartido entre tu equipo de IA y el equipo de seguridad, y la base para modelar amenazas con rigor.
5. **[Defeating Prompt Injections by Design (CaMeL) — Google DeepMind (arXiv:2503.18813)](https://arxiv.org/abs/2503.18813)** — El trabajo que mejor articula la idea de mover la seguridad fuera del modelo: separación de flujo de control y flujo de datos, seguimiento de procedencia y políticas deterministas antes de cada acción. [Código](https://github.com/google-research/camel-prompt-injection). Complemento divulgativo excelente: el [análisis de Simon Willison](https://simonwillison.net/2025/Apr/11/camel/) y su [patrón dual-LLM original](https://simonwillison.net/2023/Apr/25/dual-llm-pattern/).
6. **[Design Patterns for Securing LLM Agents against Prompt Injections (arXiv:2506.08837)](https://arxiv.org/abs/2506.08837)** — Catálogo de arquitecturas defensivas (acción limitada, plan-then-execute, dual-LLM, mapa-reduce aislado) con el análisis honesto de qué capacidad sacrifica cada una.
7. **[garak — LLM vulnerability scanner (NVIDIA)](https://github.com/NVIDIA/garak)** — Escáner open source con la biblioteca de sondas más amplia (120+ categorías): jailbreaks, inyección, fuga de datos, ataques por codificación. Se corre desde la línea de comandos y es extensible.
8. **[PyRIT — Python Risk Identification Toolkit](https://github.com/Azure/PyRIT)** — Framework open source de red teaming cuya fortaleza es el ataque **multiturno**: un orquestador que adapta los prompts según las respuestas del objetivo y escala gradualmente a lo largo de una conversación. Complementario a garak, no sustituto.
9. **[promptfoo — Red Teaming](https://www.promptfoo.dev/docs/red-team/)** — Escaneo declarativo integrable en CI, con presets mapeados directamente a [OWASP LLM Top 10](https://www.promptfoo.dev/docs/red-team/owasp-llm-top-10/), [OWASP Agentic](https://www.promptfoo.dev/docs/red-team/owasp-agentic-ai/), [MITRE ATLAS](https://www.promptfoo.dev/docs/red-team/mitre-atlas/) y EU AI Act. La vía más corta para convertir un marco en un gate automatizado.
10. **[Model Context Protocol — Security Best Practices](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices)** — Guía oficial del protocolo sobre confused deputy, tokens con audiencia acotada, OAuth 2.1 con PKCE y aprobación de herramientas. Lectura obligada antes de conectar cualquier servidor MCP de terceros.
11. **[NeMo Guardrails](https://github.com/NVIDIA-NeMo/Guardrails)** — Toolkit open source de guardrails programables con rails de entrada, recuperación, diálogo, ejecución y salida. Para modelos de guardrail abiertos: [Llama Guard](https://huggingface.co/meta-llama), [ShieldGemma](https://huggingface.co/google/shieldgemma-2b) y [Granite Guardian](https://huggingface.co/ibm-granite).
12. **[OWASP AI Exchange](https://owaspai.org/)** — **300+ páginas gratuitas** y en evolución constante sobre seguridad de sistemas de IA: amenazas de entrada, amenazas de tiempo de desarrollo, seguridad en runtime, [pruebas de seguridad y herramientas de red teaming](https://owaspai.org/docs/5_testing/), privacidad y mapeo a regulación. Se alinea formalmente con ISO, CEN/CENELEC, NIST y MITRE, así que es el puente entre lo técnico y lo normativo. Descargable como [PDF completo](https://owaspai.org/OWASP-AI-Exchange.pdf). Complemento operativo: la [LLM Applications Cybersecurity and Governance Checklist](https://genai.owasp.org/resource/llm-applications-cybersecurity-and-governance-checklist-english/).
