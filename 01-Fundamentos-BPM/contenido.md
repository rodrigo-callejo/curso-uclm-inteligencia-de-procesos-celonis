# Bloque 01 — Fundamentos de BPM
<!-- Contenido extraído automáticamente de los PDFs de esta carpeta para uso de agentes de AI -->

## Fundamentos de Gestión de Procesos de Negocio (BPM)

**CURSO 2026**
Universidad de Castilla – La Mancha / Celonis
Grupo COAL, InCo, FING, UdelaR

---

### Temario

**Introducción a BPM**

- Definiciones
- Ciclo de vida
  - Fase Análisis & Diseño
    - Modelado, lenguajes, ejemplos
  - Fase Configuración
    - plataformas BPMS, desarrollo, ejemplos
  - Fase Ejecución
    - Tareas de usuarios y automáticas, ejemplos
  - Fase Evaluación
    - Minería de procesos, medidas de ejecución, ejemplos

---

### Introducción a BPM — Definiciones

#### Qué es un proceso de negocio

- un conjunto de tareas relacionadas realizadas para alcanzar una salida del negocio definida para un cliente o mercado particular [Davenport, 1993]
- una colección de actividades que toma uno o más tipos de entrada y crea una salida que es de valor para el cliente [Hammer & Champy, 1993]
- un conjunto de actividades realizadas en coordinación en un entorno organizacional y técnico, para alcanzar un objetivo del negocio [Weske, 2007]

#### Componentes de un proceso de negocio

(Dumas et.al, 2018)

Un proceso de negocio (Business Process) está compuesto por los siguientes elementos relacionados entre sí:

- **Event** (Evento): ocurrencias que desencadenan o resultan del proceso (cero, uno o muchos).
- **Activity** (Actividad): unidades de trabajo dentro del proceso (cero, uno o muchos).
- **Decision Point** (Punto de Decisión): puntos donde el flujo puede ramificarse.
- **Outcome** (Resultado): lo que entrega el proceso (uno o muchos). Se subdivide en:
  - **Positive Outcome** (Resultado Positivo)
  - **Negative Outcome** (Resultado Negativo)
  - El resultado da valor a uno o muchos **Customer** (Clientes).
- **Actor**: participante que interviene en el proceso (cero, uno o muchos).
- **Object** (Objeto): elemento que interviene en el proceso (cero, uno o muchos).

Leyenda del diagrama:
- Diamante = consists of (está compuesto de)
- Flecha cerrada = is a (es un)
- * = zero, one or many (cero, uno o muchos)
- 1..* = one or many (uno o muchos)

#### Particularidades de los procesos de negocio

- Grandes y complejos
- Involucran varias secciones o áreas de una organización y/o de varias organizaciones distintas
- Larga duración
  - Una ejecución puede durar semanas, meses, años
- Específicos de cada dominio
  - Salud, Bancarios, etc.
- Manuales o automatizados (soporte parcial o total)
- Difíciles de explicitar (implícitos en sistemas)

#### Visión vertical tradicional vs. Visión horizontal procesos

La visión tradicional organiza las tareas por departamentos (columnas funcionales: Solicitud Préstamo, Verificación Préstamo, Registro Clientes, Confirmación Clientes), mientras que la visión horizontal de procesos muestra el flujo completo de actividades a través de esas áreas.

Ejemplo: el proceso de solicitud de préstamo involucra:
1. Ingresar solicitud de préstamo (formulario con campos: Cliente, Monto, Cuenta — botones Aceptar/Cancelar)
2. Verificar solicitud de préstamo (formulario con campos: Cliente, Monto, Antecedentes, Aprobar SI/NO — botones Aceptar/Cancelar)

Preguntas clave que plantea la visión de procesos:
- ¿Qué sección hace qué tarea?
- ¿Qué requisitos tienen?

La visión horizontal permite modelar quién hace qué, distinguiendo entre participantes:
- Cliente
- Banco (con sub-áreas como Aprobación De créditos, Atención al Cliente)

Interrogante fundamental: ¿El proceso es este? ¿O este? ¿O es otro? → La necesidad de explicitar y modelar el proceso correctamente.

#### Qué es la Gestión de PNs (Procesos de Negocio)

- Conjunto de actividades que realizan las organizaciones para optimizar o adaptar sus PNs a las nuevas necesidades organizacionales [BPMI, 2005]
- Incluye conceptos, métodos y técnicas para soportar el diseño, administración, configuración, ejecución y análisis de los PNs en las organizaciones [Weske, 2007]
- Soporte para PNs utilizando métodos, técnicas y software para diseñar, ejecutar, controlar y analizar procesos operacionales involucrando humanos, organizaciones, aplicaciones, documentos y otras fuentes de información [van der Aalst, 2003]

#### Qué es un Sistema BPM (BPMS)

- Sistema de software genérico guiado por representaciones explícitas de procesos para coordinar la ejecución de procesos de negocio [Weske, 2007]
- Sistema de software genérico guiado por diseños explícitos de procesos para ejecutar y gestionar procesos de negocio operacionales [van der Aalst, 2003]

**Corolario:** los BPMS son sistemas "conscientes" de los PNs (modelos) los cuales guían su ejecución (pueden ser analizados, mejorados, etc.) → soportan el Ciclo de vida de los PN.

#### Características de un BPMS

- Un BPMS integra diversas tecnologías y herramientas para soportar la visión horizontal por PNs.
- Tiene que incluir un motor de procesos.
- Hasta hace una década existían dos plataformas tecnológicas principales para ejecución de PN:
  - Workflows (estándar XPDL, ej. Bonita, Enhydra shark ..)
  - Servicios Web (estándar WS-BPEL, ej. Intalio, jBPM …)
- Con la liberación del estándar BPMN 2.0 (enero 2011) de modelado de PN se incluye también ejecución:
  - Motores BPMN 2.0 (estándar BPMN 2.0, ej. Activiti, jBPM, Camunda, Flowable, etc)

---

### Introducción a BPM — Ciclo de vida de los PNs

(Weske, 2007) / (Delgado et al, 2011-13)

El ciclo de vida de los procesos de negocio comprende las siguientes fases interrelacionadas:

- **Diseño & Análisis**
  - Elegir medidas de ejecución
  - Diagnosticar PNs
  - Definir mejoras
  - Formular mejoras
  - Evaluar esfuerzo de mejora
- **Configuración**
  - Implementar recolección de medidas de ejecución
- **Ejecución**
  - Recolectar medidas de ejecución
- **Evaluación**
  - Analizar resultados de medición de la ejecución
- **Administración & Stakeholders** (centro del ciclo, presente en todas las fases)

---

### Fase Diseño & Análisis

**Objetivo:** modelar y validar los procesos de negocio en la organización.

**Tareas principales:**
- Analizar los procesos de negocio y su entorno organizacional y tecnológico.
- Representarlos en modelos de PNs con notación adecuada (BPMN 2.0) y buenas prácticas (workflow patterns, 7PMG).
- Verificar y validar los modelos especificados (ej. Simulación de escenarios what-if).

**Artefactos de la fase:**
- Entrada: herramientas de modelado de PNs.
- Salida: Modelo de PN.
- Actividades: Modelado de PNs → Modelo de PN → Medidas de diseño / Validación y Verificación.
- A partir del modelo se generan instancias (Instancia PN 1, Instancia PN 2, Instancia PN n) mediante Validación y Simulación.

---

### Introducción a BPM — Modelado de PNs

#### El modelo como abstracción de la realidad

(van der Aalst, 200X)

- El proceso operacional ocurre en la realidad.
- Un Sistema de Información soporta/refleja ese proceso.
- El Modelo es la abstracción de la realidad: una representación conceptual del proceso operacional.

#### Modelo de proceso

- Representación de un conjunto de actividades y las restricciones de ejecución entre ellas [Weske, 2007].
- Muestran:
  - Actores involucrados en el proceso (roles, áreas)
  - Actividades operativas distinguibles y su secuencia
  - Entradas, salidas, recursos, eventos ..

Ejemplo: Proceso de hacer pan

| Carril | Actividades |
|--------|-------------|
| Panadero | Mezclar ingredientes → amasar → hornear |
| (entrada) | Harina |
| (salida) | Pan |

#### Modelo vs. Instancias

El mismo **MODELO** puede generar múltiples **INSTANCIAS** (Simulación & Ejecución):

- **Hacer pan Instancia 1** — Panadero: Pedro, 5 kgs. de Harina
  - Mezclar ingredientes: Lunes 31/10/11 05:00 AM
  - amasar: Lunes 31/10/11 06:00 AM
  - hornear: Lunes 31/10/11 06:30 AM
  - Resultado: 30 flautas

- **Hacer pan Instancia 2** — Panadero: Juan, 5 kgs. de Harina
  - Mezclar ingredientes: Lunes 31/10/11 05:30 AM
  - amasar: Lunes 31/10/11 06:00 AM
  - hornear: Lunes 31/10/11 06:30
  - Resultado: 25 flautas

#### Lenguajes de modelado de PNs

- Existen varios lenguajes de modelado de PNs.
- Provienen de distintas áreas (ej. BPMN vs. UML).
- Existen traducciones de una a otra (ej. BPMN a XPDL, Petri nets, BPEL, etc).
- Todos definen en general elementos principales para especificar modelos de PNs.
- Pero no todas permiten expresar todos los tipos de modelados (ej. comparación contra patrones de procesos).
- Contraste de características entre lenguajes de modelado: elementos, facilidad de uso, expresividad, utilización.

#### Tabla comparativa de lenguajes de modelado (algunos)

| Notación | Elementos bifurcación | Semántica definida | Ejecutable | Simulable | Área del Negocio |
|----------|-----------------------|--------------------|------------|-----------|------------------|
| Petri Nets (CPN) | NO | SI | SI | SI | NO ? |
| YAWL | SI | SI | SI | SI | SI ? |
| EPC | SI | NO | NO | SI | SI ? |
| UML AD | SI | NO | NO | NO | NO ? |
| **BPMN2** | **SI** | **SI** | **SI** | **SI** | **SI** |

#### BPMN 2.0 — Business Process Model and Notation

(http://bpmb.de/poster — Traducido por Ildefonso Montero, Luciano García-Bañuelos, Marlon Dumas)

**Actividades:**
- **Tarea**: Una Tarea es una unidad de trabajo, el trabajo a realizar. Cuando aparece con el símbolo [+], de forma lógica. Cuando aparece con el símbolo indica un Subproceso, una actividad que puede ser refinada.
- **Transacción**: Una Transacción es un conjunto de actividades relacionadas lógicamente, adhiriéndose a un protocolo transaccional particular.
- **Subproceso de Evento**: Un Subproceso de Evento se sitúa en el interior de otro (sub)proceso. Está activo en la ocurrencia del evento de inicio especificado y mientras el proceso que lo contiene permanezca activo. El subproceso de evento puede interrumpir o no el proceso que lo contiene.
- **Actividad de Llamada**: Una Actividad de Llamada es una referencia a un Subproceso o Tarea definido de forma global que se reutiliza en el proceso actual.

**Marcador de Actividad:** Los marcadores especifican el comportamiento particular de las actividades durante su ejecución:
- [+] Subproceso
- Ciclo
- III Instancias Múltiples en Paralelo
- Instancias Múltiples en Secuencia
- ~ Ad Hoc
- Compensación

**Tipos de Tarea:** Los tipos especifican la naturaleza de la tarea que se desea llevar a cabo:
- Envío
- Recepción
- Tarea de Usuario
- Tarea Manual
- Regla de Negocio
- Invocación de Servicio
- Ejecución de Script

**Flujo de Secuencia / Flujo por Defecto / Flujo Condicional:**
- **Flujo de Secuencia**: define el orden de ejecución entre dos actividades.
- **Flujo por Defecto**: camino a seguir si las condiciones de las alternativas evalúan a falso.
- **Flujo Condicional**: tiene una condición asociada que permite decidir si el camino será activado o no.

**Compuertas:**
- **Exclusiva**: En un punto de bifurcación, selecciona exactamente un flujo de secuencia de entre las alternativas existentes. En un punto de convergencia, la compuerta espera a que un flujo incidente complete para activar el flujo saliente.
- **Basada en Eventos**: Esta compuerta siempre será seguida por eventos o tareas de recepción, y sólo activará un flujo saliente dependiendo del evento que ocurra en primer lugar.
- **Paralela**: En un punto de bifurcación, todos los caminos salientes son activados simultáneamente. En un punto de convergencia, la compuerta espera a que todos los flujos incidentes completen antes de activar el flujo saliente.
- **Inclusiva**: En un punto de bifurcación, al menos un flujo es activado. En un punto de convergencia, espera a todos los flujos que fueron activados para activar el saliente.
- **Compleja**: Comportamiento complejo de convergencia/bifurcación no capturado por el resto de compuertas.
- **Exclusiva Basada en Eventos (generadora de Instancias)**: En la ocurrencia de uno de los eventos subsecuentes se crea una nueva instancia del proceso.
- **Paralela Basada en Eventos (generadora de Instancias)**: En la ocurrencia de todos los eventos subsecuentes se crea una nueva instancia del proceso.

**Conversaciones:**
- **Comunicación**: Una Comunicación define un conjunto de mensajes intercambiados, relacionados entre sí, de forma lógica. Cuando aparece con el símbolo [+] indica una Sub-Conversación, un elemento compuesto de conversaciones.
- **Conector de Conversación**: conecta Comunicaciones y Participantes.
- **Conector de Conversación Bifurcado**: conecta Comunicaciones y múltiples Participantes.

**Coreografías:**
- **Tarea de Coreografía**: Una Tarea de Coreografía representa una Interacción (Intercambio de mensajes) entre dos participantes.
- El Indicador de Múltiples Participantes indica un conjunto de participantes del mismo tipo.
- Una Subproceso de Coreografía contiene una coreografía refinada en múltiples interacciones.

**Eventos:**

*Simples*: Eventos sin especificar; indican puntos de inicio, de fin y situaciones intermedias.

*Mensaje*: Recepción y envío de mensajes.

*Temporal*: Puntos en el tiempo, lapsos, límites (timeouts). Pueden ser eventos únicos o cíclicos.

*Escalable*: Cambio a un nivel más alto de responsabilidad.

*Condicional*: Reacción a cambios en las condiciones de negocio o integración de reglas de negocio.

*Enlace*: Conectores fuera de página. Los conectores de enlace son equivalentes a un flujo de secuencia.

*Error*: Captura y lanzamiento de errores conocidos con nombre.

*Cancelación*: Reacción a la cancelación de una transacción / Solicitud de cancelación.

*Compensación*: Manejo / Solicitud de compensación.

*Señal*: Intercambio de señales entre procesos. Una señal puede ser capturada varias veces.

*Múltiple*: Captura una de las definiciones de eventos. Lanza todos los eventos definidos.

*Paralela Múltiple*: Captura todos los eventos de un conjunto de eventos en paralelo.

*Terminación*: Terminación inmediata del proceso.

**Contenedores:**
- Los Contenedores y los Compartimentos representan a las entidades responsables de las actividades en un proceso (p.e. una organización, un rol o un sistema). Los Compartimentos, actividades pueden añadirse en contenedores y compartimentos.
- El Flujo de Mensajes simboliza la información que fluye a través de las organizaciones. Este flujo puede conectarse con la combinación de compartimentos, actividades o eventos de mensaje.
- El orden de intercambio de mensajes puede ser especificado mediante la combinación de flujo de mensaje y de secuencia.

**Datos:**
- **Dato de Entrada o Input**: es una entrada externa a todo el proceso. Puede ser leído por una actividad.
- **Dato de Salida u Output**: es una variable disponible como resultado del proceso.
- **Dato de Tipo Objeto**: representa información que fluye a través del proceso tales como documentos, correos electrónicos o cartas.
- **Una Colección de Objetos de Datos**: representa una colección de información, p.e. una lista de artículos.
- **Un Almacén**: es un lugar donde el proceso puede leer o escribir datos, p.e. una base de datos. La información en un almacén persiste más allá de la vida de la instancia del proceso.
- **Un Mensaje**: es utilizado para representar el contenido de una comunicación entre dos participantes.

#### Ejemplo Camunda Modeler

Camunda Modeler es una herramienta de modelado BPMN 2.0 que permite:
- Crear diagramas de proceso con elementos como tareas de usuario (USER TASK), compuertas exclusivas, compuertas paralelas, compuertas basadas en eventos, tareas de servicio, tareas de regla de negocio, etc.
- Configurar propiedades de cada elemento: nombre, ID, documentación, asignación de usuario (Assignee, Candidate groups, Candidate users, Due date).
- Visualizar múltiples procesos en pestañas simultáneas.

Ejemplo de proceso modelado: solicitud de préstamo en el Banco, con actividades como "Ingresar solicitud", "Chequear crédito", "Evaluar solicitud", "Evaluar por Gerente", "Enviar mail solicitud denegada", "Procesar solicitud".

---

### Fase Configuración (desarrollo)

**Objetivo:** implementar, testear y desplegar los PNs en la organización.

**Tareas principales:**
- Seleccionar plataforma, tecnologías y lenguajes de implementación (ej. BPMS para BPMN2) (ambiente desarrollo).
- Implementar PNs y software (servicios), reglas de negocio, formularios de usuario, integración, automatización, etc.
- Realizar testing y despliegue del sistema en la organización para su operación (capacitación, migración de datos, etc).

**Artefactos de la fase:**
- Implementación e Integración de sistemas y servicios a invocar.
- Testing del sistema.
- Entrenamiento, implantación piloto.

Ejemplo de proceso de gestión de pedidos con integración de sistemas:
- Store Order → Check Inventory → [paralelo] Prepare Shipment + Handle Shipment / Prepare Invoice + Send Invoice → Archive
- Sistemas involucrados: Inventory Management System, Office Application, Order Management System, Archiving System.

#### Automatización con RPA e IA Agéntica

En los últimos años se ha agregado automatización con **Robotic Process Automation (RPA)** (Enríquez et al, 2020):
- Tareas repetitivas son automatizadas por bots integrados al proceso, por ej. lectura de datos y llenado de formularios.
- Con plataformas dedicadas a este tipo de workflows automáticos ej. UIPath, Automate Anywhere, Power Automate, etc.

Recientemente se ha incrementado esta automatización con **IA Agéntica (Agentic AI o agentes)** (Dumas, 2026):
- Tareas automatizadas con mayor inteligencia, interactuando con Modelos de Lenguaje de Gran Tamaño (Large Language Models (LLMs)).
- BPMS han incorporado (ej. Camunda) y plataformas de RPA también e incluyendo soporte a BPMN y modelado completo de procesos.

#### Ejemplo Activiti Kickstart app (formularios)

La plataforma Activiti ofrece una aplicación de diseño de formularios (Kickstart app) con los siguientes tipos de campos:
- Text
- Multiline text
- Number
- Checkbox
- Date
- Dropdown
- Radio buttons
- People
- Group of people
- Upload
- Expression

Ejemplo: formulario "ingresarSolicitud" (Versión 1), con pestañas Design y Outcomes.

#### Evaluación de BPMS y RPA

Un aspecto clave para evaluar BPMS y RPA es:
- Definir claramente las características específicas que interesa que cada componente brinde.
- Establecer una forma general "normalizada" de evaluación que permita comparar evaluaciones.
- Contar con una forma de selección de herramientas y características adecuadas a la organización.
- Para distintas organizaciones la mejor herramienta podrá ser distinta según sus necesidades.

**Metodologías COAL de evaluación BPMS (desde 2010) y RPA (adaptación 2025)**

#### Características clave asociadas a componentes

| Módulo | Categoría | #CD | Características de ejemplo |
|--------|-----------|-----|---------------------------|
| Técnico | Tecnología, Arquitectura e Interoperabilidad | 15 | - Arquitectura del BPMS; - Integración con redes sociales |
| Técnico | Diseño y modelado de Procesos | 12 | - Tipo de modelador; - Versionado de Modelos de Procesos; - Trabajo colaborativo sobre Procesos; - Notación gráfica compatible con BPMN 2.0 |
| Técnico | Gestión de formularios | 9 | - Formularios dinámicos; - Soporte a dispositivos móviles |
| Técnico | Motor de workflow | 24 | - Soporte a patrones de procesos; - Agenda configurable de todo el sistema; - Relacionamiento entre tareas y documentos; - Definición de reglas de negocio |

---

### Fase Ejecución

**Objetivo:** ejecutar los PNs y registrar datos asociados a la ejecución.

**Tareas principales:**
- Ejecutar los PNs según el modelo de PN definido y las restricciones, reglas de negocio, etc. asociadas.
- Registrar datos de la ejecución en logs de ejecución:
  - Ej. secuencia de ejecución de actividades, tiempos asociados, recursos involucrados, datos manejados, etc.
- Monitorear la ejecución de los PNs, generalmente con un componente de Business Activity Monitoring (BAM).

**Artefactos de la fase:**
- Múltiples instancias de proceso ejecutándose en paralelo (Instancia PN 1, Instancia PN 2, Instancia PN 3).
- Monitorización de la ejecución (BAM).

#### Ejemplo Activiti Task app

La Activiti Task app permite a los usuarios ver y completar sus tareas asignadas:
- Lista de tareas con filtros.
- Vista de tarea: "ingresar solicitud" — Assignee: Kermit The frog — Due: No due date — Part of process: SolicitarPrestamo2 — April 17th 2018.
- Formulario de tarea con campos: Nombre, Email, Ingresos, Monto Requerido.
- Botón "Complete" para completar la tarea.

#### Ejemplo Camunda dashboard operativo

El dashboard operativo de Camunda (Operate) muestra:
- Filtros por nombre de proceso, Process ID, versión, Flow Node, estado de instancias (Running Instances: Active, Incidents; Finished Instances: Completed, Canceled).
- Visualización del diagrama del proceso con indicador de instancias activas en cada nodo.
- Tabla de Process Instances con columnas: Name, Process Instance Key, Version, Start Date, End Date, Parent Process Instance Key, Operations.
- Ejemplo: Process 1, instancias activas con fechas de inicio 2026-04-07 08:31:36, 08:30:58, 08:30:53.

#### Trazas de ejecución

Ejemplo: proceso de hacer pizza

Modelo:
- start → buy ingredients (bi) → create base (cb) → [paralelo] add cheese (ac) + add tomato (at) + add salami (as) → [join] → bake in oven (bo) → eat pizza (ep) → clean kitchen (ck) → end

Posibles trazas de ejecución: 3! (factorial de 3, dado el orden variable de las actividades paralelas)

Registro de tareas, variables, datos (objetos), recursos, timestamps (inicio, fin), etc.

Ejemplo de dos trazas distintas (por el orden de las actividades paralelas):
- Traza 1: bi → cb → as → ac → at → bo → ep → ck
- Traza 2: bi → cb → at → ac → as → bo → ep → ck

(Process Mining manifesto, 2022) / (Weber, 2022)

---

### Fase Evaluación

**Objetivo:** evaluar la ejecución de los PNs para mejorar los modelos y la implementación.

**Tareas principales:**
- Procesar los logs de ejecución de PN y proveer información.
- Evaluar la ejecución real de PNs con técnicas de Business Intelligence (BI):
  - Medidas de tiempos de ejecución, recursos utilizados, costos, pacientes atendidos etc. (Key Performance Indicators, KPI).
  - Descubrir modelos, compararlos con ejecución, extenderlos con datos reales (Process Mining, Minería de procesos).

**Artefactos de la fase:**
- Log de Eventos (tabla con Case ID, Task Name, Event Type, Resource, Date y más columnas).
- Datos en la BD (Data About Historical Activities → Data About Activities).
- Business Intelligence (BI) – OLAP.
- Business Intelligence (BI) – Process Mining (modelo descubierto).

Ejemplo de Log de Eventos:

| Case ID | Task Name | Event Type | Resource | Date | Hora |
|---------|-----------|------------|----------|------|------|
| 1 | File Fine | Completed | Anne | 20-07-2004 | … |
| 2 | File Fine | Completed | Anne | 20-07-2004 | … |
| 1 | Send Bill | Completed | system | 20-07-2004 | … |
| 2 | Send Bill | Completed | system | 20-07-2004 | 15:07:00 |
| 3 | File Fine | Completed | Anne | 21-07-2004 | 10:00:00 |
| 3 | Send Bill | Completed | system | 21-07-2004 | 14:00:00 |
| 4 | File Fine | Completed | Anne | 22-07-2004 | 11:00:00 |
| 4 | Send Bill | Completed | system | 22-07-2004 | 11:10:00 |
| 1 | Process Payment | Completed | system | 24-07-2004 | 15:05:00 |
| 1 | Close Case | Completed | system | 24-07-2004 | 15:06:00 |
| 2 | Send Reminder | Completed | Mary | 20-08-2004 | 10:00:00 |
| 3 | Send Reminder | Completed | John | 21-08-2004 | 10:00:00 |
| 2 | Process Payment | Completed | system | 22-08-2004 | 09:05:00 |
| 2 | Close case | Completed | system | 22-08-2004 | 09:06:00 |
| 4 | Send Reminder | Completed | John | 22-08-2004 | 15:10:00 |
| 4 | Send Reminder | Completed | Mary | 22-08-2004 | 17:10:00 |
| 4 | Process Payment | Completed | system | 29-08-2004 | 14:01:00 |
| 4 | Close Case | Completed | system | 29-08-2004 | 17:30:00 |
| 3 | Send Reminder | Completed | John | 21-09-2004 | 10:00:00 |
| 3 | Send Reminder | Completed | John | 21-10-2004 | 10:00:00 |
| 3 | Process Payment | Completed | system | 25-10-2004 | 14:00:00 |
| 3 | Close Case | Completed | system | 25-10-2004 | 14:01:00 |

---

### Introducción a BPM — Minería de PNs

#### Tipos principales de minería de procesos

(van der Aalst, 2007)

Posicionamiento de los tres tipos principales de minería de procesos:

1. **Descubrimiento (discovery)**: a partir del log de eventos → algoritmo de descubrimiento → modelo de proceso.
2. **Conformidad (conformance checking)**: a partir del log de eventos + modelo existente → verificación de conformidad → diagnósticos.
3. **Extensión (enhancement)**: a partir del log de eventos + modelo existente → mejora → nuevo modelo.

Diagrama de posicionamiento:
- El "mundo" (world): business processes, people, machines, components, organizations.
- El sistema de software (software system): supports/controls el mundo; specifies, configures, implements, analyzes.
- El sistema registra eventos (records events, e.g., messages, transactions, etc.) → event logs.
- De los event logs se puede hacer: discovery → (process) model; conformance ← model + logs; enhancement → new model.

#### Tipos de minería (detalle)

(Process Mining manifesto, 2022)

- **Discovery (Descubrimiento)**: event log → discovery → model
- **Conformance checking (Verificación de conformidad)**: event log + model → conformance checking → diagnostics
- **Enhancement (Extensión/Mejora)**: event log + model → enhancement → new model

#### Log de eventos — orientado a casos

Formato tradicional XES.

El log de eventos orientado a casos organiza los eventos por caso (instancia del proceso). Ejemplo del proceso de pizza:

| case | activity | timestamp | resource | customer |
|------|----------|-----------|----------|----------|
| pizza-56 | buy ingredients (bi) | 18:10 | Stefano | Valentina |
| pizza-57 | buy ingredients (bi) | 18:12 | Stefano | Giulia |
| pizza-57 | create base (cb) | 18:16 | Mario | Giulia |
| pizza-56 | create base (cb) | 18:19 | Mario | Valentina |
| pizza-57 | add tomato (at) | 18:21 | Mario | Giulia |
| pizza-57 | add cheese (ac) | 18:27 | Mario | Giulia |
| pizza-56 | add cheese (ac) | 18:34 | Mario | Valentina |
| pizza-56 | add tomato (at) | 18:44 | Mario | Valentina |
| pizza-56 | add salami (as) | 18:45 | Mario | Valentina |
| pizza-56 | bake in oven (bo) | 18:48 | Stefano | Valentina |
| pizza-57 | add salami (as) | 18:50 | Mario | Giulia |
| pizza-56 | eat pizza (ep) | 19:10 | Valentina | Valentina |
| pizza-58 | buy ingredients (bi) | 19:17 | Stefano | Laura |
| pizza-57 | bake in oven (bo) | 19:23 | Stefano | Giulia |
| pizza-57 | eat pizza (ep) | 19:27 | Giulia | Giulia |
| pizza-57 | clean kitchen (ck) | 19:44 | Mario | Giulia |
| pizza-58 | create base (cb) | 19:48 | Mario | Laura |
| pizza-58 | add salami (as) | 19:49 | Mario | Laura |
| pizza-58 | add tomato (at) | 19:55 | Mario | Laura |
| pizza-56 | clean kitchen (ck) | 20:08 | Mario | Valentina |
| pizza-58 | add cheese (ac) | 20:13 | Mario | Laura |
| pizza-58 | bake in oven (bo) | 20:29 | Stefano | Laura |
| pizza-58 | eat pizza (ep) | 20:48 | Laura | Laura |
| pizza-58 | clean kitchen (ck) | 20:51 | Mario | Laura |

Trazas resultantes (por caso):
- **Pizza-56**: bi → cb → ac → at → as → bo → ep → ck
- **Pizza-57**: bi → cb → at → ac → as → bo → ep → ck
- **Pizza-58**: bi → cb → as → at → ac → bo → ep → ck

(Weber, 2022)

#### Log de eventos — centrado en objetos (Object-centric event log)

Se elimina la noción de que un evento corresponde a un único caso. Un evento puede referir a conjuntos de objetos.

Ejemplo:
- 4 tipos de objetos: pizza, recurso, cliente, ubicación.
- Evento "Buy ingredients" refiere a 3 pizzas, un recurso, 3 clientes y una ubicación.

| Activity | Timestamp | Pizza | Resource | Customer | Location |
|----------|-----------|-------|----------|----------|----------|
| buy ingredients (bi) | 18:10 | {pizza-56, pizza-57, pizza-58} | {Stefano} | {Valentina, Giulia, Laura} | {supermarket} |
| create base (cb) | 18:16 | {pizza-57} | {Mario, Stefano} | {Giulia} | {kitchen-1} |
| create base (cb) | 18.19 | {pizza-56} | {Mario, Stefano} | {Valentina} | {kitchen-1} |
| add tomato (at) | 18.21 | {pizza-57} | {Mario} | {Giulia} | {kitchen-1} |
| add cheese (ac) | 18.27 | {pizza-57} | {Mario} | {Giulia} | {kitchen-1} |
| add cheese (ac) | 18.34 | {pizza-56} | {Mario} | {Valentina} | {kitchen-1} |
| add tomato (at) | 18.44 | {pizza-56} | {Mario} | {Valentina} | {kitchen-1} |
| add salami (as) | 18.45 | {pizza-56} | {Mario} | {Valentina} | {kitchen-1} |
| bake in oven (bo) | 18.48 | {pizza-56} | {Stefano} | {Valentina} | {kitchen-1} |
| add salami (as) | 18.50 | {pizza-57} | {Mario} | {Giulia} | {kitchen-1} |
| eat pizza (ep) | 19.10 | {pizza-56} | {Valentina} | {Valentina} | {restaurant} |
| bake in oven (bo) | 19.23 | {pizza-57} | {Stefano} | {Giulia} | {kitchen-1} |
| eat pizza (ep) | 19.27 | {pizza-57} | {Giulia} | {Giulia} | {restaurant} |
| create base (cb) | 19.48 | {pizza-58} | {Mario, Stefano} | {Laura} | {kitchen-2} |
| add salami (as) | 19.49 | {pizza-58} | {Mario} | {Laura} | {kitchen-2} |
| add tomato (at) | 19.55 | {pizza-58} | {Mario} | {Laura} | {kitchen-2} |
| clean kitchen (ck) | 20.08 | ∅ | {Mario} | ∅ | {kitchen-1} |
| add cheese (ac) | 20.13 | {pizza-58} | {Mario} | {Laura} | {kitchen-2} |
| bake in oven (bo) | 20.29 | {pizza-58} | {Stefano} | {Laura} | {kitchen-2} |
| eat pizza (ep) | 20.48 | {pizza-58} | {Laura} | {Laura} | {restaurant} |
| clean kitchen (ck) | 20.51 | ∅ | {Mario} | ∅ | {kitchen-2} |

(Weber, 2022)

#### Log de eventos — centrado en objetos (Flattening)

Formato OCEL, OCED.

Al realizar el "flattening" del log centrado en objetos, se obtienen trazas por cada tipo de objeto:

- **Trace pizza-56**: bi → cb → ac → at → as → bo → ep
- **Trace pizza-57**: bi → cb → at → ac → as → bo → ep
- **Trace restaurant**: ep → ep → ep
- **Trace Stefano**: bi → cb → cb → bo → bo → cb → bo
- **Trace Valentina**: bi → cb → ac → at → as → bo → ep

(Weber, 2022)

#### Descubrimiento de modelos — Direct Follows Graph (DFG)

(Process Mining Handbook, 2022) / (van der Aalst, 2023)

Descubrimiento de modelos direct follows graph (DFG) case y object-centric.

**DFG case-centric** (ejemplo de proceso hospitalario):
- Process Start (1.058) → initial examination (1.058) → checkup (1.058)
- checkup → CT scan (523) / lab tests (1.058) / X-ray (535) / final examination (1.058) → Process End (1.058)
- Con frecuencias: 263/261 (checkup↔CT scan), 545/261, 250/139/260, 384/113/285, 422/252, etc.

**DFG object-centric** (ejemplo de proceso de pedidos con objetos: order, item, package):
- Actividades: co (confirm order), cp (create package), fd (failed delivery), is (item out of stock), pd (package delivered), po (place order), pr (payment reminder), pi (pick item), py (pay order), ri (reorder item), sp (send package).
- Leyenda: arco de flujo de objeto (color indica tipo) con frecuencia; arco normal (cada ocurrencia refiere a exactamente un objeto del tipo correspondiente); arco variable (cada ocurrencia refiere a un número variable de objetos del tipo correspondiente).

#### Calidad de los datos en el log de eventos

Como en todos los proyectos de datos, los datos en el log de eventos pueden tener problemas de calidad:
- ID de casos faltantes
- Timestamps imprecisos
- Eventos faltantes
- Granularidad de eventos
- …..

**"garbage-in garbage-out" !!**
**entra basura sale basura !!**

---

### Introducción a BPM — Análisis de ejecución de PNs

#### Medidas de ejecución

Las medidas de ejecución permiten:
- Vincular PNs identificados con objetivos medibles.
- Cuantificar los beneficios de las mejoras.

Cadena de medición:
- Lo que quiero medir → PN que ocurre en la realidad → Modelo del PN que ocurre en la realidad → Ejecuciones reales del modelo de PN en un motor de Procesos → Lo que mido
- Resultado: Mejora de PNs

#### Key Performance Indicators (KPI)

- Medidas que permiten obtener información de la ejecución del PN, específicas de cada dominio.
- Se definen para cada dominio enfocados en los resultados:
  - Cantidad de productos entregados en tal período.
  - Precio total de productos vendidos.

**Indicadores de gestión generales:**
- Medidas para realizar seguimiento de los PNs aplicables a todos los dominios:
  - Progreso contra el calendario planificado.
  - Duración, Costo, calidad, etc.

#### El "Cuadrante del diablo" (Devil's Quadrant)

(Reijers, 2003)

Medidas según dimensiones del "Cuadrante del diablo (Devil's Quadrant)":
- **Tiempo**
- **Costo**
- **Calidad**
- **Flexibilidad**
- **+ Sostenibilidad** (dimensión reciente, convierte el cuadrante en un pentágono)

Concesiones entre las dimensiones por impacto de cambios en cada una sobre las demás.

#### Ejemplos de medidas por dimensión

**TIEMPO:**
- Duración del PN (throughput time)
- Duración de actividades
- Tiempos de espera y trabajo
- Capacidad del PN
- Cuellos de botella

**COSTO:**
- Costo del PN
- Costo de las actividades
- Costo asociado a RRHH y materiales

**CALIDAD:**
- Detectar retrabajo
- Tipos de finalización del PN
- Ejecuciones exitosas (camino exitoso)

**FLEXIBILIDAD:**
- Tiempos de introducción de cambios
- Modelado de familias de PNs
- Ejecuciones alternativas

---

### Introducción — Bibliografía

**Bibliografía principal:**

- WESKE, M.: BUSINESS PROCESS MANAGEMENT: CONCEPTS, LANGUAGES, ARCHITECTURES, 3RD EDITION, SPRINGER, 2019.

- DUMAS, M., LA ROSA, M., MENDLING, J., REIJERS, H.: FUNDAMENTALS OF BPM, 2ND EDITION, SPRINGER, 2018.

- VAN DER AALST, W.M.P., TER HOFSTEDE, A., WESKE, M., BPM: A SURVEY, INT. CONF- ON BPM (BPM 2003), EINDHOVEN, 2003.

- VAN DER AALST, W.M., PROCESS MINING: DATA SCIENCE IN ACTION. ISBN 978-3-662-49850-7, SPRINGER, 2ND EDITION, 2016.

- VAN DER AALST, W.M.P., REIJERS, H. A., MEDEIROS, BUSINESS PROCESS MINING: AN INDUSTRIAL APPLICATION, INF. SYSTEMS V.32 (5), 2007.

- Mendling, J., Reijers, H.A., Van Der Aalst, W. M. P., Seven process modeling guidelines (7PMG), Inf. and Soft. Tech., Vol 52, Iss 2, 2010.

**Bibliografía complementaria:**

- Process Mining Handbook EDS. Wil M. P. van der Aalst, Josep Carmona, Processing (LNBIP, volume 448), Springer, 2022.

- Barbara Weber, Presentación 1ª Escuela Latinoamericana de Minería de Procesos (LASPM), Nov. 2022, Montevideo, Uruguay. https://www.fing.edu.uy/inco/eventos/bpmuy/2022/index.html

- van der Aalst, W.M.P. (2023). Object-Centric Process Mining: An Introduction. In: Formal Methods for an Informal World. ICTAC 2021. LNCS vol 13490. Springer.

- Calegari, D., Delgado, A., Systematic evaluation of Business Process Management Systems. CLEI Elec. J., VL - 21, IS - 2, 2018.

- Delgado, A., Calegari, D., Milanese, P., Falcon, R., García, E. A Systematic Approach for Evaluating BPM Systems: Case Studies on Open Source and Proprietary Tools, OSS 2015.

- Giaccio, R., Gerolami, E., Calegari, D., and Delgado, A. (2026). Structured evaluation of robotic process automation (rpa) tools. In BPM Workshops. Springer — In press.

- Enríquez, J. G., Jiménez-Ramírez, A., Domínguez-Mayo, F. J., and García-García, J. A. (2020). Robotic process automation: A scientific and industrial systematic mapping study. IEEE Access, 8:39113–39129.

- Dumas, M., Milani, F., and Chapela-Campa, D. (2026). Agentic business process mangement systems. CoRR, abs/2601.18833.

- Reijers, H. A., Design and Control of Workflow Processes BPM for the Service Industry, LNCS, Springer, 2003.

- Mendling, Jan & Reijers, H.A. & Aalst, Wil. (2010). Seven Process Modeling Guidelines (7PMG). Information and Software Technology. 52. 127-136. 10.1016/j.infsof.2009.08.004.

**Recursos web:**
- Workflow patterns: http://www.workflowpatterns.com/
- Camunda Platform: https://camunda.com/platform/
- Activiti BPMS: https://www.activiti.org/
- Logs de eventos XES: www.xes-standard.org
- OCED: https://www.tfpm.org/resources/oced-standard
- OCEL: https://www.ocelstandard.org/

---

## Transcripción del vídeo — Sesión 07/04/2026 (Andrea Delgado)

<!-- Fuente: Int. Procesos.vtt -->

### Introducción y bienvenida

Bueno, vamos a entonces a introducir, como les decía, una visión general de lo que es la gestión por proceso. Empezando por qué es un proceso de negocio. Seguramente todos ustedes lo saben o tienen una idea, o algunos ya trabajan tal vez con procesos. No pudimos tener un tiempo de ida y vuelta en esas cosas, pero es importante ponernos de acuerdo en algunas definiciones, de qué se considera un proceso de negocios.

### Qué es un proceso de negocio

Las definiciones siempre tienen lo más importante en el foco en un conjunto de actividades. Esas actividades están de alguna forma relacionadas y crean valor en coordinación en un entorno organizacional y técnico. Con la realización de ese proceso y de esas actividades, se crea valor y se espera cumplir con algún objetivo del negocio.

Cuando uno describe los componentes de un proceso, lo más importante son los eventos, las actividades y los puntos de decisión. En esos procesos también se manipulan datos y objetos. Participan actores, donde un tipo especial de actor son los clientes, que son en general quienes esperan una salida de ese proceso. Las salidas del proceso pueden ser positivas o negativas.

Un proceso puede ser, por ejemplo: un proceso hospitalario de atención de un paciente, un proceso bancario de solicitar un préstamo, un proceso municipal de solicitar la libreta de conducir. Muchos de estos procesos son procesos administrativos, con sus distintos pasos y sus distintas condiciones.

### Particularidades de los procesos de negocio

Los procesos de negocio en general son grandes y complejos, y atraviesan muchas veces secciones de la organización, incluso de organizaciones distintas cuando hablamos de procesos colaborativos, donde se involucran procesos de distintas organizaciones que se coordinan. En general, estos procesos son de larga duración: no son como ejecutar una pantalla en un sistema, sino que una ejecución de un proceso puede durar días, semanas, meses, años.

Son específicos de cada dominio, y cada dominio va a tener su tipo de proceso. Hay incluso templates —como por ejemplo procesos genéricos definidos para telecomunicaciones, donde hay un estándar de los procesos que se tienen que realizar— y también en salud hay identificación de distintos procesos.

Son muchas veces automatizados, pero también hay organizaciones que hacen parte de las tareas en los procesos de forma manual, con soporte parcial o total de herramientas. Muchas veces son difíciles de explicitar porque han sido implementados, embebidos en los sistemas de software. Siempre hay procesos en las organizaciones, estén explicitados o no. Cuando no están explicitados y son una secuencia de distintas tareas en pantallas de distintos sistemas, justamente toda la parte de control de secuencia de actividades está embebida en el desarrollo de ese sistema y el proceso no es visible.

### La importancia de modelar y explicitar los procesos

Cuando tenemos sistemas con pantallas para solicitar un préstamo —ingresar una solicitud de préstamo y luego verificar o chequear esa solicitud—, claramente hay una secuencia entre estas dos actividades, pero para el sistema son solo pantallas. Los controles van a estar incluidos en habilitar la pantalla de verificar solicitud o pedir el identificador del préstamo. Pero no se sabe qué sección va a hacer esa tarea, ni qué requisitos tienen cada una de esas tareas.

Es importante poder explicitar justamente esos procesos: cuál es la forma que tienen y quién hace qué en ellos. Podríamos modelar que el cliente ingresa la solicitud de préstamo y el banco la verifica, o que es solo el banco el que interactúa con el sistema para ingresar el préstamo. Para eso sirven los modelos de proceso.

### Gestión de Procesos de Negocio (BPM) y los BPMS

La gestión de procesos tiene el foco en los procesos para gestionar las actividades de la organización, de forma de poder optimizar o adaptar sus procesos a nuevas necesidades organizacionales, a nuevos requerimientos que pueden venir tanto de dentro como de fuera de la organización. Incluye conceptos, métodos y técnicas para poder soportar todo el ciclo de vida de los procesos: desde el análisis, la especificación, el diseño, la ejecución, el control y el análisis, que va a ser principalmente el foco de este curso —el análisis de los datos de ejecución de los procesos con minería de procesos.

Un elemento también importante de la gestión por procesos, pero que no necesariamente está en todas las organizaciones, es el Business Process Management System (BPMS). Cuando toda la organización trabaja con foco en procesos, lo que se integra como sistema de soporte es una plataforma BPMS. Es un sistema de software genérico que permite modelar, ejecutar y analizar procesos de cualquier dominio, porque lo que entienden esos sistemas es el lenguaje de modelado del proceso y cómo ejecutar cada una de las construcciones que define ese lenguaje.

Estos sistemas se basan en esos modelos, tienen en el corazón un motor de procesos para poder hacer la ejecución de los procesos. Los BPMS son del tipo "process aware" o conscientes de los procesos: son los que guían su ejecución.

Un BPMS integra distintas tecnologías y herramientas. Tiene distintos módulos para soportar todo el ciclo de vida, pero lo más importante es que incluye un motor de procesos. Los motores de procesos son específicos para cada lenguaje que implementan. En los últimos años, con la liberación del estándar BPMN ejecutable —porque antes era solo para modelar—, hay muchos BPMS que permiten modelar y ejecutar BPMN, como Activiti, Camunda, Flowable, y también los comerciales.

### El ciclo de vida de los procesos de negocio

El ciclo de vida tiene cuatro fases principales. La base es la propuesta del libro de Weske; el grupo COAL agregó en trabajos posteriores la parte de medición específica a las distintas actividades. Las cuatro fases son: diseño y análisis, configuración o desarrollo de los modelos para que sean ejecutables, ejecución de los modelos, y evaluación de los modelos en base a los datos de ejecución. Hay otros ciclos de vida, y más o menos todos comparten estas cuatro o similares etapas.

### Fase Diseño y Análisis

En esta primera fase lo importante es modelar y validar los procesos de negocio. Es como la etapa de requisitos y especificación de requisitos, si se quiere, pero con foco en procesos, en poder analizar los procesos y llevarlos a modelos con la notación elegida y con buenas prácticas.

Dos buenas prácticas importantes son: los patrones de workflow (que son como un benchmark de comparación sobre lo que se debería poder modelar y ejecutar), y las 7 guías de modelado de procesos (7PMG), que son recomendaciones basadas en distintos experimentos de modelado sobre buenas prácticas para que los modelos tengan características de calidad adecuadas.

También se debe verificar y validar los modelos. Algo que se utiliza muchas veces en esta etapa es la simulación de escenarios: uno puede tener dos o tres variantes de cómo hacer el proceso, modelarlas y con la simulación hacer ejecuciones simuladas y obtener datos para ver qué sucede con esa posible ejecución. Porque sabemos que es costoso hacer una implantación de un proceso y de un sistema en una organización que luego no dé buenos resultados. Entonces muchas veces es bueno poder evaluar varias opciones antes de decidir.

Un módulo importante que tienen que tener los BPMS son los modeladores de procesos. Tienen que permitir modelar procesos con el lenguaje elegido. También se puede evaluar la calidad de esos modelos —hay medidas estáticas para ello— y con la simulación se van a tener simuladas distintas ejecuciones posibles.

### Modelo vs. Instancias

Cuando hablamos de modelo, siempre es importante tener en cuenta que el modelo está representando la realidad. El proceso operacional es el que se hace en la realidad; muchas veces es difícil capturarlo totalmente. Los modelos terminan siendo abstracciones o simplificaciones de ese proceso verdadero, y el sistema de información le da soporte a ese proceso pero está hecho basado en ese modelo. Hay que tener cuidado con las posibles discrepancias y tratar de llevar el sistema y el modelo lo más cercano a la realidad posible.

El mismo modelo puede generar múltiples instancias. Por ejemplo, en un proceso de hacer pan: con el mismo input de harina, ejecutado por distintos panaderos (Pedro y Juan), se obtienen distintos tiempos de ejecución y distintos resultados (30 flautas vs. 25 flautas). Eso da la vista de la importancia que tiene analizar los datos de ejecución: con el mismo input y distintos tiempos de duración en las actividades, se obtienen resultados distintos. Así, con todas las instancias, es como uno logra obtener información de los datos de ejecución.

### Lenguajes de modelado

Hay varios lenguajes de modelado de procesos: Petri Nets, YAWL, EPC, UML Activity Diagram, BPMN 2.0. En general todos definen los elementos principales, pero no todos pueden expresar los mismos tipos de modelados. BPMN 2.0 es el que principalmente incluye la mayoría de elementos necesarios para modelar el proceso y además permite un diálogo con el área del negocio, porque los modelos son fácilmente entendibles también por el área funcional o el área de negocio —no solo por los informáticos.

Con respecto a BPMN, hay que tener en cuenta que aunque tiene una gran cantidad de elementos, con el 20% se modela el 80% de los procesos. En realidad hay muchos elementos que en general se usan muy poco, solo para casos muy excepcionales.

Un aspecto relevante: todas las herramientas que respetan el estándar BPMN (que tiene un formato XML) permiten interoperar. Se puede hacer un modelo en bpmn.io, exportarlo e importarlo en Celonis, Activiti o Camunda. Hoy en día la mayoría de las herramientas trata de que sus modelos exportables e importables estén limpios de extensiones propietarias y se ajusten al estándar BPMN 2.0.

**Herramientas libres y gratuitas mencionadas:**
- bpmn.io: el principal modelador web gratuito, muy extendido; incluso lo usa Celonis (bpmn.io embebido).
- Camunda Modeler: descargable, también gratuito (desktop).
- Camunda, Activiti, Bonita: todos tienen community edition gratuita.

### Fase Configuración (Desarrollo)

Esta fase es principalmente realizada por el área de desarrollo. Lo que se hace es transformar ese modelo en un modelo ejecutable. En general no implica —y es altamente no recomendable— cambiar el modelo que viene de la etapa de análisis, o sea, el modelo acordado con el área de negocio. Simplemente se agregan a los distintos elementos del modelo los elementos de ejecución necesarios para que el motor pueda ejecutar esos procesos.

Hay que seleccionar la plataforma BPMS a utilizar, implementar los procesos, los distintos tipos de tareas, las automatizaciones, realizar el testing, el despliegue, la capacitación, etcétera. También hay que hacer testing de esas implementaciones y un plan piloto.

En los últimos años se ha agregado también lo que se conoce como automatización robótica de procesos (RPA, Robotic Process Automation), que ha añadido mucha más automatización, sobre todo con foco en bots que realicen tareas repetitivas: leer datos, llenar formularios, etcétera, con plataformas dedicadas a este tipo de workflows automáticos como UiPath, Automation Anywhere, Power Automate, entre otras.

Actualmente estas plataformas RPA están confluyendo también con elementos de los BPMS, permitiendo ejecuciones humanas además de las automáticas. Y tanto los BPMS como las herramientas RPA están agregando mayor automatización con lo que es la inteligencia artificial agéntica (Agentic AI o agentes): tareas automatizadas con mayor inteligencia porque interactúan directamente con LLMs. Aunque puede haber Human in the Loop —el humano para supervisar que las tareas estén correctas— mientras otras se automatizan totalmente.

Estamos en un momento en el que las herramientas de RPA están agregando soporte a BPMN y a otros tipos de tareas además de los agentes, y los BPMS, por ejemplo Camunda, ya tienen el orquestador de agentes incluido, permitiendo soporte híbrido a la automatización de procesos con lo que se precise. Camunda tiene un Agentic Orchestration e incluye poder agregar elementos específicos para conversaciones y tareas para LLMs. RPA está incluido en lo que sería toda la etapa de configuración del proceso.

Como hay tanta variedad y tantas opciones, un aspecto clave para decidir qué herramienta utilizar es poder tener una identificación clara de características específicas de interés y una forma general normalizada de evaluación para compararlas. Para distintas organizaciones la mejor herramienta podrá ser distinta según sus necesidades.

Características de un BPMS que se pueden evaluar: la arquitectura, el tipo de modelador, si permite trabajo colaborativo sobre procesos, si tiene formularios dinámicos, el motor de workflow, si soporta los patrones de procesos, si tiene definición de reglas de negocio, entre otras.

### Fase Ejecución

Cuando se pone operativo el proceso, lo que ocurre es que se van ejecutando las distintas tareas —tanto automáticas como de usuario (humanas)— y se van registrando los datos asociados a esa ejecución. En general se registra todo lo que tiene que ver con el flujo de la ejecución.

Hay también otros datos registrados, que son los datos del negocio: los datos que maneja el proceso (por ejemplo, durante el proceso de préstamo: la solicitud, el cliente, sus datos). En general esos datos no los registra el motor, sino que se registran aparte en una base de datos de la aplicación, una base de dominio.

Usando los datos de registro de las tareas de los procesos con un componente de monitoreo, se puede ver en tiempo real la situación de los procesos —de las instancias que están ejecutando en la organización—. En la fase de ejecución siempre hay un dashboard o pantalla de operativa que permite seguir y, si es necesario, recuperar, modificar o destrancar lo que esté sucediendo con esas ejecuciones.

Un ejemplo: en Activiti, la aplicación de tareas muestra las tareas y procesos como los ven los usuarios. Hay una lista de tareas (task list) —una bandeja de entrada— donde a cada persona, según su rol y sus permisos, le aparecen las tareas que puede realizar en cada momento de los procesos en los que participa. En Camunda, el dashboard operativo (Operate) permite ver los procesos, las decisiones y distintos elementos; por ejemplo, los que tienen incidentes. Un proceso puede estar ejecutando con 3 instancias activas y se puede ir a ver qué está sucediendo con ellas.

Lo que se registra de la ejecución (ejemplo: proceso de hacer pizzas con una compuerta paralela para agregar queso, tomate y salami en cualquier orden) son las distintas trazas de ejecución. En una instancia el orden puede ser salame → queso → tomate, y en otra tomate → queso → salame. Se van registrando cada tarea, cada dato, cada variable, cada objeto y los tiempos en que se ejecutan las distintas tareas.

### Fase Evaluación

En la fase de evaluación el foco principal es tomar los datos de ejecución para poder hacer análisis y encontrar oportunidades de mejora tanto de los modelos como de la implementación, basada en evidencia. La idea es tomar decisiones basadas en la realidad de lo que sucede en la organización.

Hay que procesar los logs, evaluar la ejecución real de procesos con distintas técnicas de Business Intelligence: medidas de tiempos de ejecución, de recursos, de costos, etcétera. Con minería de procesos se pueden descubrir modelos, compararlos con ejecuciones reales, extenderlos con datos reales, etcétera.

Lo que se va a tener son datos de log de eventos y otro tipo de datos obtenidos desde las bases de datos, y luego se aplica minería de procesos —que es lo que se verá principalmente en este curso— y otros tipos de análisis de los datos de los procesos.

### Minería de Procesos — Tipos principales

La minería de procesos tiene tres tipos principales:

**Descubrimiento:** a partir solo de los datos de la ejecución (las distintas trazas en el log de eventos), hay distintos algoritmos que descubren modelos que representan el comportamiento observado. Cuando hay un proceso embebido en sistemas y no está explicitado, se puede descubrir el modelo a partir de los datos. Es importante tanto para la fase de evaluación como para la fase de análisis y diseño —si se tienen datos pero no está claro cómo se está haciendo el proceso, se puede empezar con un modelo descubierto por minería.

**Verificación de conformidad (Conformance Checking):** las entradas son los datos de la ejecución y un modelo (que puede ser ya existente o uno descubierto). Lo que se puede obtener son desvíos entre los datos y el modelo: se pueden chequear actividades que no se realizaron, que se realizaron cuando no correspondía, resultados que no corresponden, etcétera.

**Extensión (Enhancement):** también usa el log de eventos y un modelo de referencia o descubierto. Lo que se obtiene son cálculos de la duración de las actividades, la duración del proceso (usando los timestamps de inicio y fin de cada actividad), cuellos de botella donde hay mucha duración de actividades o de transiciones, y distintos análisis que se agregan al modelo obtenido.

### Log de Eventos — Orientado a casos y centrado en objetos

El log de eventos tradicional (orientado a casos, formato XES) tiene la noción de que un evento corresponde a una única ejecución del proceso (caso). Cada caso tiene su identificador —puede ser el identificador de una pizza, de un paciente, de un préstamo, de un cliente—, y esos identificadores permiten analizar el proceso instancia por instancia.

Últimamente se ha eliminado la noción de que un objeto corresponde a un único evento: un evento puede referir a conjuntos de objetos. Esto es el log centrado en objetos (formato OCEL/OCED). En lugar de analizar el proceso solo por la instancia de ejecución, se puede mirar también por el restaurant, por los clientes, por los recursos involucrados —todos los objetos que participan en el proceso, no solo la instancia. Esto permite obtener mucha más información de los datos que se manejan en el proceso, que de la otra manera quedan ocultos porque el foco es solo el flujo.

### Calidad de los datos del log de eventos

Como en todos los proyectos de datos, los datos en el log de eventos pueden tener problemas de calidad, y los temas de calidad en el armado del log y en la revisión de los datos obtenidos de los distintos sistemas son un elemento clave antes de empezar con cualquier tipo de análisis. Problemas posibles: IDs de casos faltantes, timestamps imprecisos (por el uso de distintos relojes con diferencias), eventos faltantes, granularidad de eventos. La máxima es: "garbage in, garbage out" —entra basura, sale basura.

### Análisis de ejecución — KPIs y medidas

Los datos se pueden analizar no solo con minería de procesos, sino con medidas de ejecución específicas asociadas a lo que ocurre en la ejecución. La idea es poder vincular los procesos a objetivos medibles y cuantificarlos para encontrar mejoras.

Los Key Performance Indicators (KPI) son medidas que dan información específica de cada dominio: cantidad de productos entregados en tal período, precio total de los productos vendidos, cantidad de radiografías de tal tipo realizadas en un hospital, cantidad de préstamos aceptados, otorgados o rechazados, etcétera.

Las medidas en general se organizan según las dimensiones del "cuadrante del diablo" (Devil's Quadrant): tiempo, costo, calidad y flexibilidad. Cualquier cambio que se realice en el proceso en una dimensión va a tener un impacto en otra dimensión, y hay que hacer un trade-off. Por ejemplo, si se quiere incrementar la calidad agregando actividades de control y revisión, eso va a impactar en que la duración del proceso será mayor. Recientemente se ha agregado también la sostenibilidad como nueva dimensión —relacionada con el uso de recursos, impacto en el medio ambiente, uso de energía— convirtiendo el cuadrante en un pentágono. El grupo de trabajo ha colaborado con Félix García en medidas de sostenibilidad de procesos.

Ejemplos de medidas por dimensión:
- **Tiempo:** duración del proceso (throughput time), duración de actividades, capacidad del proceso, cuellos de botella.
- **Costo:** costo del proceso y de las actividades.
- **Calidad:** detectar retrabajo.
- **Flexibilidad:** tiempos de introducción de cambios.

Lo importante es poder tener una batería de medidas y herramientas de minería de procesos para, con todos los datos de la ejecución, sacar conclusiones, encontrar oportunidades de mejora y analizar lo que no está funcionando bien.

### El ciclo de vida como mejora continua

La pregunta de cómo saber si tenemos un proceso óptimo es la pregunta del curso en general: hay que usar todo lo mencionado y más para analizar distintos aspectos. Además, hay que analizar las medidas estáticas —complejidad, soundness (si todas las ejecuciones van a terminar bien, si no habrá deadlocks)— que hacen a la calidad del modelo antes incluso de analizar datos de ejecución.

Los entornos son cambiantes: un proceso óptimo hoy puede no serlo mañana. Hay que trabajarlo en el continuo, en mejora continua. Ese ciclo de vida que se presentó, como su nombre indica, es iterativo —siempre se está en mejora continua.

Las empresas están invirtiendo cada vez más en inteligencia de procesos, minería de procesos y mejora de procesos porque se dan cuenta de que el ahorro es real.

### Aplicación práctica de la minería de procesos

Si bien la minería de procesos se mencionó como parte de la etapa de evaluación, también se utiliza mucho en la parte de análisis y diseño para descubrir un primer modelo: si se tienen datos pero no se tiene claro cómo se está haciendo el proceso, se puede comenzar con un modelo descubierto por minería.

Cuando se aplica minería de procesos en la práctica, principalmente se hace con sistemas de información que tienen los procesos implícitos, porque justamente lo importante es poder descubrir el modelo que no está hecho, que no está explícito, que está embebido en las distintas pantallas del sistema.

Cuando se usa un BPMS ya se tiene mucha más facilidad para sacar el log, porque el motor de procesos ya registra los datos en su base de datos, y simplemente haciendo la extracción del histórico de esa ejecución ya se puede armar fácilmente un log. De todas formas puede ser interesante para ver si realmente siempre se sigue el proceso o si hay algunas partes en las que se hayan dejado algunas puertas opcionales.

### Sesión de preguntas — aspectos destacados

**¿Existe algún software gratuito?** Sí, hay varios. bpmn.io es el principal; lo usan todos, incluso Celonis lo tiene incorporado (bpmn.io web embebido). El Camunda Modeler también se puede descargar y es gratuito (desktop). Camunda, Activiti y Bonita todos tienen community edition. Muchos diagramadores de propósito general también incluyen soporte BPMN como modelador, aunque sin soporte al ciclo de vida completo.

**¿El RPA es parte del ciclo de vida?** Robotic Process Automation es una opción de automatización de los procesos. Cuando surgieron estaban muy enfocados en workflows automatizados completamente por bots, con muy poca intervención humana. Ahora están queriendo ser BPMS también —se han evaluado UiPath, Power Automate, Automation Anywhere y se están usando en varias organizaciones, principalmente para flujos cortos de cosas automatizadas: recibir un mail, escanear algo, grabar datos, o recorrer una planilla donde el bot toma los datos y genera facturas o mails. Con la entrada además de los agentes, ya se combina también esa automatización más inteligente.

**¿La seguridad es un servicio transversal al proceso?** La seguridad es parte de las características que uno evalúa en los BPMS que ejecutan los procesos. Es durante la ejecución donde se van a evaluar los temas de seguridad —hay un módulo de temas de seguridad asociado a la ejecución del proceso. Va para todos los procesos que se estén ejecutando en la organización, como cualquier aplicación de software que hay que asegurar de distintas formas.

**Próximas sesiones:** se verá BPMN en más detalle, con ejercicios y ejemplos. También se tendrá una sesión con invitados de Inetum que presentarán un caso de aplicación de minería de procesos con Celonis en la Junta de Gobierno regional de Castilla-La Mancha, donde también se podrá preguntar sobre RPA aplicado.
