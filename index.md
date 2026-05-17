# Curso: Inteligencia de Procesos con Celonis — UCLM

<!-- AI_CONTEXT_START
Repositorio de estudio del curso de Inteligencia de Procesos de Negocio (BPM, BPMN, Process Mining y Celonis) impartido en la UCLM (Universidad de Castilla-La Mancha), financiado por NextGenerationEU.
Estructura: 6 bloques temáticos en carpetas numeradas. Cada carpeta contiene PDFs de teoría, vídeos de sesiones grabadas y datos de práctica.
Evaluación pendiente: cuestionario individual "Práctica Individual Celonis - Pizzeria Mamma Mia" (cierra 2026-05-17).
Para analizar datos: ver 04-Inteligencia-Procesos-Celonis/datos-pizza/ (Excel) y 06-Challenge/datos-woodcorp/ (CSV).

RESUMEN POR BLOQUE:

Bloque 01 — Fundamentos de BPM (ponente: Andrea Delgado, 07/04/2026):
Define proceso de negocio como conjunto de actividades coordinadas para alcanzar un objetivo (Davenport 1993, Hammer & Champy 1993, Weske 2007). Componentes: Event, Activity, Decision Point, Outcome (positive/negative), Actor, Object. Introduce el ciclo de vida BPM en cuatro fases: Diseño & Análisis, Configuración, Ejecución, Evaluación. La fase de Evaluación incluye Minería de Procesos. Distingue visión vertical (departamentos) de visión horizontal (flujo completo de proceso). Define BPMS como sistema software guiado por modelos explícitos de proceso (motores: Activiti, jBPM, Camunda, Flowable). Introduce el concepto de modelo de proceso como abstracción de la realidad (AS IS vs. TO BE) y la diferencia entre modelo e instancia.

Bloque 02 — Modelado de Procesos con BPMN (ponente: Félix O. García, 08/04/2026):
Presenta BPMN 2.0 (estándar OMG enero 2014) como notación gráfica para modelar procesos de negocio. Tipos de diagramas: orquestación, colaboración, coreografía, conversación. Objetos de flujo: eventos (inicio, intermedio, fin), actividades (task, subprocess, call activity), nodos de decisión/gateways (XOR, AND, OR, Event-based, Complex). Objetos de conexión: flujo de secuencia, flujo de mensaje, asociación. Swimlanes: pools (participantes) y lanes. Tipos de tareas: Send, Receive, User, Manual, Business Rule, Service, Script. Eventos: Message, Timer, Escalating, Conditional, Link, Error, Cancel, Compensation, Signal, Terminate. Introduce el concepto de Enterprise Engineering y model-driven business. Relaciona BPMN con Process Mining: el modelo BPMN es el TO-BE que se compara con el AS-IS descubierto por minería.

Bloque 03 — Fundamentos de Inteligencia de Procesos (ponente: Ricardo Pérez del Castillo, 20/04/2026):
Define Process Mining como la intersección entre Data Science y Process Science. Distingue proceso de negocio (intangible, AS IS) de modelo de proceso (tangible, TO BE). El flujo clásico es modelo → event log; Process Mining invierte el flujo: event log → modelo. Fuentes de event logs: ERP (SAP, Oracle), CRM, CSV, bases de datos, APIs. Estructura mínima de event log: Case ID, Activity Name, Timestamp. Columnas opcionales: Resource, otros datos. Áreas de Process Mining: Discovery (descubrir el modelo real), Conformance (comparar modelo real vs. ideal), Enhancement (mejorar el modelo). Algoritmos de discovery mencionados: Alpha, Heuristic, Inductive. Notaciones compatibles: BPMN, UML Activity, Petri Nets, EPC, YAWL, CMMN, DCR Graphs. Formatos de event log: XES (estándar académico), OCEL (Object-Centric Event Log). Introduce el concepto de traza (secuencia de eventos de un mismo case) y variante (conjunto de trazas con la misma secuencia de actividades).

Bloque 04 — Inteligencia de Procesos con Celonis (ponente: Eugenio Hernández, sesiones 15/04, 20/04, 22/04/2026):
Sesión 4: Process Discovery y Conformance Checking. Discovery extrae el modelo real del event log. Conformance compara AS-IS vs. TO-BE e identifica desviaciones (qué, dónde, cuán graves, causas). Introduce Variant Explorer (explorador de variantes), Process Adherence Manager (PAM) y las oportunidades de mejora: eventos inesperados, secuencias incorrectas, tiempos excesivos, ratio de automatización. Sesión 5: arquitectura front-end y back-end de Celonis. Back-end: Data Model (tablas Case y Activity unidas por Case ID), transformaciones de datos, conexión a fuentes (SAP, Oracle, CSV). Front-end: Process Explorer, dashboards OLAP, KPIs en PQL (Process Query Language). Requisitos mínimos de datos: Unique Identifier, Activity Name, Timestamp. Desafíos de datos: encontrar, extraer, entender, calidad, escalabilidad. Sesión 6: lanzamiento del challenge Woodcorp. Futuro: AI Agents, Action Flows, Object-Centric Process Mining (OCPM). Celonis es líder en Gartner Magic Quadrant 2025 para Process Mining Platforms. Cuenta académica disponible en signup.celonis.com con paquetes: Pizzeria Mamma Mia, Purchase-to-Pay, Order-to-Cash, Accounts Payable, Accounts Receivable.

Bloque 05 — Aplicación Práctica de Celonis por Inetum (ponente: Marcos Vega-Sanz, 27/04/2026):
Caso real de implantación en administración pública española. Inetum es Partner Platinum de Celonis desde 2020. Casos de uso: (1) selección de procesos a minar mediante algoritmo de idoneidad ponderado (variables: número de expedientes, actividades, tiempo de proceso, tiempo entre trámites, tasa de resolución, variantes, retrabajo); (2) análisis profundo de gestión de ayudas públicas con happy path de 5 pasos y KPIs: número de expedientes, tiempo medio efectivo de concesión, tiempo medio de finalización, tiempo medio de pago, cumplimiento (vs. plazo legal). Herramientas Celonis usadas: Process Explorer (gemelo digital interactivo), Variant Explorer, Case Explorer, OCPM (Object Centric Process Mining), Process Adherence Manager, Action Flows (automatización de notificaciones), Insight Explorer con Process Copilot (IA conversacional). Perfiles de usuario: directivo (KPIs generales) y ejecutivo/operativo (detalle y acción). Debate clave: "No AI without PI" — no automatizar procesos ineficientes (frase de Bill Gates sobre TI magnificando la ineficiencia). Diferencia entre Process Mining y RPA: PM primero diagnostica, RPA automatiza una vez el proceso está saneado.

Bloque 06 — Challenge Woodcorp O2C (sesión seguimiento 06/05/2026, presentaciones 11/05/2026):
Caso práctico con proceso Order-to-Cash (O2C) de Woodcorp Inc., empresa ficticia de fabricación de cajas y palés con 6 fábricas en Europa (Agen, Essen, Aachen/H, Wuppertal, Krefel), facturación ~10.000M EUR/año, 4 partners logísticos (UPS, DHL, FedEx, DB Schenker), mercados Europa y EE.UU. Datos: dos CSV (Case Table + Activity Table) unidos por Case ID. KPIs clave analizados: OTIF (On Time In Full), OTD (On Time Delivery), Order Delivery Cycle Time, throughput time, conformance rate/adherencia al proceso, coste por kilo retrasado (0,75 EUR/kg), penalizaciones totales. Hallazgos comunes: objetivo OTD del 80% no alcanzado (real ~64-65%); ~7.000+ pedidos tardíos; >8.000 variantes (baja estandarización); retrabajo elevado (cambios de cantidad ~58%, cambios de precio ~49%, cambios de fecha ~43%, bloqueos de crédito ~10%); producción iniciada antes de confirmación de venta; happy path con muy baja adherencia. Herramientas usadas: Variant Explorer, Process Explorer, Conformance/Adherence Explorer, KPIs en PQL, gráfico Sankey, Action Flows, Graf de dependencias de KPIs.
AI_CONTEXT_END -->

## Estructura del curso

| # | Bloque | Carpeta |
|---|--------|---------|
| 1 | Fundamentos de BPM | `01-Fundamentos-BPM/` |
| 2 | Modelado de Procesos con BPMN | `02-Modelado-Procesos-BPMN/` |
| 3 | Fundamentos de Inteligencia de Procesos | `03-Fundamentos-Inteligencia-Procesos/` |
| 4 | Inteligencia de Procesos con Celonis | `04-Inteligencia-Procesos-Celonis/` |
| 5 | Aplicación Práctica por Inetum | `05-Aplicacion-Practica-Inetum/` |
| 6 | Challenge final | `06-Challenge/` |

---

## 01 — Fundamentos de BPM

**Ponente:** Andrea Delgado | **Sesión:** 07/04/2026

Conceptos clave: qué es BPM, ciclo de vida de un proceso, mejora continua, notaciones.

### Conceptos y términos clave

- **Proceso de negocio**: conjunto de actividades coordinadas en un entorno organizacional y técnico para alcanzar un objetivo del negocio [Weske, 2007]; también definido como conjunto de tareas para alcanzar una salida del negocio para un cliente particular [Davenport, 1993].
- **Componentes de un proceso**: Event (evento que desencadena o resulta del proceso), Activity (unidad de trabajo), Decision Point (punto de ramificación), Outcome (resultado positivo o negativo), Actor (participante), Object (elemento que interviene).
- **BPM (Business Process Management)**: conjunto de actividades para optimizar o adaptar procesos de negocio; incluye métodos y técnicas para diseñar, ejecutar, controlar y analizar procesos [van der Aalst, 2003].
- **BPMS (Business Process Management System)**: sistema software guiado por representaciones explícitas de procesos para coordinar su ejecución [Weske, 2007]; los BPMS son sistemas "conscientes" de los modelos de proceso.
- **Ciclo de vida BPM** (fases): Diseño & Análisis → Configuración → Ejecución → Evaluación (con Administración & Stakeholders en el centro).
- **Fase Diseño & Análisis**: modelar y validar los procesos (BPMN 2.0, workflow patterns, 7PMG); incluye verificación (detectar deadlocks) y validación (simulación what-if).
- **Fase Evaluación**: incluye Minería de Procesos y medidas de ejecución (BAM — Business Activity Monitoring).
- **Modelo de proceso**: representación de actividades y restricciones de ejecución entre ellas [Weske, 2007]; muestra actores, actividades y secuencias, entradas, salidas y recursos.
- **Instancia de proceso**: ejecución concreta de un modelo (el mismo modelo puede generar múltiples instancias simultáneas).
- **Visión vertical vs. horizontal**: la visión tradicional organiza tareas por departamentos; la visión horizontal de procesos muestra el flujo completo a través de áreas funcionales.
- **Motores BPMN 2.0**: Activiti, jBPM, Camunda, Flowable (estándar BPMN 2.0 desde enero 2011); anteriores: XPDL (Bonita), WS-BPEL (Intalio).
- **Particularidades de los procesos**: grandes y complejos, multi-organizacionales, larga duración (semanas/meses/años), específicos de dominio (salud, banca), manuales o automatizados, difíciles de explicitar.
- **Pregunta fundamental de BPM**: ¿El proceso es este? ¿O es otro? — la necesidad de explicitar y modelar el proceso correctamente.
- **Medidas de ejecución**: métricas recogidas durante la fase de ejecución y analizadas en la fase de evaluación para diagnosticar y mejorar el proceso.

### Recursos
- [Fundamentos de Gestión de Procesos de Negocio (BPM).pdf](01-Fundamentos-BPM/Fundamentos%20de%20Gestión%20de%20Procesos%20de%20Negocio%20(BPM).pdf)
- [Vídeo sesión 07/04](01-Fundamentos-BPM/Int.%20Procesos-20260407_174112-Grabación%20de%20la%20reunión.mp4)

---

## 02 — Modelado de Procesos con BPMN

**Ponente:** Félix O. García | **Sesión:** 08/04/2026

Conceptos clave: elementos BPMN (eventos, tareas, gateways, pools, lanes), flujo de secuencia, flujo de mensaje, subprocesos.

### Conceptos y términos clave

- **BPMN 2.0** (Business Process Model and Notation): estándar OMG (formal desde enero 2014, versión 2.0.2) para modelar procesos de negocio; permite modelado y automatización; dirigido a estrategas, analistas, ingenieros de procesos y desarrolladores.
- **Tipos de diagramas BPMN**: (1) Orquestación/proceso — flujo interno de un proceso; (2) Colaboración — interacción entre dos o más pools; (3) Coreografía — interacción entre participantes con intercambios de mensajes en el centro; (4) Conversación — vista resumida de intercambios de mensajes.
- **Objetos de Flujo**: Eventos (círculo), Actividades (rectángulo redondeado), Nodos de Decisión — Gateways (rombo).
- **Tipos de eventos**: Start, Intermediate, End; subtipos: Standard, Message, Timer, Escalating, Conditional, Link, Error, Cancel, Compensation, Signal, Multiple, Parallel Multiple, Terminate.
- **Tipos de actividades**: Task (unidad de trabajo atómica), Subprocess (proceso embebido), Call Activity (referencia a proceso global), Transaction (conjunto bajo protocolo ACID), Event Subprocess.
- **Tipos de tareas**: Send Task, Receive Task, User Task, Manual Task, Business Rule Task, Service Task, Script Task.
- **Activity Markers**: Sub-Process Marker, Loop Marker, Parallel MI (Multi-Instance), Sequential MI, Ad Hoc Marker, Compensation Marker.
- **Gateways** (nodos de decisión): Exclusive (XOR) — exactamente un camino saliente; Parallel (AND) — todos los caminos simultáneamente; Inclusive (OR) — uno o más caminos; Event-based — seguido por eventos de captura; Complex — mezcla de comportamientos; Exclusive Event-based Instantiate; Parallel Event-based Instantiate.
- **Objetos de Conexión**: Sequence Flow (flujo de secuencia, flecha continua), Message Flow (flujo de mensaje, flecha discontinua con círculo), Association (asociación, línea punteada).
- **Swimlanes**: Pool (contenedor de un participante), Lane (compartimento dentro de un pool que representa un rol o área).
- **Datos en BPMN**: Data Object, Collection Data Object, Data Input, Data Output, Data Association, Data Store.
- **Enterprise Engineering**: aplicar buenas prácticas de ingeniería a la empresa; enfoque model-driven (modelos, automatización TI, Systems Thinking).
- **Dimensiones de rendimiento BPM**: Time, Cost, Quality, Flexibility (diagrama de diamante).
- **Ciclo de vida Dumas et al.** (versión lineal): Identificación → Descubrimiento → Análisis → Rediseño → Implementación → Monitoreo y Control → (vuelve a Descubrimiento).
- **BAM** (Business Activity Monitoring): cuadros de mando para monitorizar el proceso en ejecución.
- **Relación BPMN — Process Mining**: el modelo BPMN representa el TO-BE (proceso deseado) que se compara con el AS-IS descubierto por minería de procesos; BPMN es el input del Conformance Checking.
- **Equivalencia con Petri Nets**: BPMN puede traducirse a Petri Nets para análisis formal (verificación de deadlocks, alcanzabilidad).
- **Estándares OMG relacionados**: CMMN (Case Management), DMN (Decision Model and Notation), BPDM, BPMM, VDML.

### Recursos
- [Modelado de Procesos con BPMN.pdf](02-Modelado-Procesos-BPMN/Modelado%20de%20Procesos%20con%20BPMN.pdf)
- [Póster BPMN (español).pdf](02-Modelado-Procesos-BPMN/BPMN2_0_Poster_ES.pdf)
- [Animaciones elementos BPMN (ZIP)](02-Modelado-Procesos-BPMN/animaciones_wmv.zip)
- [Vídeo sesión 08/04](02-Modelado-Procesos-BPMN/Int.%20Procesos-20260408_170358-Grabación%20de%20la%20reunión.mp4)

### Ejercicio
- [EjercicioBPMN.pdf](02-Modelado-Procesos-BPMN/ejercicio/EjercicioBPMN.pdf)

---

## 03 — Fundamentos de Inteligencia de Procesos

**Ponente:** Ricardo Pérez del Castillo | **Sesión:** 20/04/2026

Conceptos clave: qué es Process Mining, event log, case, activity, timestamp, algoritmos de discovery (Alpha, Heuristic, Inductive).

### Conceptos y términos clave

- **Process Mining**: técnica que se sitúa en la intersección entre Data Science y Process Science; invierte el flujo clásico modelo → log para obtener log → modelo; permite descubrir, monitorizar y mejorar procesos reales a partir de event logs.
- **Flujo clásico vs. Process Mining**: clásico: modelo de proceso → (ejecución) → event log; Process Mining: event log → (discovery) → modelo de proceso.
- **Proceso de negocio (AS IS)**: intangible, representa lo que realmente ocurre, deja evidencias tangibles en los sistemas.
- **Modelo de proceso (TO BE)**: representación abstracta tangible (gráfica u otra), normalmente diseñada como estado deseado.
- **Event Log**: registro de eventos generado por sistemas de información (ERP, CRM, BDD, CSV, APIs); estructura mínima: Case ID + Activity Name + Timestamp.
- **Case (instancia)**: una ejecución concreta del proceso (ej. un pedido, un expediente, un paciente); agrupa múltiples eventos.
- **Activity (actividad)**: acción capturada por un evento dentro de un case.
- **Timestamp**: fecha y hora en que tuvo lugar el evento.
- **Trace (traza)**: secuencia de eventos ordenados por timestamp que pertenecen al mismo case.
- **Variant (variante)**: conjunto de trazas que comparten exactamente la misma secuencia de actividades; permite agrupar comportamientos similares.
- **Resource (recurso)**: usuario, máquina o rol que ejecuta la actividad (columna opcional en el event log).
- **Áreas de Process Mining**:
  - **Discovery**: descubre cómo los procesos son realmente ejecutados; genera un modelo teórico a partir del event log.
  - **Conformance Checking**: compara el proceso AS-IS (observado) con el modelo TO-BE (ideal) para detectar desviaciones.
  - **Enhancement**: mejora el modelo original incorporando información del discovery y el conformance.
- **Algoritmos de discovery**: Alpha Algorithm (primer algoritmo clásico), Heuristic Miner (tolera ruido), Inductive Miner (garantiza soundness).
- **Fuentes típicas de event logs**: bases de datos de hospitales, ERP (SAP, Oracle), CRM, registros de transacciones, middleware IBM, APIs de redes sociales, CSV/Excel.
- **Preguntas típicas de gestión de procesos**: tiempo de rendimiento promedio/mínimo/máximo, caminos que tardan demasiado, personas involucradas, transferencias entre roles, obediencia de reglas.
- **XES** (eXtensible Event Stream): formato estándar XML de event logs para Process Mining (IEEE standard).
- **OCEL** (Object-Centric Event Log): formato extendido que permite que un evento pertenezca a múltiples objetos simultáneamente.
- **Petri Net**: formalismo matemático para modelar concurrencia y sincronización; usado frecuentemente en algoritmos de discovery como representación del modelo descubierto.
- **Notaciones para modelos**: BPMN (más extendida), UML Activity, BPEL, Petri Nets, Flowcharts, EPC, IDEF, YAWL, CMMN, DCR Graphs.
- **Alineación de procesos**: incluso cuando los procesos subyacen en sistemas ERP/CRM no existe siempre una definición clara de los modelos; es necesario descubrirlos.
- **Frase clave del campo**: "La minería de procesos invierte el flujo clásico: del modelo al log, pasamos del log al modelo."

### Recursos
- [Introducción a la Minería de Procesos.pdf](03-Fundamentos-Inteligencia-Procesos/Introducción%20a%20la%20Minería%20de%20Procesos.pdf)
- [Process Mining Handbook.pdf](03-Fundamentos-Inteligencia-Procesos/Process%20Mining%20Handbook.pdf)
- [Vídeo sesión 20/04](03-Fundamentos-Inteligencia-Procesos/Int.%20Procesos-20260420_170516-Grabación%20de%20la%20reunión.mp4)

---

## 04 — Inteligencia de Procesos con Celonis

**Ponente:** Eugenio Hernández | **Sesiones:** 15/04, 20/04, 22/04/2026

Conceptos clave: Process Discovery, Conformance Checking, front-end (Process Explorer, OLAP) y back-end (Data Model, transformaciones), futuro del Process Mining.

### Conceptos y términos clave

**Conceptos generales de Celonis:**
- **Celonis**: plataforma líder de Process Mining e Inteligencia de Procesos; nombrada Leader en Gartner Magic Quadrant 2025 (Process Mining Platforms), con mayor Completeness of Vision y Ability to Execute.
- **Plataforma Celonis** (capas de abajo a arriba): Data Sources (SAP, Oracle, Salesforce, CSV, PDF, email, vídeo) → Data Core / Data Infrastructure → Process Intelligence Graph → Digital Twin con AI → MCP enabled APIs → capas ANALYZE / DESIGN / OPERATE → actores: AI Agents, People, Automations.
- **Licencia académica Celonis**: accesible en signup.celonis.com; incluye paquetes Pizzeria Mamma Mia, Purchase-to-Pay, Order-to-Cash, Accounts Payable, Accounts Receivable.

**Process Discovery (Sesión 4):**
- **Discovery**: técnica que descubre cómo los procesos son realmente ejecutados extrayendo información del event log; genera un modelo teórico a partir de la realidad.
- **Conformance Checking**: compara el proceso AS-IS (observado en el log) con el proceso TO-BE (modelo ideal); determina qué desviaciones existen, dónde ocurren, cuán graves son y sus causas.
- **Enhancement**: mejora del proceso tomando elementos de discovery y conformance.
- **Process Adherence Manager (PAM)**: herramienta dentro de Celonis para comparar datos reales contra un modelo "should-be" e identificar oportunidades de valor.
- **Variant (variante)**: trazas de todos los cases con la misma secuencia de actividades; el Variant Explorer permite explorarlas y filtrarlas.
- **Trace (traza)**: secuencia de eventos ordenados por timestamp pertenecientes al mismo case.
- **Oportunidades de mejora detectables**: eventos inesperados (actividades que aparecen, faltan o se repiten), secuencias incorrectas (orden erróneo), duraciones excesivas entre eventos, ratios de automatización mejorables, KPIs específicos (ej. ESG Score).
- **Ejemplo Purchase-to-Pay**: actividad "Change Price" intercalada inesperadamente; "Record Invoice Receipt" en posición incorrecta; 36 días de espera entre "Create Purchase Order Requisition" y "Create Purchase Order Item"; automatización del 22% en "Create Purchase Order Item" (área de mejora).

**Back-end Celonis (Sesión 5):**
- **Data Model**: modelo de datos en Celonis que une tablas de casos (Case Table) y tablas de eventos (Activity/Event Table) mediante el Case ID.
- **Requisitos mínimos del dato para Process Mining**: Unique Identifier (Case ID), Activity Name, Timestamp.
- **Desafíos con los datos**: encontrar los datos, extraerlos, entender su significado, tratar problemas de calidad, escalabilidad.
- **PQL** (Process Query Language): lenguaje de consulta propio de Celonis para definir KPIs, métricas y transformaciones sobre el Data Model; similar a SQL pero orientado a procesos.
- **Transformaciones de datos**: preprocesamiento necesario antes de cargar datos en Celonis (data engineering); incluye creación de vistas SQL, limpieza y normalización.
- **Conectores Celonis**: conexión directa a SAP, Oracle, Salesforce y otros sistemas empresariales sin necesidad de exportar CSV manualmente.

**Front-end Celonis (Sesión 5):**
- **Process Explorer**: visualización interactiva del flujo real del proceso; muestra frecuencias, tiempos y variantes; "gemelo digital" del proceso.
- **Variant Explorer**: explorador de variantes que permite filtrar, ordenar y analizar las diferentes secuencias de actividades observadas.
- **OLAP (dashboards)**: cuadros de mando analíticos configurables con KPIs definidos en PQL.
- **Case Explorer**: explorador de casos individuales (instancias) con detalle de cada evento.

**Futuro del Process Mining (Sesión 9 / 06/05):**
- **AI Agents**: agentes de IA autónomos integrados en la plataforma Celonis.
- **Action Flows**: automatizaciones que se activan desde Celonis (ej. envío de notificaciones, integración con sistemas externos).
- **Object-Centric Process Mining (OCPM)**: extensión del Process Mining tradicional donde un evento puede pertenecer a múltiples objetos simultáneamente (ej. un expediente relacionado con tramitador, subvención y SAP a la vez); supera la limitación del análisis case-centric.
- **"No AI without PI"**: eslogan de Celonis — no tiene sentido implementar IA sin primero conocer y sanear los procesos.
- **Digital Twin (gemelo digital)**: representación virtual interactiva del proceso real que permite visualizar en tiempo real cómo fluyen los casos.

**KPIs y métricas relevantes del bloque 04:**
- Throughput time (tiempo de ciclo): tiempo total desde el inicio hasta el fin de un case.
- Automation rate (ratio de automatización): porcentaje de ejecuciones de una actividad realizadas sin intervención humana.
- Conformance rate / adherencia: porcentaje de cases que siguen el proceso ideal (happy path).
- Número de variantes: indica el nivel de estandarización del proceso.

### Recursos teóricos
- [UCLM Clase 15 Abril (Sesion 4).pdf](04-Inteligencia-Procesos-Celonis/UCLM%20Clase%2015%20Abril%20(Sesion%204).pdf)
- [UCLM Clase 20 Abril (Sesion 5).pdf](04-Inteligencia-Procesos-Celonis/UCLM%20Clase%2020%20Abril%20(Sesion%205).pdf)
- [UCLM Clase 22 Abril (Sesión 6).pdf](04-Inteligencia-Procesos-Celonis/UCLM%20Clase%2022%20Abril%20(Sesión%206).pdf)

### Datos de práctica — Pizzeria

<!-- AI_CONTEXT: Datos de ejemplo para aprender a construir un Data Model en Celonis. Tres tablas: Customer Info (dimensión cliente), Case 123 (tabla de casos/pedidos), Event (tabla de eventos con timestamps). Relacionar por Case ID. -->

| Fichero | Tipo | Descripción |
|---------|------|-------------|
| [8c Pizza_Customer Info.xlsx](04-Inteligencia-Procesos-Celonis/datos-pizza/8c%20Pizza_Customer%20Info.xlsx) | Dimensión | Datos de clientes |
| [8c Pizza_Case 123.xlsx](04-Inteligencia-Procesos-Celonis/datos-pizza/8c%20Pizza_Case%20123.xlsx) | Casos | Tabla de pedidos (cases) |
| [8c Pizza_Event.xlsx](04-Inteligencia-Procesos-Celonis/datos-pizza/8c%20Pizza_Event.xlsx) | Eventos | Event log con actividades y timestamps |

---

## 05 — Aplicación Práctica de Celonis por Inetum

**Ponente:** Marcos Vega-Sanz (Inetum) | **Sesión:** 27/04/2026

Caso real de implantación de Celonis en la administración pública.

### Conceptos y términos clave

**Contexto e implantación:**
- **Inetum**: consultora tecnológica (~8.500 trabajadores en España), Partner Platinum de Celonis desde 2020; aporta conocimiento funcional, visión del proceso y acompañamiento al cliente de principio a fin.
- **Rol del partner**: selección de casos de uso, diseño de soluciones, implantación, propuestas de mejora y seguimiento de la mejora continua; el partner conoce la idiosincrasia del cliente.
- **Prueba de concepto (PoC)**: primer acercamiento al cliente con datos reales para demostrar el valor del Process Mining antes de un proyecto completo.
- **Mejora continua**: Celonis no solo muestra ineficiencias — también propone mejoras, las implementa y hace seguimiento de su impacto (ciclo Discover → Analyze → Improve → Monitor).

**Caso de uso 1 — Selección de procesos en administración pública:**
- **Tramitador de administración pública**: sistema que gestiona expedientes administrativos (ej. 244 órganos, 619 procedimientos, 352.000 expedientes en un caso real).
- **Algoritmo de idoneidad**: puntuación compuesta para seleccionar qué proceso minar primero; variables ponderadas: número de expedientes (30%), tiempo de proceso (20%), tiempo medio entre trámites, expedientes resueltos, número de variantes, retrabajo, última actividad registrada.
- **Salud del procedimiento**: indicador que refleja la tasa de saturación (capacidad de tramitar expedientes); un proceso en riesgo no puede hacer frente a un aumento brusco de expedientes.
- **Tasa de saturación**: ratio entre expedientes que entran y capacidad de tramitación; cuando la entrada supera la capacidad el proceso entra en riesgo.
- **KPIs del caso de ayudas (ej.)**: 947 expedientes, 244 días de tiempo medio de proceso, 28% de retrabajo, 79% de resoluciones telemáticas.

**Caso de uso 2 — Análisis profundo de gestión de ayudas públicas:**
- **Happy path (camino feliz)**: secuencia ideal y mínima de actividades del proceso; en este caso: presentación de solicitud → revisión → subsanación (si procede) → evaluación → pago/concesión.
- **KPIs directivos**: número de expedientes totales, tiempo medio efectivo de concesión, tiempo medio de finalización, tiempo medio de pago, cumplimiento (vs. plazo legal).
- **Tiempo medio efectivo vs. tiempo medio de finalización**: el efectivo incluye expedientes en curso (que generan días adicionales); el de finalización solo incluye los cerrados.
- **Tiempo medio de pago**: desde la resolución hasta el abono al beneficiario; especialmente relevante en administración pública.
- **Cumplimiento**: porcentaje de expedientes resueltos dentro del plazo establecido por ley.
- **Análisis de documentación**: detección de documentación errónea, faltante o duplicada; base para notificaciones preventivas al ciudadano.
- **Cuello de botella**: gap de tiempo excesivo entre dos actividades; ejemplo: 121 días entre "pendiente de justificación" y "presentación de la justificación" en 4.224 expedientes.
- **Action Flow**: automatización configurada en Celonis que dispara acciones externas (ej. envío de email recordatorio cada 20 días a ciudadanos con expediente pendiente de justificación).
- **Expedientes vencidos**: solicitudes con más de 120 días sin resolución (ej. 2.595 en el caso real); se priorizan con gestión automática.
- **Solicitudes en riesgo de incumplimiento**: expedientes próximos a superar el plazo legal.

**Herramientas y conceptos de Celonis usados:**
- **Process Explorer / Gemelo digital**: visualización interactiva animada que muestra cómo fluyen los expedientes en tiempo real (las "bolitas" representan casos).
- **OCPM (Object-Centric Process Mining)**: análisis simultáneo del mismo expediente desde múltiples entidades (tramitador, subvenciones, SAP); supera el análisis case-centric tradicional.
- **Variant Explorer**: explorador de variantes del proceso; en el caso real: 3.000-11.000 variantes, con las 10 primeras cubriendo el 39% de los casos.
- **Comparador dimensional**: análisis comparativo entre convocatorias, modalidades, tipos de documento, resultados.
- **Case Explorer**: explorador de expedientes individuales con trazabilidad completa.
- **Insight Explorer + Process Copilot**: interfaz de IA conversacional (tipo copilot) que permite preguntar en lenguaje natural sobre los datos del proceso minado.
- **Perfiles de usuario**: directivo (KPIs globales, visión general) y ejecutivo/operativo (detalle, filtros, acción).
- **Análisis de tramitadores**: KPIs de rendimiento por usuario (expedientes/día, complejidad); algoritmos de balanceo de carga de trabajo.

**Debates y reflexiones clave:**
- **"No AI without PI"**: no tiene sentido implementar IA sin conocer primero los procesos; el contexto interno de los datos de proceso es indispensable para que la IA sea precisa.
- **Process Mining vs. RPA**: RPA automatiza; Process Mining diagnostica primero. "No hay que automatizar algo que no funciona, porque simplemente tendríamos algo que no funciona pero que va más rápido" (Bill Gates parafraseado).
- **Calidad y disponibilidad de los datos**: conseguir las 3 columnas esenciales (Case ID, Activity, Timestamp) es una de las tareas más complicadas; requiere data engineering y a veces permisos regulatorios.
- **Conformance rate y Process Adherence Manager**: la idoneidad de un proceso se relaciona con su nivel de adherencia al modelo ideal.

### Recursos
- [Vídeo sesión 27/04](05-Aplicacion-Practica-Inetum/Int.%20Procesos-20260427_170334-Grabación%20de%20la%20reunión.mp4)

---

## 06 — Challenge

**Sesión de seguimiento:** 06/05/2026 | **Presentaciones:** 11/05/2026

Caso práctico con el proceso Order-to-Cash (O2C) de la empresa ficticia Woodcorp.

### Conceptos y términos clave

**Descripción de Woodcorp:**
- Empresa ficticia de fabricación de cajas (crates) y palés; proceso basado en un caso real.
- 6 fábricas en Europa: Agen, Essen, Aachen (H), Wuppertal, Krefel; mercados en Europa y EE.UU.
- Facturación anual aproximada: 10.000 millones EUR.
- 4 partners logísticos: UPS (mayor volumen, ~17.000 pedidos), DHL (~1.200), FedEx (~700), DB Schenker (~16).
- Dataset: ~20.000 cases, 2 años de datos.

**Proceso O2C de Woodcorp:**
- **Order-to-Cash (O2C)**: proceso desde la recepción del pedido hasta el cobro al cliente; incluye: registro de pedido → confirmación de crédito → confirmación de venta → inicio de producción → fin de producción → carga del pedido → envío → entrega → facturación → cobro.
- **Happy path ideal**: secuencia mínima y ordenada de actividades sin retrabajo ni desviaciones.
- **Problema central**: objetivo OTD del 80% no alcanzado; resultado real ~64-65%; costes de penalización ~11,8-15 M EUR; >7.000 pedidos tardíos; >15.000.000 kg entregados fuera de plazo.

**KPIs y métricas del challenge:**

| KPI | Descripción |
|-----|-------------|
| **OTIF** (On Time In Full) | Pedidos entregados a tiempo Y en la cantidad correcta |
| **OTD** (On Time Delivery) | Pedidos entregados dentro de la fecha prometida al cliente |
| **Order Delivery Cycle Time** | Tiempo desde la creación del pedido hasta la entrega |
| **Throughput time** | Tiempo total de ciclo de principio a fin de un case |
| **Conformance rate / adherencia** | Porcentaje de cases que siguen el happy path definido |
| **Coste por kilo retrasado** | 0,75 EUR/kg retrasado (penalización) |
| **Retrabajo** | Actividades repetidas o que ocurren en orden incorrecto |
| **Cambio de cantidad** | Modificación del volumen del pedido (afecta al 58% de los cases) |
| **Cambio de precio** | Modificación del precio (afecta al 49% de los cases; frecuentemente tras bloqueo de crédito) |
| **Cambio de fecha de entrega** | Replanificación de la fecha de entrega (afecta al 43% de los cases) |
| **Bloqueo de crédito** | Actividad inesperada que bloquea el pedido (10% de los cases; genera bucle de retrabajo) |
| **Days to deadline** | Días de diferencia entre la entrega real y la fecha prometida |
| **Gap OTD** | Diferencia entre el OTD objetivo (80%) y el OTD real |

**Hallazgos comunes de los equipos:**
- **Baja estandarización**: ~8.000+ variantes; la variante más frecuente representa solo un 9% de los cases.
- **Producción antes de confirmación de venta**: en el 84%+ de los cases se inicia producción antes del paso correspondiente en el flujo; señal de proceso no controlado.
- **UPS como mayor logístico pero con retrasos**: primer análisis sugería culpa de UPS; análisis más profundo muestra que los retrasos se producen en fábrica (el pedido ya sale tarde al transportista).
- **DB Schenker**: peor rendimiento OTD en términos de retraso medio de transporte; DHL tiene menor OTD pero sus destinos son más lejanos (Australia, EE.UU., Canadá) y sus tiempos de tránsito son mejores que UPS para esas rutas.
- **Fábrica Essen**: mayor volumen; fábricas Agen y Essen con mayor número de pedidos fuera de plazo (>3.000 cada una).
- **Wuppertal**: mejor rendimiento OTD entre las fábricas (~88% entregas a tiempo).
- **Cliente Sphizer**: mayor volumen de pedidos; OTIF muy bajo (por debajo de la media); 100% de pedidos con replanificación; tiempo medio de entrega 80 días; precio medio 417 EUR vs. media de 600 EUR.
- **Pérdida invisible**: retrasos internos en fabricación que no se perciben en el OTD porque los plazos de entrega acordados son amplios.
- **Estacionalidad**: agosto presenta más entregas tardías; mayo 2019 fue el mes con mayor volumen de pedidos (1.180 pedidos).
- **Problema de datos maestros**: pedidos registrados de forma incompleta desde el inicio; posiblemente datos maestros incompletos o ausentes.

**Herramientas Celonis usadas en el challenge:**
- **Variant Explorer**: exploración y filtrado de las >8.000 variantes.
- **Process Explorer**: visualización del flujo real con frecuencias y tiempos; identificación de cuellos de botella.
- **Conformance / Adherence Explorer (PAM)**: definición del happy path y cálculo de adherencia; Celonis genera un draft del modelo que el usuario ajusta.
- **KPIs en PQL**: definición de OTIF, OTD, Order Delivery Cycle Time, throughput time, penalizaciones, ingresos por segmento.
- **Gráfico Sankey**: visualización de flujos entre fábricas, logísticos, clientes y mercados de destino.
- **Action Flows**: propuesta de alertas automáticas (ej. notificación cuando cliente tarda en pagar, recordatorios de facturación).
- **Graf de dependencias de KPIs**: herramienta de Celonis que muestra visualmente las dependencias entre KPIs y las vistas que los utilizan; útil para trazabilidad y mantenimiento.
- **Case Explorer**: exploración de pedidos individuales con trazabilidad completa.

**Propuestas de mejora identificadas por los equipos:**
- Abrir almacén externo en EE.UU. para cliente principal (Sphizer).
- Establecer contratos SLA (Service Level Agreement) con bonus por cumplimiento de OTIF.
- Implementar lista de proveedores/clientes confiables para agilizar confirmación de crédito.
- Aplicar alertas de Action Flow para confirmaciones de pago pendientes.
- Crear sistema de control de cambios (cantidad, precio, fecha) para evitar replanificaciones incontroladas.
- Optimizar asignación de pedidos entre transportistas (más a FedEx, menos a DHL).
- Reingeniería del proceso: nuevo tramitador/sistema que refleje el orden correcto de actividades.

### Recursos
- [Vídeo sesión seguimiento 06/05](06-Challenge/Int.%20Procesos-20260506_170422-Grabación%20de%20la%20reunión.mp4)

### Datos — Woodcorp O2C

<!-- AI_CONTEXT: Proceso Order-to-Cash de Woodcorp. Dos tablas CSV. Case Table contiene los atributos de cada pedido (case): tipo de producto (crate/palet), fábrica, mercado (retail, construcción, transporte, otros), país de destino, precio unitario, fecha de compromiso de entrega, etc. Activity Table contiene el event log con las actividades ejecutadas por case y sus timestamps. Unir por la columna de Case ID para construir el Data Model en Celonis. -->

| Fichero | Tipo | Descripción |
|---------|------|-------------|
| [Woodcorp O2C Case Table.csv](06-Challenge/datos-woodcorp/Woodcorp%20O2C%20Case%20Table.csv) | Casos | Atributos de cada pedido (tipo producto, fábrica, mercado, país, precios, fechas) |
| [Woodcorp O2C Activity table.csv](06-Challenge/datos-woodcorp/Woodcorp%20O2C%20Activity%20table.csv) | Eventos | Event log del proceso O2C con todas las actividades y timestamps |

### Evaluacion individual — Pizzeria Mamma Mia

> **Cierre: 2026-05-17 23:59**
> Cuestionario individual en el campus (alternativa al challenge grupal). Usa los datos de pizza del bloque 04.

---

## Glosario rapido

| Termino | Definicion |
|---------|------------|
| BPM | Business Process Management — disciplina y conjunto de métodos para diseñar, ejecutar, controlar y mejorar procesos de negocio |
| BPMN | Business Process Model and Notation — notación gráfica estándar OMG (v2.0.2) para modelar procesos; permite modelado y automatización |
| BPMS | Business Process Management System — sistema software guiado por modelos explícitos de proceso; incluye motor de ejecución |
| Process Mining | Técnica para descubrir, monitorizar y mejorar procesos reales a partir de event logs; intersección entre Data Science y Process Science |
| Event Log | Registro de eventos con mínimo tres columnas: Case ID, Activity Name, Timestamp; input principal del Process Mining |
| Case | Instancia de un proceso (ej. un pedido, un expediente); agrupa múltiples eventos con el mismo Case ID |
| Activity | Acción o paso del proceso capturada como evento en el event log |
| Timestamp | Fecha y hora en que ocurrió un evento; necesario para ordenar la traza y calcular tiempos |
| Trace | Secuencia de eventos ordenados por timestamp pertenecientes al mismo case |
| Variant | Conjunto de trazas con idéntica secuencia de actividades; el Variant Explorer de Celonis las muestra ordenadas por frecuencia |
| Happy Path | Secuencia ideal y mínima de actividades de un proceso sin desviaciones ni retrabajo |
| Discovery | Área de Process Mining que genera un modelo de proceso a partir del event log (algoritmos: Alpha, Heuristic, Inductive) |
| Conformance | Área de Process Mining que compara el modelo AS-IS (real) con el modelo TO-BE (ideal) para detectar y cuantificar desviaciones |
| Conformance Rate | Porcentaje de cases que se adhieren al proceso ideal; también llamado adherencia o Process Adherence |
| Enhancement | Área de Process Mining que mejora el modelo original incorporando datos de tiempos, recursos y desviaciones |
| AS IS | Estado actual y real del proceso tal y como se ejecuta en la organización |
| TO BE | Estado futuro o deseado del proceso; el modelo ideal o diseñado |
| Throughput Time | Tiempo total de ciclo de un case de principio a fin; indicador clave de eficiencia del proceso |
| Retrabajo | Actividades que se repiten o que ocurren en orden incorrecto; señal de proceso no estandarizado |
| Cuello de botella | Punto del proceso donde los casos se acumulan o donde el tiempo de espera es desproporcionado |
| O2C | Order-to-Cash — proceso desde la recepción del pedido hasta el cobro al cliente |
| P2P | Purchase-to-Pay — proceso desde la solicitud de compra hasta el pago al proveedor |
| OTIF | On Time In Full — KPI que mide si el pedido se entregó a tiempo Y en la cantidad correcta |
| OTD | On Time Delivery — KPI que mide si el pedido fue entregado dentro de la fecha prometida |
| Order Delivery Cycle Time | Tiempo desde la creación del pedido hasta su entrega al cliente |
| PQL | Process Query Language — lenguaje de consulta propio de Celonis para definir KPIs y métricas sobre el Data Model |
| Data Model | Modelo de datos en Celonis que une la Case Table y la Activity Table mediante el Case ID |
| Process Explorer | Vista principal de Celonis que muestra el flujo real del proceso con frecuencias y tiempos; también llamado gemelo digital |
| Variant Explorer | Vista de Celonis que lista y permite filtrar todas las variantes del proceso por frecuencia |
| Case Explorer | Vista de Celonis que muestra el detalle de cada case individual (expediente, pedido) |
| PAM | Process Adherence Manager — herramienta de Celonis para comparar el proceso real con el modelo ideal y cuantificar la adherencia |
| Action Flow | Automatización en Celonis que dispara acciones externas (emails, integraciones) basadas en condiciones del proceso |
| OCPM | Object-Centric Process Mining — extensión del Process Mining donde un evento puede pertenecer a múltiples objetos simultáneamente |
| XES | eXtensible Event Stream — formato estándar XML de event logs para Process Mining (IEEE standard) |
| OCEL | Object-Centric Event Log — formato de event log para OCPM donde cada evento se vincula a múltiples tipos de objeto |
| DFG | Directly-Follows Graph — grafo donde los nodos son actividades y los arcos representan relaciones de "ocurre directamente después de"; base de muchas visualizaciones de Process Mining |
| Petri Net | Formalismo matemático para modelar concurrencia y sincronización; usado como representación en algoritmos de discovery |
| XOR Gateway | Gateway exclusivo BPMN — solo un camino saliente se activa |
| AND Gateway | Gateway paralelo BPMN — todos los caminos salientes se activan simultáneamente |
| OR Gateway | Gateway inclusivo BPMN — uno o más caminos salientes se activan |
| Pool | Contenedor BPMN que representa un participante (organización o rol principal) en el proceso |
| Lane | Compartimento dentro de un pool BPMN que representa un rol, área o departamento |
| Swimlane | Término genérico para pools y lanes en BPMN |
| EPC | Event-driven Process Chain — notación alternativa a BPMN usada en industria (manufactura, logística) |
| Celonis | Plataforma líder de Process Mining e Inteligencia de Procesos; líder en Gartner Magic Quadrant 2025 |
| Gemelo digital | Representación virtual interactiva del proceso real en Celonis (Process Explorer animado) |
| Idoneidad | Puntuación compuesta (Inetum) para seleccionar qué proceso minar primero; pondera expedientes, tiempos, variantes, retrabajo |
| Tasa de saturación | Ratio entre expedientes entrantes y capacidad de tramitación; indica si un proceso puede hacer frente a picos de demanda |
| Process Copilot | Interfaz de IA conversacional (LLM) en Celonis que permite preguntar en lenguaje natural sobre los datos del proceso |
| RPA | Robotic Process Automation — automatización de tareas repetitivas mediante robots software; complementario (no sustituto) del Process Mining |
| Bloqueo de crédito | Actividad inesperada en O2C que bloquea el pedido hasta verificar la solvencia del cliente; genera retrabajo |
| Sankey | Tipo de gráfico que muestra flujos y magnitudes entre categorías; disponible en Celonis para visualizar relaciones entre fábricas, logísticos y clientes |
| Graf de KPIs | Herramienta de Celonis que visualiza las dependencias entre KPIs definidos en PQL y las vistas que los utilizan |
| SLA | Service Level Agreement — acuerdo de nivel de servicio que define objetivos (ej. OTIF del 80%) con penalizaciones o bonificaciones |
| Data Engineering | Trabajo previo al Process Mining: extracción, limpieza, transformación y carga de los datos de evento en el formato correcto |
