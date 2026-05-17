# Bloque 02 — Modelado de Procesos con BPMN
<!-- Contenido extraído automáticamente de los PDFs de esta carpeta para uso de agentes de AI -->

---

## Modelado de Procesos con BPMN.pdf

### Portada

**Modelado de Procesos de Negocio con BPMN**
8 Abril 2026

Félix O. García
Felix.Garcia@uclm.es

Universidad de Castilla-La Mancha
Aula Celonis · UCLM — Inteligencia de Procesos
Facultad de Ciencias Sociales y Tecnologías de la Información. Talavera de la Reina. UCLM
Escuela Superior de Informática

Financiado por la Unión Europea NextGenerationEU | Gobierno de España | Plan de Recuperación, Transformación y Resiliencia | Castilla-La Mancha

---

### Ponente — Félix O. García

- Catedrático de Universidad en la Escuela Superior de Informática de Ciudad Real.
- Doctor por la Universidad de Castilla-La Mancha (2004), en la que también obtuvo los títulos de Ingeniero en Informática e Ingeniero Técnico en Informática de Gestión.
- Codirector del grupo de investigación Alarcos especializado en sistemas de información, bases de datos e ingeniería del software.
- Sus temas de investigación incluyen la sostenibilidad del software, la calidad y medición de los procesos software y de negocio, los métodos ágiles y la gamificación y juegos serios.
- Su actividad docente se centra en los campos de Ingeniería del Software, Gestión de Proyectos y Procesos de Negocio.
- Certificado como PMP (Project Management Professional) (Id 2942308), CISA (Certified Information Systems Auditor) (Id 17140795), Scrum Manager (Nivel Experto) (Id 19421) y Scrum Master I - PSM I (Id 493680).

Felix.garcia@uclm.es
www.linkedin.com/in/felixgarcia-6b930a9

---

### Índice de Contenidos

1. Introducción
   - Ingeniería de Negocio
   - BPM y Modelado de Procesos
2. BPMN2
   1. Tipos de Diagramas
   2. Objetos de Flujo
   3. Objetos de Conexión
   4. Animaciones y Ejemplos
3. Modelado de Procesos y Process Mining

---

### Bibliografía / Referencias

- Object Management Group. Business Process Model and Notation (BPMN). Version 2.0.2. OMG Document Number: formal/2013-12-09. Standard document URL: http://www.omg.org/spec/BPMN. NOTE: Version 2.0.2 contains a minor change to Clause 15.
- Mathias Weske. *Business Process Management: Concepts, Languages, Architectures*. Second Edition. Springer.
- Marlon Dumas, Marcello La Rosa, Jan Mendling, Hajo A. Reijers. *Fundamentals of Business Process Management*. Second Edition. Springer.
- Francisco Ruiz, Félix O. García (2025). Asignatura Ingeniería de Negocio. Tema 4. Diseño de Procesos.

---

### 1. Introducción

#### Ingeniería de Negocio

- aplicar a la Empresa ciertas **buenas prácticas de Ingeniería**
  - *Systems Thinking*
  - *Model-driven engineering*
    - **MODELOS**
  - Automatización TI

**Enterprise engineering — model-driven business**

Elementos del Enterprise Business Model (diagrama de relaciones):
- Management Dashboards
- Service Unit Performance
- Service Unit Specifications
- Organization Structure
- Role Based Access Control
- Logical Data Model
- Business Rules & Regulations
- Strategic Planning
- Electronic Documents
- Business Processes
- Choreographies
- Service Unit Costs
- Value Chains
- Disruptive Event Notices
- Applications Portfolio
- Business Dynamics

---

#### Modelos de Empresa

- **Motivación** (*motivation*)
  - Qué buscamos y porqué
- **Procesos** (*business process*)
  - Quién hace qué y cómo lo hace
- **Reglas** (*business rules*)
  - Las condiciones que se deben cumplir
- **Organización** (*organization structure*)
  - Estructuras/unidades/departamentos y sus dependencias
- **Globales** (*enterprise architecture*)
  - Visión integral de todos los aspectos y sus relaciones

https://www.omg.org/spec/category/business-modeling/About-business-modeling

Estándares OMG relacionados (tabla):

| NAME | ACRONYM | VERSION | STATUS | PUBLICATION DATE |
|------|---------|---------|--------|-----------------|
| Business Architecture Core Metamodel | BACM | 1.0 | formal | agosto 2024 |
| Business Motivation Model | BMM | 1.3 | formal | abril 2015 |
| Business Process Definition Metamodel | BPDM | 1.0 | formal | noviembre 2008 |
| Business Process Maturity Model | BPMM | 1.0 | formal | junio 2008 |
| Business Process Model and Notation | BPMN™ | 2.0.2 | formal | enero 2014 |
| Case Management Model and Notation | CMMN™ | 1.1 | formal | diciembre 2016 |
| Common Terminology Services 2 | CTS2™ | 1.2 | formal | abril 2015 |
| Common Warehouse Metamodel | CWM™ | 1.1 | formal | marzo 2003 |
| Decision Model and Notation | DMN™ | 1.6 beta | beta | septiembre 2024 |
| Date-Time Vocabulary | DTV™ | 1.3 | formal | mayo 2017 |
| CWM Metadata Interchange Patterns | MIPS | 1.0 | formal | marzo 2004 |
| Pedigree and Provenance Model and Notation | PPMN | 1.0 beta 2 | beta | diciembre 2024 |
| Production Rule Representation | PRR | 1.0 | formal | diciembre 2009 |
| Semantics Of Business Vocabulary And Business Rules | SBVR™ | 1.5 | formal | diciembre 2019 |
| Specification Common Elements | SCE | 1.0 beta 2 | beta | septiembre 2024 |
| Shared Data Model and Notation | SDMN | 1.0 beta | beta | enero 2022 |
| Value Delivery Modeling Language | VDML™ | 1.1 | formal | marzo 2018 |
| Workflow Management Facility | WfMF | 1.2 | formal | mayo 2000 |

---

#### CV de los SI — Nuevo enfoque

- CV de los SI:
  - Nuevo enfoque más amplio, pensando también en el contexto real de uso de los SI, la empresa.

Diagrama de niveles (de arriba a abajo):
- Posicionamiento Estratégico
- Modelo de Negocio
- **Arquitectura de Procesos** (con referencia al Modelo general arquitectura de macroprocesos)
- Diseño Procesos
- Diseño Apoyo TI
- Construcción, implementación y operación ← **Foco tradicional**

---

#### Procesos de Negocio

*"The first rule in any technology used in a business is that automation applied to an efficient operation will magnify the efficiency.*
*The second is that automation applied to an inefficient operation will magnify the inefficiency"*
(Bill Gates)

---

#### BPM — Business Process Management

**BPM** = *A body of principles, methods and tools to design, analyze, execute and monitor business processes, with the aim of improving their performance.*

Dimensiones de rendimiento (diagrama de diamante):
- Time
- Cost
- Quality
- Flexibility

---

### 2. BPM — Ciclo de Vida de los Procesos de Negocio

#### Ciclo de Vida (versión circular)

- **Diseño y Análisis:**
  - Identificar y Modelar los procesos.
  - Validar, Simular, Verificar.
- **Configuración:**
  - Seleccionar sistema.
  - Implementar.
  - Probar y Desplegar.
- **Realización:**
  - Operar.
  - Supervisar.
  - Mantener.
- **Evaluación:**
  - Minería de Procesos.
  - Cuadros de Mando (BAM)

Centro del ciclo: **BPMS**

---

#### Ciclo de Vida (versión lineal — Dumas et al.)

1. **Identificación de Procesos** → Arquitectura Procesos
2. **Descubrimiento del Proceso**
3. **Análisis del Proceso**
4. **Rediseño del Proceso**
5. **Implementación del Proceso**
6. **Monitoreo y Control del Proceso** → (retorna a Descubrimiento del Proceso)

---

#### Diseño y Análisis (Weske, 2007)

**Modelar** y **validar** los procesos de negocio en la organización

Tareas principales:
- **Analizar** los PN y su entorno organizacional y tecnológico
- **Representar** los modelos (notación)
- **Validar** los modelos
  - técnicas analíticas y/o de simulación / medidas de calidad
- **Verificar** los modelos
  - (ej. Detectar *deadlocks*)

---

### 3. BPMN 2 — Business Process Model and Notation

Los **diagramas BPMN** son representaciones, basadas en flujos de trabajo, de los modelos de Procesos de Negocio (PN).

**Audiencias:**
- Estrategas
- Analistas de Negocio
- Ingenieros de Procesos
- Arquitectos de Sistemas
- Ingenieros de Software

**Propósitos:**
- Modelado (↑)
- Automatización (↓)

**Entorno:** Organizacional (Business Processes) ↔ Tecnología de Implementación (Java)

Perfiles de usuario: Business analyst, Process Owner, IT architect/Developer, Business User

---

#### Ejemplo de diagrama — Onboarding (Bizazi Process library)

Proceso de Onboarding con pools y lanes:
- Pool: **Onboarding Process**
  - Lane: **Human Resources Area** — New Employee Information → (gateway) → Before the New Employee Arrives Activities (AND) → New Hire Actions and Documents → Send Hire Actions and Documents → Wait for Contract Signing Date → Signing Contract
  - Lane: **New Employee's Boss** — Set Employee Requirements / Welcome Plan → (AND join) → Wait for Starting Date
  - Lane: **IT Administrator** — Grant IT Access Rights → Send Welcome Plan → Set up Workstation
  - Lane: **New Employee** — First Weeks Activities Checklist → (End event)

---

#### Tipos de Diagramas BPMN

Cuatro **tipos de diagramas** o puntos de vista diferentes para representar procesos:
- **De proceso (Orquestación)**
- **Colaboración**
- **Coreografía**
- **Conversación**

*Jones & Brown (2012): Understanding the types of diagrams and levels in BPMN 2.0. ORBUS white paper.*

---

#### ORQUESTACIÓN

Ejemplo de diagrama de proceso (orquestación):
- Inicio → Recibir Reporte de Crédito → Aprobación → ¿Pago OK? (XOR)
  - Si → Incluir Texto Estándar → (Fin)
  - No → Incluir Historial de Transacciones → Incluir Texto Estándar → (Fin)

---

#### COREOGRAFÍA

Un PN de una organización **interactúa** con otros PN de la misma o de otras.

Ejemplo (diagrama de coreografía — consulta médica):
- Paciente: Enviar Solicitud de Consulta Médica → Recibir Cita → Enviar Síntomas → Recibir Receta Médica → Enviar Solicitud de Medicinas → Recibir Medicinas → (Fin)
- Recepcionista Centro Médico: Recibir Solicitud Consulta Médica → Enviar Cita → Recibir Síntomas → Enviar Receta Médica → Recibir Solicitud de Medicinas → Enviar Medicinas → (Fin)
- Conversaciones entre participantes (banda central): "Quiero ver al médico" | "Ve a consulta médica" | "Tengo fiebre" | "Pide esta medicina, luego ve a casa" | "Necesito esta medicina" | "Aquí está su medicina"

---

#### Elementos Principales de BPMN

**Objetos de Flujo:**
- Eventos (círculo)
- Actividades (rectángulo)
- Nodos Decisión (rombo)

**Objetos de Conexión:**
- Flujo Secuencia (flecha continua →)
- Flujo Mensaje (flecha discontinua con círculo en origen ○- - - →)
- Asociación (línea punteada ............>)

**Aspectos Adicionales:**

*Participantes:*
- Contenedor (Pool)
- Compartimento (Lane)

*Datos:*
- Objeto de Datos
- Almacén de Datos (Data Store)
- Mensaje

*Artefactos:*
- Grupo
- Anotación

---

#### Objetos de Flujo: Pools y Lanes

Un **contenedor (pool)** puede ser:
- Una unidad/área/departamento de la organización.
- Una organización externa.
- Un sistema.

Ejemplo: Banco Hipotecario (pool) con proceso interno y pool externo Cliente.
- El proceso dentro del pool (Banco Hipotecario): Evento inicio (mensaje) → Gateway → Timer 7 días → Enviar recordatorio / Enviar pack de formularios de solicitud → Recibir formulario de solicitud → (Fin intermedio)
- Flujo de Mensajes entre pools
- Pool externo: Cliente

---

Un **compartimento (lane)** puede ser:
- Un rol que participa en el proceso.
- Una responsabilidad.
- Cualquier otra opción para categorizar las actividades del proceso (lugar físico…).

Ejemplo de lanes dentro de un pool (Proveedor):
- Lane Marketing / Pre-Venta: Acumular Requisitos → (inicio)
- Lane Marketing / Post-Venta: Verificar Requisitos → (fin)
- Lane Ingeniería: Desarollar Producto
- Lane Ventas: Vender al Cliente

Ejemplo con dos pools y múltiples lanes:
- Pool Patient: Send Doctor Request → Receive Appt. → Send Symptoms → Receive Pres. Pickup → Medicine Request → Receive Medicine → (Fin)
- Pool MD Office:
  - Lane Reception: Receive Dctr. Request (9 AM inicio) → Send Appt.
  - Lane Doctor: Receive Symptoms → Send Prescr. Pickup
  - Lane Reception: Receive Med. Request → Send Medicine → (Fin)

---

#### Objetos de Flujo: Actividades (Tareas y Subprocesos)

##### Tareas

Una **Tarea** es una **actividad atómica** que es incluida dentro de un proceso.
- Generalmente un usuario final y/o una aplicación o sistema son usados para realizar la tarea cuando el proceso es ejecutado.

Se puede particularizar el **tipo de tarea** para especificar su naturaleza añadiendo un icono especial.

Ejemplos de tareas: "Enviar Factura", "Escribir Informe"
Ejemplo con tipos: Inicio → [Calcular Total (Servicio ⚙)] → [Enviar Factura (Mensaje ✉)] → Fin

---

##### Tipos de Tareas

- **Envío**: Enviar un mensaje a un participante externo al proceso.
- **Recepción**: Esperar hasta que llegue un mensaje de un participante externo.
- **De Usuario**: Típica tarea de un Workflow en la que un humano la realiza con ayuda de un software y es planificada mediante un gestor de tareas.
- **Manual**: Esperar hasta que un usuario humano indica que la tarea ha sido completada.
- **Regla de Negocio**: Enviar datos a un motor de reglas de negocio y recibir el resultado.
- **(Invocación de) Servicio**: Usar alguna clase de servicio TI (servicio web, aplicación automatizada, …).
- **(Ejecución de) Script**: Ejecutar un script en algún lenguaje entendible por el motor de procesos.

Iconos de tipos de tareas: Envío (sobre cerrado ✉), Recepción (sobre abierto), Tarea de Usuario (persona), Tarea Manual (mano con documento), Regla de Negocio (tabla), Invocación de Servicio (engranajes), Ejecución de Script (pergamino)

---

##### Subprocesos

Un **Subproceso** es una **actividad compuesta** que está incluida dentro de un proceso.
- Puede mostrarse colapsado o expandido.

Sub-Proceso Colapsado: rectángulo con [+] en la parte inferior.

Sub-Proceso Expandido (ejemplo):
- Dentro del borde "Sub-Proceso Expandido":
  - Inicio → Recibir reporte de crédito → Aprobación → ¿Aprobado? (XOR)
    - Si → Incluir Texto estándar → Fin
    - No → Incluir Historial de transacciones → Incluir Texto estándar → Fin

Los subprocesos pueden contener otros subprocesos, creándose una **jerarquía** de procesos y subprocesos.

---

##### Marcadores de Actividades

Son iconos especiales que especifican un **comportamiento especial** de las actividades (tareas o subprocesos) durante su ejecución.

Marcadores disponibles:
- [+] **Subproceso**
- ↺ **Ciclo**
- ||| **Instancias Múltiples** (en paralelo)
- ≡ (tres líneas horizontales) **Instancias Múltiples** (en secuencia)
- ~ **Ad Hoc**
- ◄| **Compensación**

Combinaciones para **tareas**:
- Loop: [tarea con ↺]
- Multi-Instance: [tarea con |||]
- Compensation: [tarea con ◄|]

Combinaciones para **subprocesos**:
- Loop: [↺ +]
- Multi-Instance: [||| +]
- Compensation: [◄| +]
- Ad-Hoc: [+ ~]
- Compensation and Ad-Hoc: [◄| + ~]

---

##### Ciclos

Un marcador de ciclo indica que una actividad puede repetirse (tener **varias instancias secuenciales** para cada instancia del proceso).

Hay dos maneras de representar los ciclos:
- con **marcadores**: [Buscar Disponibilidad de vuelos ↺] → Efectuar Reserva de Vuelos
- con **flujos de secuencia**: Configurar Producto → Analizar Producto → ¿Análisis Aprobado? — Si → Empacar Producto | No → (retorno a Configurar Producto)

En procesos ejecutables, el marcador de ciclo implica la definición de un **criterio de repetición**.
- El criterio de repetición se puede comprobar al inicio (**bucle WHILE**) o al final (**bucle UNTIL**).
- La actividad se repite (se crea una nueva instancia después de desaparecer la anterior) si el criterio de repetición es cierto.

Ejemplo (Discussion Cycle — Until Discussion Over):
- Subproceso colapsado [Discussion Cycle ↺+] → expandido:
  - Announce Issues for Discussion → Moderate E-mail Discussion → [Timer 7 Days] → Review Status of Discussion
  - → [Timer Delay 6 days from Announcement] → E-Mail Discussion Deadline Warning [↺]

---

##### Instancias Múltiples

Pueden existir **varias instancias** de una actividad para cada instancia del proceso.
- En procesos ejecutables el número de instancias vendrá determinado por una propiedad especial de la actividad.

**Paralelas**: Las instancias pueden ser realizadas a la vez. (marcador: |||)
**Secuenciales**: Las instancias son realizadas una detrás de otra. (marcador: ≡)

Combinaciones tarea/subproceso:
- Tarea paralela: [|||]
- Subproceso paralelo: [+ |||]
- Tarea secuencial: [≡]
- Subproceso secuencial: [+ ≡]

---

##### Subproceso Ad-Hoc

Representa un subproceso en el que **no es importante el flujo de secuencia** (orden) de las actividades.
- No hay eventos de inicio y finalización.
- Las actividades se pueden realizar en paralelo o en secuencia.
- En procesos ejecutables se debe especificar una condición de compleción (el subproceso acaba cuando se hace cierta).

Marcador: [+ ~]

Ejemplo (Write a Book Chapter):
- Research the Topic
- Write Text
- Write/Edit Text [↺]
- Generate Graphics [|||]
- Include Graphics in Text [|||]
- Organize References
- Finalize Chapter
(marcador del subproceso: ||| ~)

---

#### Objetos de Flujo: Eventos

##### Clasificación por Temporalidad

Según su **temporalidad** los eventos pueden ser:

- **De inicio**:
  - Inician el flujo de un proceso o coreografía.
  - No tienen flujos de secuencia entrantes.
  - Solo puede haber uno por proceso (no es necesario pero sí recomendable).

- **De fin**:
  - Finalizan el flujo de un proceso o coreografía.
  - No poseen flujos de secuencia salientes.
  - No son necesarios pero sí recomendables (uno por cada estado final).

- **Intermedios**:
  - Indican que algo sucede entre el inicio y el fin del proceso o coreografía.
  - Pueden estar dentro del flujo de secuencia o en los bordes de una actividad.

Representación gráfica:
- **Inicio**: círculo de trazo fino (simple)
- **Intermedio**: círculo de trazo doble fino
- **Final**: círculo de trazo grueso (relleno)

---

##### Clases de Eventos de Inicio e Intermedios

**Los eventos de inicio son de tres clases:**
- **Normales**.
- **Interruptor de subproceso de evento**.
- **No interruptor de subproceso de evento** (círculo en trazo discontinuo).

**Los eventos intermedios son de cuatro clases:**
- **De Captura (catch)**: el flujo de secuencia se para hasta que ocurre la causa o disparador (*trigger*) del evento (icono blanco).
- **De Lanzamiento (throw)**: automáticamente se dispara el evento (icono negro).
- **Borde Interruptor**: Interrumpe el flujo de la actividad en cuyo borde aparece y dispara un flujo de excepción.
- **Borde No Interruptor**: Dispara un flujo de excepción en paralelo al flujo de la actividad en cuyo borde aparece (círculo en trazo discontinuo).

---

##### Tipos de Evento por Naturaleza

Los **tipos de evento** clasifican según la naturaleza de la causa (disparador) o la consecuencia (resultado).

| Tipo | Oficial | Descripción |
|------|---------|-------------|
| General | None | Evento sin tipo, para indicar el punto de inicio, cambios de estado intermedios, o el punto final. |
| Mensaje | Message | Recepción o envío de mensajes. |
| Temporal | Timer | Instantes o intervalos de tiempo, límites (timeouts). Pueden ser cíclicos (cada cierto tiempo). |
| Escalable | Escalation | Cambio a un nivel más alto de responsabilidad. |
| Condicional | Conditional | Reacción a cambios en las condiciones o cumplimiento de reglas de negocio. |
| Enlace | Link | Conectores para continuar un flujo de secuencia en otra página o parte del diagrama. |
| Error | Error | Captura o lanzamiento de errores conocidos. |
| Cancelación | Cancel | Reacción a o solicitud de la cancelación de una transacción. |
| Compensación | Compensation | Gestión o solicitud de compensación. |
| Señal | Signal | Intercambio de señales entre procesos. La misma señal puede ser capturada varias veces. |
| Múltiple | Multiple | Captura uno de un conjunto de eventos. Lanza todos los eventos definidos. |
| Paralelo Múltiple | Parallel Multiple | Captura en paralelo todos los eventos de un conjunto definido. |
| Terminación | Terminate | Terminación inmediata de proceso. |

---

##### Tabla resumen de clases de eventos (temporalidad × tipo/naturaleza)

Tabla que cruza columnas (Inicio: Top-Level, Event Sub-Process Interrupting, Event Sub-Process Non-Interrupting; Intermedio: Catching, Boundary Interrupting, Boundary Non-Interrupting, Throwing; Fin) con filas (None, Message, Timer, Error, Escalation, Cancel, Compensation, Conditional, Link, Signal, Terminate, Multiple, Parallel Multiple).

---

##### Ejemplos — Eventos de Inicio

Reglas:
- Un Flujo de Secuencia **no tiene permitido** conectarse a un Evento de Inicio (incorrecto: flecha entrante al inicio).
- El Flujo de Secuencia **debe conectarse a otro objeto** en el diagrama (correcto: flujo de ciclo desde compuerta a la siguiente actividad).

Ejemplo (flujo correcto):
- (Inicio) → Prueba de Diseño Completada → (compuerta XOR) — Si, Continuar → ... | No, Reiniciar → (compuerta une de vuelta)

Ejemplo inicio por mensaje:
- La llegada del *mensaje* dispara el inicio del Proceso
- [Mensaje de inicio: Pedido de Crédito] → Evaluar Informe de Crédito → Aprobar Crédito → ¿Aprobado? — Si → ... | No → ...

Ejemplo inicio con pool externo:
- Pool Cliente / Pool Proveedor: [Inicio mensaje] → Recibir Pedido → ......

Ejemplo inicio por Temporizador:
- El Evento de tipo Temporizador dispara el inicio del Proceso
- [Timer: Cada Viernes] → Revisar Lista de Asuntos → ¿Algún Asunto Listo Para Votarse? — Si → ... | No → ...

Ejemplo inicio por Señal:
- La detección de la *señal* dispara el inicio del Proceso
- [Señal: Aceptar Orden] → Validate Order → Orden Validada → (compuerta) — Rechazar → ...

Ejemplo inicio por Condición:
- El inicio del Proceso se dispara cuando la *condición* se vuelve verdadera
- [Condicional: Precio de las Acciones Caen 15% Por Debajo del Precio] → Iniciar Orden De Venta → ...

---

##### Ejemplos — Eventos de Fin

Ejemplo 1:
- → Anunciar Temas a Votar → Recoger Votos [+] → (Fin: None intermedio)

Ejemplo 2 (múltiples fines):
- Realizar Verificación de Crédito → (compuerta XOR)
  - Aceptar → Aceptar Orden → (Fin: intermedio naranja)
  - Rechazar → Rechazar Orden → (Fin: intermedio naranja)

Ejemplo 3 (fin con envío de mensaje):
- (Inicio None) → Recibir reporte de crédito → Aprobación → ¿Aprobado?
  - Si → Incluir Historial de transacciones → Incluir Texto estándar → [Fin Mensaje ✉] → (Flujo mensaje a pool: Solicitante del Crédito)
  - No → Incluir Texto estándar → [Fin Mensaje]

*Un evento de fin para resultado o estado final del proceso.*

---

##### Ejemplos — Eventos Intermedios

Ejemplo 1 (catch intermedio dentro del flujo):
- Validar Orden → (Intermedio None: Orden Validada) → (compuerta) — Aceptar → ... | Rechazar → ...
- *Se interrumpe el flujo de secuencia para disparar un evento.*

Ejemplo 2 (timer en borde de actividad):
- Recibir Confirmación → [Timer en borde: 2 Días] → Enviar Notificación de Cancelación
- *Se interrumpe una actividad al dispararse un evento (mostrado en su borde).*

Ejemplo 3 (evento de mensaje intermedio de lanzamiento/captura):
- Solicitar Itinerario de viaje → [Throw mensaje: Confirmación de Itinerario] → Emitir billete Electrónico

Ejemplo 4 (Evento Enlace / Link):
- Origen Evento vínculo: Enviar Factura → [Throw Enlace: A]
- [Catch Enlace: A] → Recibir Pago
- *Continuar (ir-a) un flujo de secuencia en otro sitio del diagrama o en otra página.*

Ejemplo 5 (Timer borde en subproceso):
- Pedido de Solicitud → [Inicio Mensaje] → Enviar Formulario de Solicitud → Esperar al Formulario de Solicitud [Timer 7 Días borde] → Enviar Recordatorio → Realizar Evaluación [+] → ¿Ofrecer? (XOR)
  - Si → Ofrecer Hipoteca → (Fin)
  - No → Enviar Rechazo → (Fin)
- *Establecer un temporizador.*

Ejemplo 6 (Generate Report → eventos mensaje):
- (Inicio) → Generate Report → [Throw Mensaje: Send Report] → [Catch Mensaje: receive acknowledgment] → Update I.S. → (Fin)

Ejemplo 7 (con compuerta basada en eventos y timer):
- (Inicio) → Generate Report → [Throw Mensaje: Send Report] → (Compuerta Basada en Eventos) →
  - [Catch Mensaje: Receive acknowledgment] → Update I.S. → (Fin)
  - [Timer: 4 Days] → [Throw Señal: Partner Failure] → (Fin)

Ejemplo 8 (subproceso con evento de borde no interruptor):
- (Inicio) → Production [+] → (Subproceso expandido: Reporting)
  - Generate Report → Send Report → (Compuerta Basada en Eventos) → Receive acknowledgment → Update I.S. → (Fin interno)
  - [Timer 4 Days] → Partner Failure (señal)
  - [Borde Señal No Interruptor: Partner Failure] → Exception Handling → (Fin)

---

#### Objetos de Flujo: Compuertas (nodos)

BPMN permite varios **tipos de control** en el comportamiento de un nodo:

- **Exclusivo (XOR)**: separaciones y convergencias en las que sólo se puede seguir uno de los caminos alternativos.
- **Inclusivo (OR)**: separaciones y convergencias en las que se puede seguir uno o varios de los caminos.
- **Paralelo (AND)**: separaciones y convergencias en las que se siguen a la vez todos los caminos.
- **Basado en Eventos**: similar al exclusivo pero la elección del camino depende del evento que ocurra antes.
- **Paralelo Basado en Eventos**: similar al inclusivo, pero los caminos seguidos dependen de los eventos que ocurran.
- **Complejo**: Para situaciones y condiciones que no se pueden representar con los anteriores.

Iconos (de arriba a abajo):
- Exclusivo: rombo vacío o rombo con X
- Inclusivo: rombo con O
- Paralelo: rombo con +
- Basado en Eventos: rombo con pentágono interior (doble borde)
- Paralelo Basado en Eventos: rombo con + y doble borde
- Complejo: rombo con *

---

##### Compuerta Exclusiva (XOR)

**En una decisión exclusiva (XOR-split)** se sigue un único camino según el resultado de una **condición o valor** de un dato.

**En una decisión exclusiva (event XOR-split) basada en eventos** se sigue un único camino según el **evento** que ocurra primero entre los indicados en los caminos alternativos.

Ejemplo (decisión basada en datos/condición):
- Pedido de Solicitud → Enviar Formulario de Solicitud → (Compuerta basada en eventos: Solicitud Recibida)
  - [Catch Mensaje] → Archivar Detalles [+] → (Fin)
  - [Catch Mensaje] → Realizar Evaluación [+] → ...
  - [Timer: 7 Días] → Enviar Recordatorio → Establecer Contador Iteraciones → ¿Conteo Iteraciones = 3? (XOR datos) — No → (retorno) | Si → Notificación Final → Archivar Detalles [+] → (Fin)

Ejemplo (decisión XOR simple con alternativa por defecto):
- (Inicio) → (XOR-split: Alternative 1, Alternative 2, Default Alternative) → Task 1 / Task 2 / Task 3 → (XOR-merge) → (Fin)

---

##### Compuerta Basada en Eventos (ejemplo animado)

- (Inicio) → (Compuerta basada en eventos: pentágono)
  - [Catch Mensaje] → Task 1 → (Fin)
  - [Conditional] → Task 2 → (Fin)
  - [Timer] → Task 3 → (Fin)

---

##### Flujo Estructurado

Se recomienda que los caminos que se separan en una decisión exclusiva (**XOR-split**) converjan en un nodo del mismo tipo (**XOR-merge**).

Se puede obviar el nodo (XOR-merge) si todos los flujos de entrada en una convergencia provienen de decisiones exclusivas.

Ejemplo:
- (Inicio verde) → Recibir Pedido → Comprobar Pedido → ¿el pedido es válido? (XOR)
  - Sí → Procesar Pedido → (XOR-merge) → Cerrar Pedido → (Fin rojo)
  - No → Rechazar Pedido → (XOR-merge)

---

##### Compuertas OR (Inclusivas)

Para representar decisiones con **más de una opción correcta** se emplean **nodos inclusivos (OR-split)**.

Se recomienda que los caminos que se separan en una decisión inclusiva (OR-split) converjan en un nodo del mismo tipo (**OR-merge**).

Ejemplo (Sucursal Bancaria):
- (Inicio verde) → Preparar Contrato Base Hipoteca → (OR-split)
  - → Añadir Cláusula A
  - → Añadir Cláusula B
  - (→ ninguno)
  → (OR-merge) → (Fin rojo)

Ejemplo (animado con condiciones C1, C2):
- (Inicio) → (OR-split: C1 → Task 1, C2 → Task 2, defecto → Task 3) → (OR-merge) → (Fin)

---

##### Compuertas AND (Paralelas)

**En una bifurcación paralela (AND-split o fork)** se crea un flujo de secuencia por cada uno de los caminos. Se puede obviar el nodo sustituyéndolo directamente por flujos de secuencia salientes de la actividad anterior a la bifurcación.

**En una unión paralela (AND-join)** se produce la **sincronización** de todos los flujos de secuencia entrantes. La sincronización implica esperar hasta que todos los flujos entrantes lleguen al nodo.

Ejemplo:
- Preparar Resultados → (AND-split: +) → Poner resultados en la Web / Enviar E-Mail con resultados
- Equivalente sin nodo: Preparar Resultados → (dos flechas salientes a ambas tareas)
- (AND-join: +) ← Poner resultados en la Web / Enviar E-Mail con resultados

Ejemplo animado (AND con tres tareas):
- (Inicio) → (AND-split: +) → Task 1 / Task 2 / Task 3 → (AND-join: +) → (Fin)

---

##### Nodo Complejo

Un **nodo complejo** representa decisiones que no se pueden representar con los otros tipos de nodos.

*Por ejemplo, pueden ser usados para combinar un conjunto de decisiones de sincronización en un único nodo de forma más compacta.*

Ejemplo 1 (diagrama de sectores):
- ¿Reportes revisados? → (Nodo Complejo: *) → Reporte del Sector A / B / C / D / E

Ejemplo 2 (Security Clearance Process):
- [Inicio Mensaje] → (AND-split: Initiate Security Checks) → Criminal Record Check [+] / Natural Citizen Check [+] / Credit History Check [+] → (Nodo Complejo: Clearance Checks — *Activates when there is no criminal history and any of the other check is true*) → [Fin Mensaje]

---

#### Objetos de Conexión: Flujos de Secuencia

En los **flujos de secuencia** de un proceso se distinguen tres situaciones:
- **Flujo Normal**: no está en un flujo de control iniciado por un evento situado en el borde de una actividad.
- **Flujo No Controlado**: está en un flujo de control no afectado por una condición o un nodo.
  - Ejemplo: flujo de secuencia entre dos actividades consecutivas.
- **Flujo de Excepción**: está fuera de un flujo normal, ocurre al activarse un evento de excepción (evento intermedio dibujado en el borde de una actividad).

Ejemplo (Flujo normal y no controlado):
- Enviar Factura → Recibir Pago → Aceptar Pago

Ejemplo (Flujo de excepción):
- [Actividad] → [Evento de error en borde: Exception Flow] → [Actividad siguiente]

---

Un **flujo condicional** tiene una condición que debe evaluarse a cierta para seguirlo. (Notación: rombo pequeño en el inicio de la flecha ◇→)

Un **flujo predeterminado** será elegido cuando ninguno de los otros flujos alternativos puede serlo. (Notación: barra diagonal en el inicio de la flecha /→)

Ejemplo (flujo condicional en contexto OR):
- Asegurar Detalles de la Oferta Disponibles → [Flujo Condicional ¿Incluir A?] → Suplemento A → (OR-merge) → ...
- [Flujo de Secuencia Condicional ¿Incluir B?] → Suplemento B → (OR-merge)
- → Contrato Principal → (OR-merge)

---

#### Objetos de Conexión: Flujos de Mensaje

Un **flujo de mensaje** representa el **intercambio de un mensaje entre dos participantes (pools)**.
- Puede conectar con el borde del pool o con actividades o eventos (del tipo adecuado) dentro del pool.

El **orden de intercambio** de mensajes puede ser especificado mediante la combinación de flujos de mensaje y de secuencia.

Ejemplo:
- Pool Cliente: [Flujo de Mensajes] ↔ (Orden / Confirmación)
- Pool Fabricante: (Inicio) → Recibir Orden → Enviar Confirmación → ...

Ejemplo (orden de intercambio con eventos):
- Pool Cont.: [Throw Mensaje] → [Catch Mensaje]
- Pool Cont.: [Catch Mensaje] → [Throw Mensaje]

---

#### Objetos de Conexión: Asociaciones

**Asociación direccional** conectando un objeto de datos con una actividad (como salida) y otra actividad (como entrada):
- [Lista de Admitidos (Objeto de Datos)] ↔ Recibir Lista de Admitidos → Revisar Lista de Admitidos

**Asociación** conectando un *objeto de datos* con un *flujo de secuencia*:
- Enviar Factura → [Flujo] → Hacer Pago
- [Factura (Aprobada)] asociado al flujo

**Flujo de Datos** (representado con líneas azules en el diagrama).

**Asociación de una Anotación de Texto con una Actividad**:
- Publicar Resultados → [Anotación: "Se publican solo los trabajos aceptados"]

---

### 4. Usos de BPMN 2

Los modelos de procesos pueden representar la información a **tres niveles de detalle**:

#### Nivel Descriptivo
- Alto nivel de abstracción (bajo nivel de detalle).
- Útil para analistas de procesos y demás personal de negocio.
- Usando un pequeño sub-conjunto de elementos de BPMN.

Elementos disponibles en nivel Descriptivo:

*Pools and Lanes:* Pool (con Lanes), Pool (collapsed)

*Events:*
- Start Events: None, Timer, Message
- End Events: None, Message, Terminate

*Artefacts:* Data Object, Annotation, Data Store, group

*Gateways:* Exclusive, Parallel

*Activities / Tasks:* Task, User Task, Service Task
*Activities / Sub Processes:* Collapsed Sub-Process [+], Expanded Sub-Process, Call Activity [+]

*Flow:* Sequence Flow, Message Flow, Association

---

#### Nivel Analítico

Todos los elementos del nivel Descriptivo más:

*Events / Start Events:* None, Timer, Message, Signal, Conditional
*Events / Intermediate Events (Catching):* None, Message, Timer, Link, Error, Escalation, Signal, Conditional
*Events / Intermediate Events (Throwing):* Message, Link, Escalation, Signal
*Events / Boundary Intermediate Events (Interrupting, non Interrupting):* Message, Timer, Link, Error, Escalation, Signal, Conditional
*Events / End Events:* None, Message, Terminate, Signal, Error, Escalation

*Gateways:* Exclusive, Parallel, Inclusive, Event Based, Event Based: Start, Event Based: Parallel

*Activities / Tasks:* Task, User Task, Service Task, Send Task, Receive Task, Loop [↺], Multiple Instance [|||]
*Activities / Sub Processes:* Collapsed Sub-Process [+], Expanded Sub-Process, Call Activity [+], Loop [+↺], Multiple Instance [+ |||]

*Artefacts:* Data Object, Data Store, group, Annotation

*Flow:* Sequence Flow, Conditional, Default; Message Flow + Message icon; Association

---

#### Nivel Ejecutable

- Mientras los dos niveles anteriores se centran en elementos visibles, el nivel ejecutable está orientado a lo que se necesita para que los modelos de proceso se puedan ejecutar en un **BPMS**.
- Cada elemento de proceso tiene una serie de **propiedades 'no visibles'** necesarias para que un motor de procesos puede ejecutar BPMN nativo.
  - Ej: características de ciclos en actividades.

Ejemplos de propiedades del metamodelo (diagrama UML):
- «enumeration» MultiInstanceBehavior: None / One / All / Complex
- LoopCharacteristics (from Activities)
- MultiInstanceLoopCharacteristics: isSequential : Boolean, behavior : MultiInstanceBehavior
- Activity: isForCompensation : Boolean, startQuantity : Integer, completionQuantity : Integer
- SubProcess: triggeredByEvent : Boolean
- Task, CallActivity
- InputOutputSpecification
- DataInput: name : String, isCollection : Boolean

---

### 5. BPMN y Minería de Procesos

#### Proceso de Negocio ≠ Modelo Proceso de Negocio

- **Proceso de Negocio**: Intangible. Aunque su ejecución puede dejar evidencias tangibles.
- **Modelo Proceso de Negocio**: Ciertamente tangible. Representación abstracta de un proceso de negocio. Gráfica (u otra).

(Analogía visual: el camino pisado en el césped = proceso de negocio real; el plano del parque = modelo del proceso)

---

#### Uso Clásico de los Modelos de Proceso y Minería de Procesos

- Uso clásico de los modelos de proceso → **Minería de Procesos**

Flujo: process model → ejecución → event log

*Fundamentos de la Minería de Procesos | Ricardo Pérez del Castillo (2019), Curso de Minería y Arqueología de Procesos. Montevideo, Uruguay.*

---

#### Logs de Ejecución

Todo lo realizado en el proceso se registra en **"logs de ejecución"**

Ejemplo de log (adaptado de Dumas et al.):

| ID Caso | ID Evento | Marca Temporal | Actividad | Recurso |
|---------|-----------|---------------|-----------|---------|
| 1 | Ve-1234567890-1 | 2023-05-10 09:10 | Verificar disponibilidad de producto | SYS-A |
| 1 | So-2345678901-1 | 2023-05-10 10:45 | Solicitar producto del almacén | Marta |
| 1 | Co-3456789012-1 | 2023-05-10 11:00 | Confirmar pedido | Luis |
| 1 | Di-4567890123-1 | 2023-05-10 11:20 | Dirección de envío | SYS-B |
| 1 | Fa-5678901234-1 | 2023-05-10 12:05 | Emitir factura | SYS-B |
| 1 | Pa-6789012345-1 | 2023-05-13 08:30 | Recibir pago | SYS-B |
| 1 | En-7890123456-1 | 2023-05-14 09:40 | Enviar producto | Teresa |
| 1 | Ar-8901234567-1 | 2023-05-15 08:00 | Archivar pedido | DMS |
| 2 | Ve-1122334455-2 | 2023-05-11 08:15 | Verificar disponibilidad de producto | SYS-A |
| 2 | Ch-2233445566-2 | 2023-05-11 08:30 | Comprobar materiales | SYS-A |
| 2 | So-3344556677-2 | 2023-05-11 09:00 | Solicitar materia prima | Pablo |
| 2 | Ob-4455667788-2 | 2023-05-12 07:50 | Obtener materia prima | Andrea |
| 2 | Fa-5566778899-2 | 2023-05-13 10:45 | Fabricar producto | SYS-A |
| 2 | Co-6677889900-2 | 2023-05-13 11:10 | Confirmar | ... |

---

#### De Event Logs a Process Model con Process Mining

Flujo:
- **Event Logs** (ERP, CRM) → **Process Mining** (algoritmo) → **Process Model** (lista de actividades: Vendor Creates Invoice, Scan Invoice, Enter in SAP, Book Invoice, Clear Invoice) → **Modelo BPMN** (diagrama con lanes: Reception, Financial Assistant, Accounts Payable, Administrative Manager, Accounting)

---

#### Directly-Follows Graph (DFG)

Ejemplo: Accounts Payable Process — #Invoices: 238,074 — Invoice Value: 1.13B €

Nodos del DFG: Process Start → Vendor Creates Invoice → Scan Invoice → Enter in SAP → Book Invoice → Clear Invoice → Process End
(con arco de retorno: Due Date passed — 344 days; y cancelación: Cancel Invoice Receipt)

Variantes (panel derecho):
- #1: 24.6d (≈40%)
- #2: 30.6d (≈15%)
- #3: 8.6d (≈10%)
- #4: 352.1d (~3%)
- #5: 354.1d
- #6: 364.6d
- #7: 361.6d
- #8: 364.6d
- #9: 363.6d
- others: 64.8d
(Total: 4 variantes principales con 96% de los casos)

---

### Cierre

**¿Preguntas?**

icaballero@dqteam.es / Ismael.Caballero@uclm.es

---

---

## BPMN2_0_Poster_ES.pdf

### BPMN 2.0 — Business Process Model and Notation (Póster de Referencia)

*Traducido por Ildefonso Montero, Luciano García-Bañuelos, Marlon Dumas*
http://bpmb.de/poster

---

### Actividades

**Tarea**
Una Tarea es una unidad de trabajo, el trabajo a realizar. Cuando aparece con el símbolo [+] indica un Subproceso, una actividad que puede ser refinada.

**Transacción**
Una Transacción es un conjunto de actividades relacionadas lógicamente, adhiriéndose a un protocolo transaccional particular.

**Subproceso de Evento**
Un Subproceso de Evento se sitúa en el interior de otro (sub)proceso. Este se activa en la ocurrencia del evento de inicio especificado y mientras el proceso que lo contiene permanezca también activo. El subproceso de evento puede interrumpir o no al proceso que lo contiene.

**Actividad de Llamada**
Una Actividad de Llamada es una referencia a un Subproceso o Tarea definido de forma global que se reutiliza en el proceso actual.

---

#### Tipos de Tarea

Los tipos especifican la naturaleza de la tarea que se desea llevar a cabo:

- Envío
- Recepción
- Tarea de Usuario
- Tarea Manual
- Regla de Negocio
- Invocación de Servicio
- Ejecución de Script

---

#### Marcador de Actividad

Los marcadores especifican el comportamiento particular de las actividades durante su ejecución:

- [+] Subproceso
- ↺ Ciclo
- ||| Instancias Múltiples en Paralelo
- ≡ Instancias Múltiples en Secuencia
- ~ Ad Hoc
- ◄| Compensación

---

### Compuertas

**Exclusiva**
En un punto de bifurcación, selecciona exactamente un flujo de secuencia de entre las alternativas existentes. En un punto de convergencia, la compuerta espera a que un flujo incidente complete para activar el flujo saliente.

Iconos: rombo vacío o rombo con X

**Basada en Eventos**
Esta compuerta siempre será seguida por eventos o tareas de recepción, y sólo activará un flujo saliente dependiendo del evento que ocurra en primer lugar.

Icono: rombo con pentágono doble

**Paralela**
En un punto de bifurcación, todos los caminos salientes serán activados simultáneamente. En un punto de convergencia, la compuerta espera a que todos los flujos incidentes completen antes de activar el flujo saliente.

Icono: rombo con +

**Inclusiva**
En un punto de bifurcación, al menos un flujo es activado. En un punto de convergencia, espera a todos los flujos que fueron activados para activar al saliente.

Icono: rombo con O

**Compleja**
Comportamiento complejo de convergencia/bifurcación no capturado por el resto de compuertas.

Icono: rombo con *

**Exclusiva Basada en Eventos (generadora de instancias)**
En la ocurrencia de uno de los eventos subsecuentes se crea una nueva instancia del proceso.

**Paralela Basada en Eventos (generadora de instancias)**
En la ocurrencia de todos los eventos subsecuentes se crea una nueva instancia del proceso.

---

#### Flujos de Conexión

**Flujo de Secuencia**: define el orden de ejecución entre dos actividades. (→)

**Flujo Condicional**: tiene una condición asociada que permite decidir si el camino será activado o no. (◇→)

**Flujo por Defecto**: camino a seguir si las condiciones de los caminos alternativos evalúan a falso. (/→)

---

### Eventos

Tabla de eventos clasificados por temporalidad (columnas) y tipo/naturaleza (filas):

**Columnas (temporalidad):**
- Inicio: Alto Nivel / Evento Interrumptor de Subproceso / Evento No Interrumptor de Subproceso
- Intermedios: Captura / Adjunto Interruptor / Adjunto No Interruptor / Lanzamiento
- Fin

**Filas (tipo/naturaleza):**

- **Simple (None)**: Eventos sin especificar. Indican puntos de inicio, de fin y situaciones intermedias.
- **Mensaje (Message)**: Recepción y envío de mensajes.
- **Temporal (Timer)**: Puntos en el tiempo, lapsos, límites (timeouts). Pueden ser eventos únicos o cíclicos.
- **Escalable (Escalation)**: Cambio a un nivel más alto de responsabilidad.
- **Condicional (Conditional)**: Reacción a cambios en las condiciones de negocios o integración de reglas de negocio.
- **Enlace (Link)**: Conectores fuera de página. Dos conectores de enlace equivalen a un flujo de secuencia.
- **Error (Error)**: Captura y lanzamiento de errores conocidos con nombre.
- **Cancelación (Cancel)**: Reacción a la cancelación de una transacción / Solicitud de cancelación.
- **Compensación (Compensation)**: Manejo / Solicitud de compensación.
- **Señal (Signal)**: Intercambio de señales entre procesos. Una señal puede ser capturada varias veces.
- **Múltiple (Multiple)**: Captura uno de un conjunto de eventos. Lanza todos los eventos definidos.
- **Paralela Múltiple (Parallel Multiple)**: Captura todos los eventos de un conjunto de eventos en paralelo.
- **Terminación (Terminate)**: Terminación inmediata del proceso.

---

### Contenedores

Los **Contenedores** y los **Compartimentos** representan a las entidades responsables de las actividades en un proceso (p.e. una organización, un rol o un sistema). Las compartimentos pueden anidarse en contenedores y compartimentos.

Tipos:
- Contenedor (Cerrado): caja con nombre en el lado
- Compartimento (cerrado): subdivisión del contenedor con nombre
- Compartimento de instancia múltiple (cerrado): subdivisión para múltiples instancias

El **Flujo de Mensajes** simboliza la información que fluye a través de las organizaciones. Este flujo puede conectarse con compartimentos, actividades o eventos de mensaje.

El **orden de intercambio de mensajes** puede ser especificado mediante la combinación de flujos de mensaje y de secuencia.

---

### Datos

**Dato de Tipo Objeto**: representa información que fluye a través del proceso tales como documentos, correos electrónicos o cartas.

**Almacén**: es un lugar donde el proceso puede leer o escribir datos, p.e. una base de datos. La información en un almacén persiste más allá de la vida de la instancia del proceso.

**Dato de Entrada o Input**: es una entrada externa a todo el proceso. Puede ser leído por una actividad.

**Dato de Salida u Output**: es una variable disponible como resultado del proceso.

**Mensaje**: es utilizado para representar el contenido de una comunicación entre dos participantes.

**Colección de Objetos de Datos**: representa una colección de información, p.e. una lista de artículos.

Iconos: Input (flecha entrante a caja), Tarea, Output (flecha saliente), Almacén (cilindro), Objeto de Datos (hoja doblada), Colección (hoja con símbolo de colección)

---

### Conversaciones

**Comunicación**: define un conjunto de mensajes intercambiados, relacionados entre sí, de forma lógica. Cuando aparece con el símbolo [+] indica una Sub-Conversación, un elemento compuesto de conversaciones.

**Conector de Conversación**: conecta Comunicaciones y Participantes.

**Conector de Conversación Bifurcado**: conecta Comunicaciones y múltiples Participantes.

#### Diagrama de Conversación

Ejemplo:
- Participante B (Compartimento cerrado / Compartimento de instancia múltiple cerrado)
- Comunicación ↔ Conector de Conversación ↔ Participante A
- Subconversación (Comunicación compuesta)

---

### Coreografías

**Tarea de Coreografía**: representa una Interacción (Intercambio de Mensajes) entre dos participantes.

Estructura:
- Participante A (banda superior — iniciador, fondo blanco)
- Nombre de la tarea (banda central)
- Participante B (banda inferior — receptor, fondo gris/sombreado)

**Subproceso de Coreografía**: contiene una coreografía refinada en múltiples interacciones.

**El Indicador de Múltiples Participantes** indica un conjunto de participantes del mismo tipo. (símbolo |||)

#### Diagrama de Coreografía (ejemplo)

- Participante A:
  - [Mensaje de Inicio] → Tarea de Coreografía (A/B) → Tarea de Coreografía (A/B) → Tarea de Coreografía (A/C)
- Participante B / Participante C:
  - [Mensaje de Respuesta] entre participantes

Subproceso de Coreografía (Participante A / B / C) expandido en múltiples tareas de coreografía.

---

#### Diagrama de Colaboración (ejemplo completo del póster)

Contenedor (Expandido) con:

**Compartimento (lane superior):**
- Evento de Inicio por Recepción de Mensaje → (Objeto de Datos) → Compuerta basada en Eventos → Recepción → Subproceso Adhoc [~] → Tarea → [Timer Adjunto] → Tarea Manual → Evento de Fin
- → Subproceso [+] → Evento Condicional de Inicio → Subproceso de evento → Evento Intermedio de Error Adjunto → Evento final con Error
- → Almacén → Subproceso cíclico [↺+] → Evento final con envío de señal
- → Actividad de Llamada → Compuerta Exclusiva → Envío → Compuerta Paralela → Evento Final con envío de Mensaje
- → Evento de Enlace Intermedio → Evento Intermedio paralelo múltiple → Tarea con Instancias Múltiples (en paralelo) [|||]
- → Evento Intermedio Temporal → Evento de Enlace Intermedio → condición [Anotación Textual] [Agrupación]
- → Evento final escalable

Contenedor (Cerrado):
- Flujo de Mensaje ↕

Incluye también:
- Evento Intermedio de Error Adjunto
- Evento Final con envío de señal

---

### Empresas patrocinadoras/colaboradoras del póster

- HPI Hasso Plattner Institut
- camunda (the business process company)
- inubit (integrating your business and IT)
- BPM Offensive Berlin
- SIGNAVIO (simply process)

---

---

## EjercicioBPMN.pdf

### Portada

**Modelado de Procesos de Negocio con BPMN**

**Ejercicio de Modelado con BPMN**

8 Abril 2026

Félix O. García
Felix.Garcia@uclm.es

Universidad de Castilla-La Mancha
Aula Celonis · UCLM — Inteligencia de Procesos
Facultad de Ciencias Sociales y Tecnologías de la Información. Talavera de la Reina. UCLM
Escuela Superior de Informática

Financiado por la Unión Europea NextGenerationEU | Gobierno de España | Plan de Recuperación, Transformación y Resiliencia | Castilla-La Mancha

---

### Proceso de Soporte Técnico — Enunciado Base

Una organización dispone de un **departamento de soporte técnico** encargado de gestionar las solicitudes de asistencia enviadas por los usuarios.

El proceso comienza cuando el departamento de soporte *recibe una solicitud de soporte técnico* enviada por un usuario. Una vez recibida, un miembro del departamento **revisa la solicitud** para comprobar que contiene toda la información necesaria para poder tratar el problema. Tras esta revisión, se debe determinar si la solicitud está completa. Si la solicitud no está completa, el personal de soporte **devuelve la solicitud** al usuario. En este caso, el proceso finaliza con la *solicitud devuelta*.

Si la solicitud está completa, el departamento de soporte procede a **registrar la solicitud** en el sistema de incidencias. Una vez registrada, el personal técnico **evalúa el problema** descrito en la solicitud con el fin de comprender su causa y determinar la solución más adecuada. Después de esta evaluación, el técnico **resuelve el problema** aplicando la solución correspondiente. Finalmente, el departamento de soporte **envía la solución** al usuario, tras lo cual el proceso termina con el problema resuelto.

---

### Celonis Process Modeler — Acceso

Acceso desde Celonis:
- Menú lateral izquierdo → "More" → **"Process Repository"**
- Dentro del repositorio, seleccionar la categoría "Microcredencial Inteligencia Procesos"
- Crear "New Model" dentro del repositorio (nombre: "Ejercicio")

El **Process Modeler** se abre a la derecha con las siguientes herramientas:
- Hand Tool
- Lasso Tool
- Create/Remove Space Tool
- Global Connect Tool
- Start Event (desplegable)
- Intermediate Event (desplegable)
- End Event (desplegable)
- Exclusive Gateway (desplegable)
- Task (desplegable)
- Sub Process (expanded) (desplegable)

Ejemplo de vista inicial del modelador: Pool "Soporte Técnico" con Evento de Inicio "Solicitud Recibida" ya colocado en el canvas.

---

### Ejercicio — Parte 1: Modelo Base con un Solo Pool

**Realizar el modelo BPMN, considerando un solo Pool:**

El canvas de partida muestra:
- Pool con Lane "Soporte Técnico"
- Evento de inicio: "Solicitud Recibida" (círculo simple, sin relleno)

**Solución parte 1:**

Pool: **Soporte Técnico** (un solo lane)

Flujo del proceso:
- (Inicio: Solicitud Recibida) → **Revisar Solicitud** → (XOR: ¿Completa?)
  - **Si (completa)** → **Registrar Solicitud** → **Evaluar Problema** → **Resolver Problema** → **Enviar Solución** → (Fin: Problema Resuelto)
  - **No (incompleta)** → **Devolver al Usuario** → (Fin: Solicitud Devuelta)

---

### Ejercicio — Parte 2: Ampliaciones Incrementales

**Realizar las siguientes ampliaciones al modelo de forma incremental:**

#### Ampliación 1

Se debe representar al usuario que realiza la solicitud y la comunicación de dicho usuario con el proceso de soporte técnico (cubriendo todos los puntos posteriores).

*(Implica añadir un nuevo Pool para el "Usuario" y conectarlo mediante Flujos de Mensaje con el pool de Soporte Técnico.)*

---

#### Ampliación 2

Las tareas relacionadas con la gestión del problema (**Evaluar**, **Resolver** y **Enviar Solución**) son realizadas por un nuevo departamento que se ha creado para tal fin y que se denomina **Departamento de Resolución de Problemas**.

*(Implica añadir un nuevo Lane "Departamento de Resolución de Problemas" dentro del pool de Soporte Técnico, y mover las tareas correspondientes a ese lane.)*

---

#### Ampliación 3

Una vez que el problema ha sido resuelto, antes de enviar la solución, el **Departamento de Resolución de Problemas** debe elaborar un informe, formado por un **contenido básico obligatorio** y luego por **uno, varios o ninguno** de los siguientes apartados:

A. Recomendaciones de uso futuro para mayor durabilidad
B. Propuesta de mejoras en futuras reparaciones

*(Implica modelar la elaboración del informe con: una tarea obligatoria de contenido básico seguida de una compuerta OR/Inclusiva (OR-split) que permite activar opcionalmente los apartados A y/o B, y luego una compuerta OR-merge antes de Enviar Solución.)*

---

#### Ampliación 4

Cuando la solicitud se devuelve al usuario por estar incompleta, pueden ocurrir varios escenarios:

A. Se recibe un mensaje por parte del usuario con la solicitud corregida, en cuyo caso se vuelve a revisar solicitud.
B. El usuario no responde en una semana, en cuyo caso se archiva la solicitud y se finaliza el proceso.

*(Implica modelar tras "Devolver al Usuario": una Compuerta Basada en Eventos (event XOR-split) con dos ramas:*
- *Rama A: [Catch Mensaje del usuario — solicitud corregida] → retorno a "Revisar Solicitud"*
- *Rama B: [Timer — 1 semana sin respuesta] → "Archivar Solicitud" → (Fin: Solicitud Archivada))*

---

### Resumen de la Solución Final Esperada (descripción narrativa)

El modelo BPMN final completo incluye:

**Pools:**
1. **Pool Usuario**: con el proceso del usuario (Enviar Solicitud, recibir respuestas)
2. **Pool Soporte Técnico** (con lanes):
   - Lane **Soporte Técnico**: Recibir Solicitud → Revisar Solicitud → ¿Completa? (XOR)
     - No → Devolver al Usuario → (Compuerta basada en eventos)
       - [Catch Mensaje: solicitud corregida] → retorno a Revisar Solicitud
       - [Timer: 1 semana] → Archivar Solicitud → (Fin: Solicitud Archivada)
     - Si → Registrar Solicitud → (pasa a lane Resolución de Problemas)
   - Lane **Departamento de Resolución de Problemas**: Evaluar Problema → Resolver Problema → Elaborar Informe (contenido básico obligatorio) → (OR-split)
     - → Añadir Recomendaciones de uso futuro (opcional)
     - → Propuesta de mejoras en futuras reparaciones (opcional)
     - (ninguno de los anteriores también válido)
     → (OR-merge) → Enviar Solución → (Fin: Problema Resuelto)

**Flujos de Mensaje:**
- Usuario → Soporte Técnico: Envío de solicitud inicial
- Soporte Técnico → Usuario: Devolución de solicitud (incompleta)
- Usuario → Soporte Técnico: Solicitud corregida (rama A de ampliación 4)
- Soporte Técnico → Usuario: Envío de solución final

---

## Transcripción del vídeo — Sesión 08/04/2026 (Félix O. García)

<!-- Fuente: Int. Procesos.vtt -->

### Introducción y contexto del curso

Al comienzo de la sesión se hizo un breve recordatorio para los asistentes que no pudieron estar en la sesión anterior. En Moodle está disponible toda la información general del curso, incluyendo el vídeo de presentación de la primera sesión y el material de las sesiones uno y dos.

Respecto a la evaluación, el mecanismo principal es un **challenge en equipo** que se presentará en la última sesión del curso. Hay configurados equipos de cuatro personas por defecto (aproximadamente diez equipos) y los alumnos pueden apuntarse libremente en Moodle, donde la tarea estará abierta al menos una semana. Para quienes no puedan participar en equipo, existe una vía alternativa de evaluación basada en algún tipo de test de conocimientos, aunque se recomienda encarecidamente el challenge como mecanismo principal porque permite aplicar los conocimientos de forma práctica. Habrá además una sesión de seguimiento del trabajo grupal en el calendario. El challenge deberá presentarse brevemente en la última sesión ante los compañeros.

La sesión de hoy está dedicada al **modelado de procesos de negocio con BPMN**, dentro de las primeras sesiones del curso orientadas a los fundamentos, para proporcionar el contexto necesario antes de entrar en la minería de procesos y el uso de la herramienta Celonis.

### Presentación del ponente

Félix O. García es catedrático en la Escuela Superior de Informática de Ciudad Real. En su doctorado trabajó en investigación sobre procesos software, especialmente en la parte de modelado y medición, conocimiento que fue ampliando y aplicando al campo de los procesos de negocio. Sus temas de investigación actuales incluyen la sostenibilidad del software y la calidad de productos y procesos. En docencia se centra en Ingeniería del Software, Gestión de Proyectos y Gestión de Procesos. Ha obtenido varias certificaciones profesionales y ha participado en proyectos de transferencia con empresas, destacando una colaboración con el Hospital General de Ciudad Real en la que se modelaron procesos de interés clínico.

### Índice y objetivos de la sesión

El contenido de la sesión cubre: (1) una introducción para contextualizar el modelado de procesos, (2) BPMN 2 como lenguaje estándar de modelado, y (3) la relación entre los modelos de procesos y la minería de procesos.

### 1. Motivación del modelado: Ingeniería de Negocio

La **Ingeniería de Negocio** consiste en aplicar buenas prácticas de ingeniería a la empresa. El modelado es una de esas prácticas fundamentales, junto con el pensamiento sistémico y la automatización. Modelar no es solo hacer dibujos: permite procesar y comunicar mejor la información sobre el funcionamiento de una organización.

Una empresa puede modelarse en múltiples dimensiones: motivación (qué buscamos y por qué), procesos de negocio (quién hace qué y cómo), reglas de negocio (condiciones que deben cumplirse), estructura organizacional, y arquitectura empresarial (visión integral de todos los aspectos). El Object Management Group (OMG) ha estandarizado lenguajes de modelado para cada uno de estos aspectos; el más relevante para este curso es BPMN 2.

Desde el punto de vista del ciclo de vida de los sistemas de información, el enfoque tradicional se centraba en la construcción, implementación y operación. El modelado de procesos implica subir el nivel de abstracción: por encima del diseño de apoyo TIC existe el **diseño de procesos**, y por encima de este la **arquitectura de procesos** (cómo se relacionan los distintos procesos de una organización entre sí).

### 2. BPM y el ciclo de vida de los procesos

El BPM (Business Process Management) es un conjunto de principios, métodos y herramientas para diseñar, analizar, ejecutar y monitorizar procesos de negocio con el objetivo de mejorar su rendimiento continuamente en dimensiones como tiempo, coste, calidad, flexibilidad y sostenibilidad. Es un ciclo que se repite: se diseña, se configura en un BPMS, se ejecuta en la realidad, se recogen indicadores, se detectan oportunidades de mejora y se vuelve a rediseñar.

En particular, esta sesión se centra en la **etapa de diseño y análisis**: modelar y validar los procesos. Validar significa comprobar que el modelo está bien definido, sin cuellos de botella, sin bloqueos ni callejones sin salida, para que pueda llevarse luego a un BPMS que supervise su ejecución correcta.

La idea clave es: tener un buen modelo de proceso es el punto de partida para que ese proceso pueda ser llevado a la práctica, evaluado y mejorado.

Una advertencia recurrente es la frase de Bill Gates: automatizar un proceso ineficiente magnifica la ineficiencia. Por tanto, antes de automatizar conviene definir bien el proceso.

### 3. BPMN 2 — El lenguaje estándar

Los **diagramas BPMN** son representaciones basadas en flujos de trabajo de los modelos de procesos de negocio. BPMN está diseñado para una audiencia amplia: desde estrategas y analistas de negocio hasta ingenieros de procesos, arquitectos de sistemas e ingenieros de software. Su ventaja es que sirve como lenguaje común entre personal técnico y no técnico. No es un lenguaje técnico específico (como UML lo es para el software): está pensado para gente de negocio pero también debe ser entendible por perfiles TIC.

Con aproximadamente el 20% de los elementos de BPMN se puede modelar el 80% de los procesos. El objetivo de la sesión es que los asistentes dominen ese subconjunto descriptivo suficiente para entender y diseñar modelos BPMN, y que tengan el contexto necesario para conectar con la minería de procesos.

#### 3.1 Tipos de diagramas BPMN

BPMN distingue cuatro tipos de diagramas:

- **De proceso (Orquestación):** representa el interior de un único proceso, siguiendo una partitura: hay un ritmo, unos pasos y se van cumpliendo en orden.
- **De colaboración:** cuando intervienen varios procesos que interactúan entre sí mediante mensajes. La metáfora es la coreografía: cada proceso lleva su propia orquestación, pero debe sincronizarse con los demás a través del intercambio de mensajes.
- **De coreografía:** enfatiza la interacción entre participantes externos.
- **De conversación:** representa conjuntos de mensajes intercambiados entre participantes.

La sesión se centra en los diagramas de proceso y de colaboración, que son los más utilizados.

#### 3.2 Elementos principales de BPMN

BPMN es un grafo cuyos elementos se dividen en:

**Objetos de flujo** (nodos del grafo):
- Eventos (círculos)
- Actividades (rectángulos)
- Compuertas o nodos de decisión (rombos)

**Objetos de conexión** (arcos del grafo):
- Flujos de secuencia (flecha continua con punta rellena): definen el orden de ejecución dentro de un proceso.
- Flujos de mensaje (línea discontinua con punta hueca): representan la comunicación entre pools distintos.
- Asociaciones (línea punteada): conectan objetos de datos con actividades u otros elementos.

**Participantes:**
- Contenedor o Pool: contiene un proceso. Puede representar una unidad organizativa, una organización externa o un sistema. Un pool externo o de caja negra muestra que no interesa modelar su interior, solo la comunicación con él.
- Compartimento o Lane: divide un pool en áreas de responsabilidad (rol, departamento, lugar físico…). Las tareas situadas en un lane están asociadas a esa responsabilidad.

**Datos:** objetos de datos, almacenes de datos y mensajes. BPMN no está pensado para modelar datos en detalle, pero permite indicar qué datos relevantes afectan al proceso.

**Artefactos:** grupos y anotaciones de texto (se recomienda usarlos solo cuando sea estrictamente necesario, pues pueden complicar el diagrama).

#### 3.3 Actividades: Tareas y Subprocesos

Una **tarea** es una actividad atómica. Se recomienda nombrarlas con la estructura verbo + sustantivo (p. ej., "Enviar Factura", "Revisar Solicitud"). Hay que evitar nombres genéricos como "Procesar Datos".

BPMN permite categorizar las tareas con un icono especial que indica su naturaleza:
- **Envío:** envía un mensaje a otro pool (sobre cerrado).
- **Recepción:** espera un mensaje de otro pool (sobre abierto).
- **De Usuario:** tarea realizada por un humano asistido por una aplicación (formulario).
- **Manual:** tarea sin soporte informático (p. ej., trasladar físicamente a un paciente).
- **Regla de Negocio:** un motor de reglas recibe datos, aplica las reglas y devuelve el resultado.
- **Invocación de Servicio:** llamada a un software externo.
- **Ejecución de Script:** ejecución de un fragmento de código por el motor de procesos.

No es obligatorio categorizar las tareas, pero hacerlo enriquece el modelo y es imprescindible si se quiere llevarlo a un BPMS ejecutable.

Un **subproceso** es una actividad compuesta que contiene otro proceso en su interior. Se puede representar colapsado (con el símbolo +) o expandido. Los subprocesos permiten crear **jerarquías de procesos**. Hay que tener cuidado con el nivel de descomposición elegido.

**Marcadores de actividad** (aplicables tanto a tareas como a subprocesos):
- **Ciclo (↺):** la actividad se repite secuencialmente mientras se cumpla una condición (WHILE o UNTIL). En procesos ejecutables hay que definir el criterio de repetición. Los ciclos también se pueden representar con flujos de secuencia y compuertas de retorno.
- **Instancias múltiples en paralelo (|||):** varias instancias de la actividad se ejecutan simultáneamente. El número de instancias se determina antes de iniciar (p. ej., si llegan 7 informes, se lanzan 7 instancias en paralelo). La diferencia con el ciclo es que aquí todas las instancias coexisten a la vez en lugar de ejecutarse una detrás de otra.
- **Instancias múltiples en secuencia (≡):** igual que el anterior pero las instancias se ejecutan una tras otra.
- **Ad-Hoc (~):** el orden de las actividades internas no importa. Útil para procesos poco estructurados (p. ej., escribir un capítulo de libro). No es lo más habitual en BPMN, que está orientado a procesos estructurados.
- **Compensación (◄|):** permite deshacer trabajo ya realizado cuando surge una excepción (p. ej., cancelar una transacción).

#### 3.4 Eventos

Los eventos representan cosas que ocurren en un proceso. Son uno de los elementos más complejos de BPMN por su variedad.

**Clasificación por temporalidad:**
- **De inicio:** inician el flujo. No pueden tener flujos de secuencia entrantes. Se representan con un círculo de trazo simple.
- **Intermedios:** ocurren entre el inicio y el fin. Se representan con un círculo de trazo doble.
- **De fin:** finalizan el flujo. No pueden tener flujos de secuencia salientes. Se representan con un círculo de trazo grueso. Puede haber varios eventos de fin en un mismo proceso, uno por cada estado final posible.

**Clasificación por función (intermedios):**
- **De captura (catch):** el flujo se interrumpe hasta que ocurre el disparador del evento (icono blanco). Implican tiempos de espera.
- **De lanzamiento (throw):** el evento se dispara automáticamente al llegar a él (icono relleno).
- **De borde interruptor:** interrumpe la actividad en cuyo borde aparece y desvía el flujo a un camino de excepción.
- **De borde no interruptor:** lanza un flujo de excepción en paralelo sin interrumpir la actividad principal.

**Tipos de evento por naturaleza (los más habituales en nivel descriptivo son mensaje y timer):**
- **General (None):** evento sin tipo específico.
- **Mensaje:** recepción o envío de mensajes entre pools. Un evento de inicio de mensaje se dispara cuando llega el mensaje. Un evento de fin de mensaje envía un mensaje al terminar.
- **Timer:** instantes, intervalos o límites de tiempo. Un timer de inicio lanza el proceso periódicamente (p. ej., cada viernes). Un timer intermedio establece un tiempo de espera o timeout.
- **Condicional:** se dispara cuando una condición externa se vuelve verdadera (p. ej., "cuando las acciones caigan un 15%").
- **Señal:** intercambio de señales entre procesos. Una misma señal puede capturarse varias veces.
- **Error:** captura o lanzamiento de errores conocidos.
- **Enlace (Link):** conectores fuera de página; permiten continuar un flujo en otra parte del diagrama.
- **Terminación:** terminación inmediata del proceso.
- **Múltiple / Paralelo Múltiple:** captura uno o todos de un conjunto de eventos.

**Compuerta basada en eventos:** el camino elegido depende de qué evento ocurra primero (race event). Es habitual combinarla con un timer y un evento de mensaje: si en x días no llega el mensaje esperado, se toma el camino del timer.

Un ejemplo avanzado mostrado en la sesión combina un subproceso de reporting con una compuerta basada en eventos (mensaje de confirmación vs. timer de 4 días), y un evento de señal en el borde del subproceso que, si se activa, interrumpe el proceso normal y desvía el flujo a un manejador de excepciones.

#### 3.5 Compuertas (nodos de decisión)

Las compuertas controlan el flujo de secuencia. Existen compuertas de bifurcación (split) y de convergencia (merge/join). La buena práctica es estructurarlas: abrir con una compuerta y cerrar con otra del mismo tipo.

- **Exclusiva (XOR):** solo se sigue uno de los caminos alternativos. En el split, la condición (o datos) determina qué camino se toma; el camino por defecto (marcado con una rayita diagonal) se activa cuando ninguna condición se cumple. En el merge, basta con que llegue un token para continuar. Puede ser basada en datos o basada en eventos.
- **Paralela (AND):** en el split, todos los caminos se activan simultáneamente. En el join, se espera a que lleguen tokens de todos los caminos antes de continuar (sincronización total).
- **Inclusiva (OR):** en el split, se activan los caminos cuyas condiciones sean verdaderas (puede ser uno o varios). En el merge, se espera solo a los caminos que se activaron. El merge sabe cuántos tokens debe esperar porque sabe qué ramas se abrieron.
- **Basada en Eventos:** similar a la exclusiva, pero la elección depende de qué evento ocurre primero.
- **Compleja (*):** permite definir un comportamiento de convergencia o bifurcación personalizado que no encaja en los tipos anteriores. Por ejemplo, activar el merge cuando lleguen 2 de 3 tokens posibles.

#### 3.6 Flujos de conexión

- **Flujo normal:** el más habitual, conecta actividades en secuencia.
- **Flujo condicional:** lleva un rombo pequeño en el origen; se activa solo si se cumple la condición.
- **Flujo predeterminado:** lleva una rayita diagonal; se activa cuando ningún otro flujo condicional lo hace.
- **Flujo de excepción:** sale del borde de una actividad asociado a un evento de excepción.

Los flujos de mensaje solo se usan para comunicaciones entre pools distintos. Dentro del mismo pool, la comunicación se realiza siempre con flujos de secuencia.

Las asociaciones permiten conectar objetos de datos con tareas (para indicar qué datos entran o salen) o anotaciones de texto con elementos del diagrama.

#### 3.7 Niveles de uso de BPMN

- **Descriptivo:** subconjunto básico de elementos, comprensible para personal de negocio. Permite modelar la gran mayoría de los procesos. Este es el nivel trabajado en la sesión.
- **Analítico:** incluye todos los elementos descriptivos más tipos adicionales de eventos, compuertas y marcadores de actividad. Requiere perfil de analista de procesos.
- **Ejecutable:** orientado a introducir el modelo en un BPMS para su ejecución. Requiere añadir propiedades no visibles (código de scripts, parámetros de ciclos, etc.) y perfil TIC.

### 4. Beneficios del modelado de procesos

En el debate surgido durante la sesión, los asistentes señalaron que el beneficio tangible del modelado está en varios planos:

- **Definición explícita del proceso:** sin un modelo explícito es imposible saber quién hace qué, a quién va dirigida una aplicación o qué tiene que hacer. En la administración pública, por ejemplo, la existencia de estos mapas reduciría ineficiencias y facilitaría el desarrollo de aplicaciones.
- **Conformidad y control:** si el proceso está ejecutado en un BPMS, el sistema garantiza que la gente siga exactamente ese proceso (conformidad del 100%). Sin BPMS, la minería de procesos permite descubrir si las trazas reales son conformes al proceso deseado.
- **Mejora continua:** modelar y ejecutar un proceso, recoger indicadores y detectar desviaciones es la base del ciclo de mejora continua.
- **Comunicación organizacional:** el modelo ayuda a los distintos roles a entender su papel en el contexto global del proceso. En el proyecto con el Hospital General de Ciudad Real, simplemente ver el diagrama conjunto ayudó a médicos, enfermería y farmacia a entender mejor su contribución al proceso global.
- **Eficiencia:** la estandarización y repetición que implica un proceso bien definido derivan en eficiencia operativa.

El ponente destacó que muchas organizaciones tienen sus procesos no definidos, insuficientemente definidos o definidos solo de forma textual. El primer paso es definirlos explícitamente; si no es posible hacerlo de partida, la minería de procesos permite descubrirlos a partir de los logs de ejecución de los sistemas informáticos.

### 5. Relación entre modelos de procesos y minería de procesos

La distinción clave es: el **proceso de negocio** es intangible (existe aunque no haya un modelo) y el **modelo de proceso** es su representación abstracta.

En el enfoque clásico, el flujo es: modelo de proceso → ejecución → event log. La minería de procesos trabaja en el sentido inverso o complementario: a partir de los **logs de ejecución** (registros de ERP, CRM u otros sistemas) extrae información sobre lo que está ocurriendo realmente en el proceso y puede:
- **Descubrir** un modelo del proceso real.
- **Analizar variantes** y rutas de ejecución.
- **Verificar conformidad:** comparar la ejecución real con el modelo deseado para detectar desviaciones.
- **Mejorar:** identificar ineficiencias para proponer un proceso ideal.

La representación típica utilizada en minería de procesos es el **Directly-Follows Graph (DFG)**, que muestra los distintos caminos de ejecución a partir de los datos del log, con una sintaxis diferente a BPMN pero conceptualmente similar.

En este curso, el punto de partida no es el modelo sino el log: se partirá de la información de ejecución real de un proceso para, mediante analítica avanzada y herramientas como Celonis, descubrir, analizar y mejorar los procesos.

### 6. Ejercicio práctico con el modelador de Celonis

Al finalizar la parte teórica se presentó el ejercicio de modelado disponible en Moodle (voluntario). El proceso a modelar es un sistema de soporte técnico descrito en el documento de ejercicio (el mismo recogido en el PDF EjercicioBPMN).

Para acceder al modelador de Celonis: desde el portal de Celonis, menú lateral → "More" → "Process Repository" → seleccionar la categoría del curso → activar "Edit Mode" (esquina superior derecha) → "New Model" → "Process Modeler". El modelador es intuitivo: se arrastran elementos al lienzo, se conectan tocando el elemento anterior, y se hace doble clic para renombrarlos. Los modelos se pueden exportar como archivos .bpmn (XML) e importar entre diferentes herramientas.

El ejercicio parte de un proceso base ya modelado en la primera transparencia y pide una serie de ampliaciones incrementales. La solución se publicará en Moodle días después. El archivo .bpmn resultante puede subirse como entrega opcional a una tarea de Moodle.

La próxima sesión será impartida por Ricardo, quien explicará la introducción a Process Mining. Posteriormente Eugenio abordará la herramienta Celonis en profundidad.
