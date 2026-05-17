# Bloque 04 — Inteligencia de Procesos con Celonis
<!-- Contenido extraído automáticamente de los PDFs de esta carpeta para uso de agentes de AI -->

---

## UCLM Clase 15 Abril (Sesion 4)

### Portada

**Sesión 4: Process Discovery & Conformance**

Microcredencial subvencionada en Inteligencia de Procesos

Eugenio Hernández, Lead Partner Manager, Academic Alliance
Abril 2026

---

### Mi Camino a Celonis

**Eugenio Hernández Gómez**

- Email: E.Hernandez-Gomez@celonis.com
- Ubicación: Madrid, Spain
- Idiomas: English, Spanish
- LinkedIn: www.linkedin.com/in/eugeniohg

**Formación académica**

- Licenciatura en ADE en la Universidad de Extremadura (España, 2011)
- Máster en Rel. Internacionales en la Universidad de Guadalajara (Mexico, 2015)

**Carrera profesional**

| Periodo           | Organización                  | Departamento               |
| ----------------- | ----------------------------- | -------------------------- |
| 2011-13 / 2015-17 | University of Derby (UK)      | International Department   |
| 2017-20           | University of Nottingham (UK) | International Partnerships |
| 2021-             | Celonis                       | Academic Alliance          |

**Celonis Academic Alliance**

- Enseñanza de Process Mining & Intelligence en universidades
- Apoyo a profesores en la enseñanza de la asignatura
- Enlaces de consultoras y clientes de Celonis con el mundo académico
- Apoyo a alumnos a encontrar trabajos relacionados con Process Mining & Intelligence

---

### Sesiones con Eugenio

| #   | Date     | Title                          | Details                                                                                       |
| --- | -------- | ------------------------------ | --------------------------------------------------------------------------------------------- |
| 4   | 15 Abril | Process Mining Aplicado        | Process Mining discovery / Process Mining conformance                                         |
| 5   | 20 Abril | Process Mining front & backend | Construcción de modelos de datos con Celonis / Construcción de dashboards básicos con Celonis |
| 6   | 22 Abril | Lanzamiento del reto           | Explicación del reto / Cómo colaborar en grupo en los entornos Celonis                        |
| …   |          |                                |                                                                                               |
| 9   | 6 Mayo   | Futuro de Process Mining       | AI Agents / Action Flows / Object-centric                                                     |

---

### Sesión 4: Process Discovery & Conformance — Índice

01. Breve resumen
02. ¿Por qué Celonis?
03. Process Discovery
04. Process Conformance

---

### 01 — Breve resumen: Process Mining en resumen

Las **actividades del mundo real** quedan registradas en los **sistemas de gestión** (CRM, ERP, SCE, etc.) a través de distintos pasos del proceso (por ejemplo: Create Sales Order → Schedule Sales Order → Deliver Sales Order → Notify Client → Invoice Sales Order).

Esos sistemas generan **datos de proceso (Event Logs)**, que son tablas con registros de eventos como:

| Timestamp inicio | Timestamp fin    | Actividad                           | Caso | Usuario              | Rol               |
| ---------------- | ---------------- | ----------------------------------- | ---- | -------------------- | ----------------- |
| 7/14/2011 6:20   | 7/14/2011 6:20   | Authorize Client's Invoice Payment  | 748  | Tina Janssens        | Financial Manager |
| 7/14/2011 6:38   | 7/14/2011 6:52   | Pay Invoice                         | 748  | Annemie Van Ginneken | Financial Manager |
| 11/20/2017 0:20  | 11/20/2017 0:29  | Create Inquiry Request              | 152  | Karin Gielen         | RES               |
| 11/20/2018 23:11 | 11/20/2017 23:18 | Analyze Inquiry Request             | 152  | Jef Konings          | RES Manager       |
| 11/20/2017 23:20 | 11/20/2017 23:24 | Create Inquiry Proposal RES Manager | 152  | Rudy Schrawen        | RES Manager       |
| 11/23/2017 6:28  | 11/23/2017 6:49  | Analyze Inquiry Proposal            | 152  | Kris Cassauwers      | Purchasing Agent  |
| 11/23/2017 7:38  | 11/23/2017 7:45  | Amend Inquiry Proposal              | 152  | Jef Konings          | RES Manager       |

Con esos datos, la herramienta de Process Mining genera una **profundización en los procesos** (visualización del flujo real).

---

### Event log data

An event log stores the data that is required for Process Mining. At the minimum, the event log covers three columns: case ID, activity name, timestamp. There may be other optional columns.

**Conceptos clave:**

- **Case ID**: Indicates which process instance the event belongs to. A case usually consists of multiple events.
- **Activity**: Describes the action that is captured by the event.
- **Timestamp**: Indicates the time when the event took place.
- **Trace**: A sequence of events, ordered by their timestamps, that belong to the same case.
- **Variant**: The traces of all the different cases with the same activity sequence.

Based on van der Aalst (2016)

**Ejemplo de event log (Purchase to Pay):**

| Order No. | Activity                      | Time                 | User         | Quantity |
| --------- | ----------------------------- | -------------------- | ------------ | -------- |
| 10001     | Create purchase order         | 01-01-2009, 8:35 am  | Sara Jones   | 1        |
| 10001     | Print and send purchase order | 03-01-2009, 12:13 am | Sara Jones   | 1        |
| 10001     | Goods receipt                 | 07-01-2009, 07:01 am | Pete Scott   | 1        |
| 10001     | Scan invoice                  | 09-01-2009, 2:00 pm  | Sara Jones   | 1        |
| 10001     | Book invoice                  | 10-01-2009, 10:30 am | Carol Hope   | 1        |
| 10002     | Create purchase requisition   | 02-02-2009, 1:17 pm  | John Farmer  | 15       |
| 10002     | Create purchase order         | 04-02-2009, 9:15 am  | Sara Jones   | 15       |
| 10002     | Print and send purchase order | 07-02-2009, 4:41 pm  | Sara Jones   | 15       |
| 10002     | Goods receipt                 | 27-02-2009, 6:53 am  | Frank Miller | 15       |
| 10002     | Scan invoice                  | 28-02-2009, 1:00 pm  | Sara Jones   | 15       |
| 10002     | Book invoice                  | 13-03-2009, 11:59 am | Carol Hope   | 15       |
| 10003     | Scan invoice                  | 13-04-2009, 10:00 am | Sara Jones   | 23       |
| 10003     | Create purchase order         | 17-04-2009, 3:47 pm  | Sara Jones   | 23       |
| 10003     | Print and send purchase order | 17-04-2009, 5:30 pm  | Carol Jope   | 23       |
| 10003     | Goods receipt                 | 27-04-2009, 4:23 pm  | Pete Scott   | 23       |
| 10003     | Book invoice                  | 30-04-2009, 8:50 am  | Sara Jones   | 23       |
| …         | …                             | …                    | …            | …        |

Las columnas mínimas obligatorias son: **Case ID**, **Activity name**, **Timestamp**. Otras columnas opcionales: Resource, Other data.

---

### 02 — ¿Por qué Celonis?

#### Celonis Named a Leader in 2025 Gartner® Magic Quadrant™ for Process Mining Platforms

Celonis is named a Leader in the 2025 Gartner® Magic Quadrant™ for Process Mining Platforms.

Celonis again placed furthest on Completeness of Vision and highest on Ability to Execute.

Source: 2025 Gartner Magic Quadrant for Process Mining Platforms

Empresas en el cuadrante (referencia, posicionamiento a diciembre 2024):

- Leaders: Celonis, Apromore, SAP Signavio, ARIS (Software GmbH), UiPath, IBM, Pegasystems, MEHRWERK
- Challengers: Microsoft, Appian, ServiceNow, ABBYY
- Niche Players: iGrafx, Proxverse, Decisions, QPR Software

#### The Celonis Platform

La plataforma Celonis se estructura en las siguientes capas (de abajo a arriba):

- **Data Sources**: Structured (SAP, Oracle, Salesforce), Semi-Structured (PDF, email, CSV), Unstructured (video, documentos, pantallas)
- **Data Core / Data Infrastructure**: Capa de infraestructura de datos
- **Process Intelligence Graph**: Grafo de inteligencia de procesos
- **Digital Twin con AI**: Gemelo digital con inteligencia artificial
- **MCP enabled APIs**: APIs habilitadas para MCP
- **Capas de uso**: ANALYZE / DESIGN / OPERATE
- **BUILD EXPERIENCE**
- **Actores**: AI AGENTS — PEOPLE — AUTOMATIONS
- **Resultado**: AI-driven operations combining COMPOSABLE SOLUTIONS, AI AGENTS, PEOPLE, AUTOMATIONS

#### ¡Empieza ahora mismo! — Accede a la Licencia Académica de Celonis

1. Regístrate gratis con tu dirección de correo electrónico académico.
2. Abre el correo electrónico de invitación y completa el registro como ESTUDIANTE.
3. ¡Accede a tu cuenta académica y comienza a explorar!

URL: https://signup.celonis.com/

Paquetes disponibles en la cuenta académica:
- 1_Welcome to Celonis
- 2_Pizzeria Mamma Mia
- 3_Pizzeria Carbon Emissions – large data…
- 4_Purchase-to-Pay
- 5_Order-to-Cash
- 6_Accounts Payable
- 7_Accounts Receivable
- Accounts Receivable Execution App

---

### 03 — Process Discovery

#### Técnicas de Process Mining

- **Discovery** – descubre cómo los procesos son ejecutados, extrayendo información de los event logs. → Genera un modelo teórico a partir de la realidad de los procesos.
- **Conformance checking** – compara el proceso 'as-is' (real) de la información extraída con el modelo 'to-be' (ideal). → Compara realidad y modelo.
- **Enhancement** – mejora del proceso tomando elementos de discovery and conformance. → Mejora el modelo original.

Based on van der Aalst (2016)

#### Ejemplos de Oportunidades para mejorar nuestros procesos

**Evento del proceso**: Un evento del proceso tiene lugar, falta o se repite.

Ejemplo: En el flujo de Procurement (Start) → Create Purchase Order Requisition → Create Purchase Order Item → Send Purchase Order → [Change Price] → Record Goods Receipt, aparece una actividad inesperada "Change Price" intercalada.

**Secuencia del proceso**: Una actividad del proceso se ejecuta en un orden incorrecto al esperado.

Ejemplo: En el flujo de Procurement, "Record Invoice Receipt" aparece en una posición incorrecta (después de Record Goods Receipt en lugar de antes).

**Duración entre eventos**: El tiempo que toma entre actividades es muy elevado o muy bajo.

Ejemplo: Entre "Create Purchase Order Requisition" y "Create Purchase Order Item" hay **36 days** de espera.

**Automatización**: El ratio de automatización para una actividad se puede mejorar.

Ejemplo:
- Create Purchase Order Req: 87% (automation)
- Create Purchase Order Item: 22% (automation) — destacado en azul como área de mejora
- Send Purchase Order: 69% (automation)

**Actividad específica del proceso**: Un patrón o KPI específico de tu proceso.

Ejemplo (ESG Score):
- Create Purchase Order Req: 30 (ESG Score)
- Create Purchase Order Item: N.A. (ESG Score)
- Send Purchase Order: N.A. (ESG Score)
- Record Goods Receipt: 44 (ESG Score)

#### Demo — Celonis Platform Discovery

(Diapositiva de demo en vivo de la plataforma Celonis — Discovery)

---

#### Ejercicios: PURCHASE TO PAY — Variant Explorer sheet

**Pregunta 1. ¿Cuántas actividades tiene la variante más común?**
- a. 6
- b. 7
- c. 8
- d. 9

**Pregunta 2. ¿Cuántas variantes diferentes existen?**
- a. 1
- b. 38
- c. 64
- d. 655

**Pregunta 3. ¿Qué características tiene la decimoséptima variante más común?**
- a. Hay un cambio de cantidad ('quantity change') después de que la petición de adquisición (purchase requisition) se haya creado
- b. Hay un bloqueo ('block') de la orden de compra ('purchase order') después de que la orden se imprime y se envía.
- c. Se bloquea el pago y justo después se elimina el bloqueo ('payment block' y 'payment block removed').
- d. Hay un cambio de divisa ('currency change') después de que la orden se imprime y se envía.

**¿Cuántas variantes existen cuando hay cambios de precio?**
- a. 1
- b. 3
- c. 68
- d. 655

---

#### Ejercicios: PURCHASE TO PAY — 'Overview' sheet

**Pregunta 5. Observa los pedidos sin solicitud de compra. ¿Cuál es el principal proveedor en cuanto a valor neto?**
- a. IDES Consumer Products
- b. C.E.B. Barcelona
- c. Tiefland Glass AG
- d. Unisono AG

**Pregunta 6. Analiza el proveedor Unisono. Observando el número de pedidos y el valor neto, ¿qué te llama la atención?**
- a. Hay un pico inusual en el valor neto en septiembre de 2016
- b. El número de pedidos (PO items) disminuye conforme pasa el tiempo, siendo diciembre de 2016 el mes con el valor neto de pedido más bajo
- c. Hay una gran acumulación de compras hacia finales de año, con un pico en el valor neto de los pedidos en noviembre de 2016

---

### 04 — Process Conformance

#### Conformance Checking

El **Conformance Checking** compara:

- **As-is Process** (Observed behavior) — el proceso real ejecutado
- **To-be Process** (Model behavior) — el modelo ideal o deseado
- La pregunta clave: **How does it differ?**

Conformance Checking is a powerful methodology to see whether the **real as-is process** matches the **desired behavior**. It is of high importance for organisations that want to make sure that their processes are executed as planned.

El Conformance Checking permite determinar:

- **What** the deviations are
- Find **where** the deviations happen
- How **severe** the deviations are
- What are the **causes** of it

#### BPMN Model

BPMN models are visual representations of business processes, using **symbols to show tasks, events, decisions, and flows**. They illustrate how activities are performed, decisions made, and events trigger actions.

**EVENTS:**
- Start Event (círculo vacío)
- End Event (círculo con borde grueso)

**GATEWAYS:**
- X — Exclusive (XOR): Exactly one outgoing path
- + — Parallel (AND): All paths must be completed
- O — Inclusive (OR): One or more outgoing paths

#### Conformance Checking — Ejemplos prácticos

**Modelo de referencia:**
Start → Create Purchase Order → [Parallel gateway] → {rama 1: [XOR] → Pay order / Receive invoice → [XOR]} + {rama 2: [XOR] → Receive goods → [XOR]} → [Parallel join] → Close → End

**Ejemplo 1 — Variante: Create purchase order → Pay order → Receive Invoice → Receive goods → Close**
- ¿Es conforme? **SÍ** (marca de verificación azul en "Create purchase order")

**Ejemplo 2 — Variante: Create purchase order → Pay order → Close**
- ¿Es conforme? **SÍ** (marca de verificación azul en "Create purchase order" — la rama de Receive invoice/goods es opcional por el gateway XOR)

**Ejemplo 3 — Variante: Pay order → Receive goods → Close**
- ¿Es conforme? **NO** (X roja en "Pay order" — falta la actividad obligatoria "Create Purchase Order" al inicio)

#### Process Adherence Manager (PAM)

A tool within Celonis that serves as the backbone to **steer processes in the right way** – efficient, safer, and aligned with company goals.

PAM enables users to **identify value** opportunities by comparing their event data against a "should-be" process model in a guided way.

---

### Thank you.

---
---

## UCLM Clase 20 Abril (Sesion 5)

### Portada

**Sesión 5: Process Mining front & back end**

Microcredencial subvencionada en Inteligencia de Procesos

Eugenio Hernández, Lead Partner Manager, Academic Alliance
Abril 2026

---

### Sesiones con Eugenio

| #   | Date     | Title                          | Details                                                                                       |
| --- | -------- | ------------------------------ | --------------------------------------------------------------------------------------------- |
| 4   | 15 Abril | Process Mining Aplicado        | Process Mining discovery / Process Mining conformance                                         |
| 5   | 20 Abril | Process Mining front & backend | Construcción de modelos de datos con Celonis / Construcción de dashboards básicos con Celonis |
| 6   | 22 Abril | Lanzamiento del reto           | Explicación del reto / Cómo colaborar en grupo en los entornos Celonis                        |
| …   |          |                                |                                                                                               |
| 9   | 6 Mayo   | Futuro de Process Mining       | AI Agents / Action Flows / Object-centric                                                     |

---

### Session 3. Process Mining back and front end — Índice

01. Recap Sesión 3
02. Ingesta de datos en Celonis
03. Construcción de dashboards con Celonis
04. Q&A

---

### Process Mining at a Glance

Las **actividades del mundo real** quedan registradas en los **sistemas de soporte** (System Support): CRM, ERP, SCE, MES, ERP, para pasos como Create Sales Order → Schedule Sales Order → Deliver Sales Order → Notify Client → Invoice Sales Order.

Esos sistemas generan **datos de proceso (Event Logs)**:

| Timestamp inicio | Timestamp fin    | Actividad                           | Caso | Usuario              | Rol               |
| ---------------- | ---------------- | ----------------------------------- | ---- | -------------------- | ----------------- |
| 7/14/2011 6:20   | 7/14/2011 6:20   | Authorize Client's Invoice Payment  | 748  | Tina Janssens        | Financial Manager |
| 7/14/2011 6:38   | 7/14/2011 6:52   | Pay Invoice                         | 748  | Annemie Van Ginneken | Financial Manager |
| 11/20/2017 0:20  | 11/20/2017 0:29  | Create Inquiry Request              | 152  | Karin Gielen         | RES               |
| 11/20/2018 23:11 | 11/20/2017 23:18 | Analyze Inquiry Request             | 152  | Jef Konings          | RES Manager       |
| 11/20/2017 23:20 | 11/20/2017 23:24 | Create Inquiry Proposal RES Manager | 152  | Rudy Schrawen        | RES Manager       |
| 11/23/2017 6:28  | 11/23/2017 6:49  | Analyze Inquiry Proposal            | 152  | Kris Cassauwers      | Purchasing Agent  |
| 11/23/2017 7:38  | 11/23/2017 7:45  | Amend Inquiry Proposal              | 152  | Jef Konings          | RES Manager       |

Con esos datos se generan **Process Insights** (visualización del flujo real con pesos y tiempos).

---

### 02 — Ingesta de datos en Celonis

#### When is the data ready for process mining?

Minimum requirements for your data to be process mining ready:

| Campo                 | Descripción                                                                                                                                                                                                            | Ejemplo                                                        |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| **Unique Identifier** | Represents an identifier that uniquely follows the **case** from **start-to-end** of the process. Across systems the identifier can be in **different format**, but it should be possible to **link their relations**. | ID: Case ID – For each Job – Unique Identifier                 |
| **Activity Name**     | Represents the **Activity** that is **executed** in at a particular time. One process can **contain dozens of different activities** that characterize it.                                                             | Activity: Job Create, Stock Movement, Appointment Create, etc. |
| **Timestamp**         | Represents the **date and time** at which the **activity** has been **completed**. This process data is usually found in **transaction tables, change tables, workflow history tables**, etc.                          | Executed on: 2020-09-09 14:23:03                               |

#### What are the challenges with the data?

- Finding the data
- Extracting the data
- Understand the meaning
- Dealing with quality problems
- Scalability
- Picking a case identifier

Fuentes de datos habituales (con cientos de sistemas y miles de tablas): Salesforce, ServiceNow, Oracle, Infor, SAP, Microsoft.

#### Quality Check! Can you spot some issues?

**Tabla de event log (izquierda):**

| Case ID | Time           | Activity                  |
| ------- | -------------- | ------------------------- |
| 12      | 06.15.18 09:37 | Order by phone            |
| 12      | 06.15.18 09:53 | Start baking pizza        |
| 12      | 06.15.18 09:54 | Baking pizza ready        |
| 12      | 06.15.18 09:55 | Plan route                |
| 12      | 06.15.18 09:56 | Departure pizza           |
| 12      | 06.15.18 10:02 | Pizza arrives at customer |
| 12      | 06.15.18 10:06 | Payment customer          |
| 298     | 27.05.18 04:22 | Order by phone            |
| 298     | 27.05.18 04:25 | Start preparing pizza     |
| 298     | 27.05.18 04:27 | Start baking pizza        |
| 298     | 27.05.18 04:29 | Baking pizza ready        |
| 298     | 27.05.18 04:30 | Departure pizza           |
| 298     | 27.05.18 04:30 | Plan route                |
| 298     | 27.05.18 04:39 | Pizza arrives at customer |
| 298     | 27.05.18 04:40 | Payment customer          |

**Tabla de casos (derecha):**

| Case ID | Customer ID | Revenue |
| ------- | ----------- | ------- |
| 12      | 175         | $17.00  |
| 298     | 13          | $19.20  |
| 14      | 47          | $9.50   |
| 193     | 123         | $36.54  |
| 200     | 269         | $5.12   |
| 101     | 244         | $16.78  |
| 65      | 38          | €10.23  |
| 43      | 216         | $10.00  |
| 234     | 257         | $47.00  |
| 22      | 84          | $6.00   |
| 76      | 42          | $23.00  |

**Problemas identificados:**

- Formato de fecha **mm.dd.yy** (puede ser inconsistente)
- **Mismo timestamp** para dos actividades distintas del caso 298 (Departure pizza y Plan route, ambas a las 04:30)
- **Diferente divisa**: el caso 65 tiene Revenue en €10.23 mientras los demás están en $

#### This is where the data is produced.

Los **empleados** crean y actualizan transacciones en los sistemas, que quedan almacenadas en una **base de datos** (Database) con múltiples tablas relacionadas.

#### Getting Data into the Celonis Platform

**IT Systems** (SAP, Oracle, Salesforce, Microsoft) → **Process Data** → **Celonis Platform**:

Dentro de la plataforma Celonis:
1. **Data Integration** (Build Data Pipeline) → produce el **Process Data Model**
2. **Process Intelligence** (Use Data Model) → usa el Process Data Model para análisis

#### Data Integration in Celonis

La integración de datos en Celonis se organiza en un **Data Pool** con tres secciones:

**Data Connection (Input):**
Input section where you connect source systems or select files for Upload.

Ejemplo de Data Connections disponibles:
- Salesforce (On-Premise) — Status: activo — Data Pool 123
- Salesforce / admin@mail.com (Imported Cloud Connection) — Status: activo — Data Pool 123
- O2C_Q4_2021 (Files) — Status: activo — Data Pool 123 / Data Pool 32

**Data Processing:**
This is where you extract, transform and load your data. Tasks are contained as "Data Jobs" which are run on a regular basis.

Ejemplo: 2 Data Jobs con 8 Extractions, 25 Transformations, 3 Data Model Loads. SQL Database como almacenamiento intermedio.

**Data Model (Output):**
You design your data model by selecting and connecting the tables you extracted.

El output es el **Data Model** que alimenta el **Process Data Engine**, consumido luego por **Studio** (8 Apps en el ejemplo).

#### Building Data Models in Celonis

Video for reference: https://www.youtube.com/watch?v=sgGBCzXmUCQ

---

### Demo — Celonis Platform Discovery

(Diapositiva de demo en vivo de la plataforma Celonis — Discovery)

---

### 03 — Construcción de dashboards en Celonis

#### Better Dashboards | Where we don't want to end

Ejemplo de dashboard sobrecargado con:
- KPIs sin contexto: POI 279,020 / Activities 1,694,398 / TPT 26.64 / AVGACT 6.07 / #NVP 527 / PO 27904 / #VEN 1953 / KPI3 139,510
- Gráfico de tarta con demasiados segmentos
- Tabla cruda con decenas de columnas
- Filtros poco claros
- Purchase Ord. 279,020 / MBR 6.99%

#### Better Dashboards | How a "better" dashboard can look

Ejemplo de dashboard "Credit Application" bien diseñado:

**KPI Overview:**
- Conversion Rate: 61%
- Value Lost in Funnel: $210M
- Improvement Potential: $29M

**Top Opportunities recommended by Celonis Process AI:**

| Inefficiency        | # Pending Applications | Impact |
| ------------------- | ---------------------- | ------ |
| Parked Applications | 550                    | $13M   |
| Long Risk Approval  | 329                    | $10M   |
| Last Mile Drop      | 220                    | $5.8M  |

**Conversion Rate By:** Top Locations / Top Loan Type / Top Loan Term / Top Application Status

Visualización de gráfico de barras y flujo de proceso (Customer → Credit Application → Collections And Recovery).

#### Best Practices — Choosing the Best Chart Type

**¿Qué estás intentando mostrar?**

- **Time Series Charts** (muestran cómo cambian métricas a lo largo del tiempo): Line, Column & Line, Column, Stacked Column, *Area, Grouped Column
- **Category Charts — Comparar valores**: Bar Charts, Stacked Bar, Grouped Bar
- **Category Charts — Composición relativa**: Pie, Donut, Treemap, Bar Charts, *Waterfall
- **Category Charts — Relación entre 2+ métricas**: *Scatterplot, *Bubble, Stacked Bar, *Grouped Bar
- **Distribution Charts** (distribución del dataset): Histogram, *Boxplot
- **Map Charts** (datos geográficos): *World Map
- **Flow Charts** (movimiento entre estados): *Sankey, *Waterfall

*Will be coming to the new Studio experience!

This slide shows a condensed and simplified overview intended to provide initial guidance and direction.

#### Best Practices — Designing your new Dashboards

**Hot tips on dashboarding with the Enhanced Studio Experience!**

**1. Efficiency:**
- a. Using **Tabs** to organize around Job-to-be-done
- b. Pick commonly used **filters** for each slice and dice your data (did you check out the **new filter bar** feature yet?)
- c. Clear **top level key Metrics**

**2. Intuitiveness:**
- a. Use **charts** to visualize **trends**
- b. Use **table** to display multiple metrics at a single glance
- c. Use **"Breakdown by"** in config to switch between breakdown dimensions
- d. Use **Linked Views** to expand on a single record

#### Best Practices — Data Colouring

- **Less is More!** Not every category needs its own hue
- **Consider using grey**
- **Ensure visual consistency** across Views

#### PAM in Celonis Views

El **Process Adherence Manager (PAM)** en las vistas de Celonis incluye los siguientes elementos:

- **Process Model**: Visualization of the best practice, target model.
- **Objects**: List of objects and their conformance rate.
  - Ejemplo de tasas de conformidad (Conformance rate):
    - Customer Invoice: 80.81%
    - Delivery Item: 62.18%
    - Sales Order Item: 33.20%
    - Sales Order: 27.94%
- **Deviations**: List of deviations in a ranked order based on several KPIs.
  - Ejemplo: Unexpected event — Change Price (423K (35.89%) Sales Order Item -5 days TPT +28% Rejection rate -0% Return rate)
  - Ejemplo: Missing event — Create Delivery (406K (34.48%) Sales Order Item -16 days TPT +21% Rejection rate +4% Return rate)
- **KPIs affected**: Several KPIs and how they are affected by each deviation.
- **Sort**: Sort the deviations in a ranked order based on several KPIs.
- **Filter**: Select the data you want to compare to the target model.

---

### 04 — Q&A

---

### Ejercicios: O2C Exercises

**Pregunta 1. How many cases does this process have (rounded)?**
- a. 988k
- b. 1.12M
- c. 1.25B
- d. 2.16B

**Pregunta 2. How many activities does the process variant with the longest throughput time have?**
- a. 5
- b. 6
- c. 7
- d. 8

**Pregunta 3. We want to find out more about delayed deliveries. For that, let's select all sales order items with the activity 'extend confirmed delivery date'. How many sales order items are affected?**
- a. 168k
- b. 169k
- c. 170k
- d. 988k

**Pregunta 4. Keep the filter from Q3. Which distribution channels are affected the most (sorted by net value) by the delays?**
- a. V1 Express 1 and VV1 Express 7
- b. V1 Express 1 and VV3 International 9
- c. V1 Express 1 and VV4 International Asia 10
- d. V1 Express 1 and VV9 Shop 4

**Pregunta 5. In which months did we have >10k orders cancelled?**
- a. July 2016 and August 2016
- b. November 2016 and December 2016
- c. November 2016 and April 2017
- d. March 2017 and April 2017

---

### Thank you.

---
---

## UCLM Clase 22 Abril (Sesión 6)

### Portada

**Sesión 6: Lanzamiento del reto**

Microcredencial subvencionada en Inteligencia de Procesos

Eugenio Hernández, Lead Partner Manager, Academic Alliance
Abril 2026

---

### Sesiones con Eugenio

| #   | Date     | Title                          | Details                                                                                       |
| --- | -------- | ------------------------------ | --------------------------------------------------------------------------------------------- |
| 4   | 15 Abril | Process Mining Aplicado        | Process Mining discovery / Process Mining conformance                                         |
| 5   | 20 Abril | Process Mining front & backend | Construcción de modelos de datos con Celonis / Construcción de dashboards básicos con Celonis |
| 6   | 22 Abril | Lanzamiento del reto           | Explicación del reto / Cómo colaborar en grupo en los entornos Celonis                        |
| …   |          |                                |                                                                                               |
| 9   | 6 Mayo   | Futuro de Process Mining       | AI Agents / Action Flows / Object-centric                                                     |

---

### Sesión 6. Lanzamiento del reto — Índice

01. Recap Sesión 5
02. Lanzamiento del reto
03. Carga de datos, compartir cuentas y trabajo en grupo
04. Q&A

---

### Recap de Data Integration in Celonis (Sesión 5)

#### Data Integration in Celonis — Data Connection (Input)

Data Connection: Input section where you connect source systems or select files for Upload.

Ejemplo de vista del Data Pool "Order Management":
- Data Sources → Data Integration (EMS) → Data Consumers (EMS)
- Secciones: Input / Data Processing / Output
- Data Connections listadas: Salesforce (On-Premise), Salesforce / admin@mail.com (Imported Cloud Connection), O2C_Q4_2021 (Files)

#### Data Integration in Celonis — Data Processing

Data Processing: This is where you extract, transform and load your data. Tasks are contained as "Data Jobs" which are run on a regular basis.

Ejemplo: 2 Data Jobs, 8 Extractions, 25 Transformations, 3 Data Model Loads. SQL Database.

#### Data Integration in Celonis — Data Model (Output)

Data Model: You design your data model by selecting and connecting the tables you extracted.

Output → Data Model → Process Data Engine → Studio (8 Apps).

#### Building Data Models in Celonis

Video for reference: https://www.youtube.com/watch?v=sgGBCzXmUCQ

---

### 02 (en sesión 6: sección 04) — Lanzamiento del reto

#### Process Mining Challenge: Creating Data-Driven Value for Woodcorp Inc.

---

#### Process Mining Case — Order to Cash

**WoodCorp Inc.**

Today we look into WoodCorp Inc., a fictional company based on a real-life project we conducted. WoodCorp is a German based producer of wooden pallets and boxes for transport, located at multiple locations throughout the country. The raw materials (wood) are stored in automated and non-automated warehouses. Moreover, the production for orders starts either before or after a sales order confirmation, using both a push and pull strategy.

**Goal**

WoodCorp is interested in process mining to discover their Order to Cash process and improve the On-Time Delivery of sales orders. The **goal** of the case for WoodCorp is to **show the value of process mining** by giving clear direction to **improve on time delivery**. *Why can we only do this with the help of process mining?*

Moreover, WoodCorp is eager to know how well they perform in general, per market, per product type, per factory, per customer, etc.

**Flujo del proceso (Happy Path simplificado):**

Create Sales Order Item → Change Material / Change Quantity → Produce Order → Change Price → Deliver Order

---

#### Project Timeline

| Fase               | Estado      |
| ------------------ | ----------- |
| Extract            | Done        |
| Transform          | Done        |
| Analyse            | Now         |
| Optimise & Monitor | (siguiente) |
| Spread Success     | (siguiente) |

Fases agrupadas: **Proof of Value** (Extract → Transform → Analyse) y **Implementation** (Optimise & Monitor → Spread Success).

---

#### Proof of Value — Business Case

In order to convince WoodCorp to start with process mining, we conduct a **proof of value**. To do so, we received data from WoodCorp's ERP system. You will analyse the data and create a business case, with the goal to **convince the board** to invest in the Celonis platform.

Currently WoodCorp gives an indication to the customer when the order will be delivered. However, this is frequently missed. Causes for these **missed promises** can be anything from changes in the process, to bottlenecks at certain activities or high rework rates.

In order to **quantify** the pain of late deliveries, WoodCorp has estimated the following:

- Target 'On Time Delivery' is **80%**
- Every late KG costs WoodCorp **€0.75**, based on risk of loss of new volume in case service does not improve. Based on Delivered Quantity.

*Tip: How does a process improvement affect the On Time Delivery? Will the order be delivered on time if a change would not be there?*

*(Business Case Example — Snap Challenge: referencia a ejemplo visual de caso de negocio de centro de llamadas de atención al cliente, con métricas como 539 Reoccurring Inbound Calls, 70% RIC – Referred to Servicer, ahorros potenciales de 932.17€ y 158,507.27€)*

---

#### Process Mining for Order management

**Happy Path:** Create order → Confirm order → Create shipping → Ship goods → Send invoice → Receive payment

**Business Objectives y Key Metrics:**

| Objetivo                     | KPIs clave                                           | Oportunidades de mejora                                                           |
| ---------------------------- | ---------------------------------------------------- | --------------------------------------------------------------------------------- |
| Labor Productivity           | Sales order per FTE / Cost per SO / Touchless orders | Manual Rework / Automation / Electronic ordering / Credit holds / Delivery blocks |
| Customer Satisfaction        | OTIF rate                                            | Late deliveries / Incomplete deliveries / Delivery date confirmations             |
| Revenue Growth               | Revenue leakage / Conversion rate                    | Cancellations / Discounting / Returns / Unbilled orders                           |
| Working capital optimisation | Order to bill cycle time / Days sales outstanding    | Late deliveries / Order lead times / Late billing                                 |
| Sustainability & compliance  | Carbon emissions per order / Compliant order rate    | Rush orders / Order bundling / Route optimisation / Fraud detection               |

---

#### Data Explanation — Activities Table

The activity table contains a log with all events performed in each case. The table gives a detailed explanation of the table columns.

| Column | Column Name | Description                                                                                                                                                                                               |
| ------ | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A      | CASE_KEY    | Unique identifier of sales order the activity was performed for                                                                                                                                           |
| B      | ACTIVITY_EN | Name of the activity that was performed for that given sales order                                                                                                                                        |
| C      | EVENTTIME   | Datetime stamp of that given activity                                                                                                                                                                     |
| D      | SORTING     | Sorting column in case multiple activities were performed at the exact same time for the same sales order (CASE_KEY). Celonis will automatically select the activity with the lowest sorting value first. |

---

#### Data Explanation — Case Table

The case table shows a selection of contextual information for each sales order (CASE_KEY). For each individual sales order there is only one row. Contextual information includes which factory was used, what the product type was and can in general be very helpful when we want to identify areas of improvement for WoodCorp Inc.

*Tip: Look closely at this table, as same columns combined reveal more information than when considered separately.*

| Column | Column Name         | Description                                   |
| ------ | ------------------- | --------------------------------------------- |
| A      | CASE_KEY            | Unique Identifier                             |
| B      | PRODUCT_TYPE        | Crate or Pallet                               |
| C      | FACTORY             | Factory in which product is produced          |
| D      | ORDERED_QUANTITY    | Ordered quantity (in kg)                      |
| E      | DELIVERED_QUANTITY  | Delivered quantity (in kg)                    |
| F      | MIN_ORDER_TOLERANCE | Max. negative deviation from ordered quantity |
| G      | MAX_ORDER_TOLERANCE | Max. positive deviation from ordered quantity |
| H      | CUST_ID             | ID that has been assigned to each customer    |
| I      | CUST_NAME           | Name of a customer                            |
| J      | CUST_MARKET         | Market of customer                            |
| K      | DELIVERY_COMPANY    | Selected delivery service provider            |
| L      | CUST_ADDR_CODE      | Address code of customer                      |
| M      | CUST_COUNTRY        | Country customer                              |
| N      | WAREHOUSE_TYPE      | Type of warehouse used (non- vs. automated)   |
| O      | DELIVERED_DATE      | Actual delivery date of goods                 |
| P      | PROMISED_DATE       | Promised date of delivery                     |
| Q      | ORDER_VALUE         | Total value of order in euros                 |
| R      | UNIT_PRICE          | Unit price of one unit in order               |

---

#### Data Explanation — Relación entre tablas

**CASES TABLE** — Table of case specific contextual information

Ejemplo de filas:

| CASE_KEY | PRODUCT_TYPE | FACTORY | ORDERED_QUANTITY | …   |
| -------- | ------------ | ------- | ---------------- | --- |
| 11516193 | Crates       | Aachen  | 5200             | …   |
| 11516291 | Pallets      | Aachen  | 240              | …   |

**ACTIVITIES TABLE** — Event log of all activities for all cases performed

Ejemplo de filas:

| CASE_KEY | ACTIVITY_EN      | EVENTTIME           | SORTING |
| -------- | ---------------- | ------------------- | ------- |
| 11100091 | Start production | 2018-10-16 00:00:00 | 30      |
| 11100091 | Order received   | 2018-12-13 09:46:34 | 0       |

Relación: **1:N relationship via CASE_KEY column** (un caso puede tener múltiples actividades).

---

#### Next Step — Views

While the business case builds framework for a process mining project, Views focuses on how to achieve the goals that have been set in the business case.

In the analysis we look more closely at orders and aim to find areas that have a high correlation with late orders. Are certain factories performing less good than others and what could be reasons for that? How well do we perform for our biggest customers? Which types of orders (product, size, …) are outperforming others?

When building the dashboards in Celonis, add only components that add value to your View. **The biggest challenge of a dashboard is to keep it simple!** Keep away from adding fancy components without actual value for the board of WoodCorp.

---

#### Presentación (formato del reto)

5 minutos máximo, debe incluir lo siguiente:

- **Slides**
  - 3 slides máximo
  - Oportunidades de mejora (framing value)

- **Demo de Celonis en directo**
  - Incluir técnica discovery (puntos extra para conformance / Process Adherence Manager)
  - Ejemplo de view en la siguiente slide

Todos los miembros del grupo presentan.

---

#### Generic Questions: Part 1

The purpose of these questions is guide you through the **proof of value for WoodCorp Inc**. The basic questions are there for you to understand the data. The next set of questions are the foundation of the business case.

**Basic analysis:**

1. How many variants does the process have?
2. Identify 1 deviation of the process you find interesting.
3. During which month did WoodCorp receive the most sales orders? (e.g. March 1920)
4. Which factory handles the most volume? (tip: ordered KG's)

**Creating the Business Case:**

1. How many orders are currently delivered early or on-time?
2. For how many orders did WoodCorp deliver the promised amount or more?
3. How many KG's are currently delivered early or on-time? (Ordered KG's)
4. What are the current costs of late deliveries?
5. How many KG's does WoodCorp have to deliver on time to meet the target?

---

#### Generic Questions: Part 2

The purpose of these questions is to find root causes of late delivery and solutions to prevent this.

**Improving on-time delivery for WoodCorp:**

1. How many orders are very early, early, on time, late and very late?
2. How much money will be saved by preventing the late & very late orders?
3. What has the most impact on the on-time delivery in terms of volume, late deliveries or very late deliveries?
4. How does each factory perform individually? Which factory(s) are performing the best with regard to the on-time delivery rate?
5. Which factory is the most performant considering the volume conformance?
6. Which 4 customers have the highest volume of late orders?
7. How do the individual product types perform considering on-time delivery?
8. What is our preferred shipment service provider considering the following:
   - a. Average delivery time
   - b. Amount of KG's loaded before the wishdate, but delivered after the wishdate
   - c. Frequency of wishdates missed because of the contractor
9. Which factory has the least amount of rework?

---

#### Objetivos del Reto

**¿Qué buscamos?**

- **a.** Entender y utilizar técnicas de process mining
- **b.** Demostrar que se extraen 'insights' de negocio a partir de datos
- **c.** Demostrar la causa efecto al utilizar process mining
- **d.** Construir un dashboard de Process Mining que sea adecuado al problema
- **e.** Que todos los componentes del dashaboards sean relevantes
- **f.** Claridad en la presentación

---

#### Celonis Rising Stars Program

**Niveles del programa:**

- **Level 1**: Introduction to Process Mining | 1 hr
- **Level 2 — Process Mining Fundamentals**: Process Mining Fundamentals | 10 hrs
- **Level 3 — Pathways to Rising Stars**:
  - Celonis Rising Star – Business (21 hrs): Deliver Business Value with Celonis (2-4 hrs) + Create & Deliver Demos (5 hrs)
  - Celonis Rising Star – Technical (24.25 hrs): Write PQL Queries (5.25 hrs) + Get Data into Celonis (8 hrs)
  - Celonis Rising Star – Automation (23.5 hrs): Process Automation Basics (2.5 hrs) + Process Automation Concepts (4 hrs) + Build Action Flows (6 hrs)
  - Celonis Rising Star – Research (21.5 hrs): Process Mining: from Theory to Execution (10.5 hrs)
- **Level 4 (*)**: Celonis Rising Stars – Consultant Bootcamp → Celonis Consultant Badge

**Other Enablement Opportunities** (para expandir conocimiento):
- Process Mining for Audit Professionals
- Task Mining Basics
- Build Knowledge Models & Views

*The Level 4: Consultant Workshops and Celonis Consultant Star Badge are only available for those that have achieved the Celonis Rising Star – Business and/or Celonis Rising Star – Technical Badges.*

---

#### Process Mining Fundamentals for Students

Level: **Basic**

**Learning Goals:**
- Theoretical foundations of Process Mining
- Translate data into actionable insights
- Create and refinement of target-oriented analyses
- Applied Process Mining examples from various industries
- Realize and sustain business value identified with Celonis

**Prerequisites:**
- Business Acumen
- No technical knowledge required

**Skills Profile:**
- Business: alto
- Analytical: medio-alto
- SQL: bajo

Sign up with your academic email via: https://academy-login.celonis.com/

---

### 03 — Carga de datos, compartir cuentas y trabajo en grupo

#### In Data Integration: Create Data Pool & Upload Data Files

Dataset disponible en Moodle.

---

#### Pasos para crear un Data Pool y cargar datos en Celonis

**Paso 1 — Select Data Integration**

Desde el menú lateral: Data → Data Integration

**Paso 2 — Create from Scratch**

En la pantalla de Data Pools (sin pools existentes):
- Opción A: Start with a Process Connector template (usar un Data Pool con un Process Connector pre-configurado del Marketplace)
- Opción B: **Create from Scratch** → Set up your Data Pool from scratch to create a data pipeline that fits your needs best.

Seleccionar: **Create from Scratch**

**Paso 3 — Name the Data Pool**

Introducir nombre (ejemplo: "Woodcorp") → Click on **Save**

**Paso 4 — Select Connect to Data Source**

En la vista del Data Pool recién creado (Woodcorp), hacer clic en **Connect to Data Source**.

**Paso 5 — Click on Upload Files**

En el diálogo "Add Data Connection":
- Connect to Data Source: Connect to your source system by using pre-built extractors or building a custom extractor.
- **Upload Files**: Upload tabular files from your computer. → Seleccionar esta opción.
- Import Data from another Data Pool: Import and reuse data that has been extracted and stored in another Data Pool.

Formatos soportados: ABAP, CSV, GZ, JSON, PARQ, XES, XLS, XLSX, ZIP, 7Z. File upload limit: 1GB.

**Paso 6 — Upload the provided files / Click on Configure Data Schema**

Subir los archivos proporcionados. Una vez subidos aparecen en la lista:

| Table Name            | Type      | Data Connection | Date             | File Count | Status       |
| --------------------- | --------- | --------------- | ---------------- | ---------- | ------------ |
| _APX_WDCRP_CASES      | Flat File | [Global]        | 20-09-2024 15:39 | 1          | (procesando) |
| _APX_WDCRP_ACTIVITIES | Flat File | [Global]        | 20-09-2024 15:39 | 1          | (procesando) |

Hacer clic en el menú de tres puntos → **Configure Data Schema**

**Paso 7 — Check if Sheet has header row / Click on Next**

En la pantalla de configuración del schema para _APX_WDCRP_CASES:
- File encoding: UTF-8
- Field separator: ,
- Quote character: (vacío)
- Escape sequence: \
- Line ending: \n
- Marcar: ☑ Sheet has header row

Columnas visibles: CASE_KEY, DELIVERY_COMPANY, PRODUCT_TYPE, FACTORY, ORDERED_QUANTITY, DELIVERED_QUANTITY, MIN_ORDER_TOL…

Ejemplo de filas:
- 15358791 | UPS | Pallets | Aachen | 101 | 101 | 0
- 15358391 | (vacío) | (vacío) | (vacío) | 308 | 308 | 0
- 15358392 | UPS | Pallets | Aachen | 1130 | 1130 | 0
- 15358491 | UPS | Pallets | Aachen | 161 | 161 | 0
- 15352991 | UPS | Crates | Essen | 2000 | 2330 | -20
- etc.

Click on **Next**

**Paso 8 — Assign the columns their Data Types (if needed) / Click on Save**

En la pantalla de configuración del schema para _APX_WDCRP_ACTIVITIES:
- Opción: Convert all columns to string (no marcado)
- Thousand separator: ,
- Decimal separator: .

Columnas y tipos de datos:
- CASE_KEY: INTEGER
- ACTIVITY_EN: STRING (String length: 80)
- EVENTTIME: DATETIME (Date formatting: yyyy-MM-dd HH:mm:…)
- SORTING: INTEGER

Ejemplo de filas:
- 15527191 | (vacío) | (vacío) | 30
- 15527191 | Change price | 2017-04-26 10:15:12 | 80
- 15527191 | Change production st… | 2017-04-26 10:16:52 | 90
- 15527191 | Change delivery date | 2017-04-26 10:18:32 | 100
- 15527191 | Check Credit Score | 2017-04-26 10:18:52 | 19
- 15527191 | Confirm sale | 2017-04-26 10:31:07 | 10
- 15527191 | Change quantity | 2017-05-11 10:01:44 | 170
- etc.

Click on **Save**

**Paso 9 — Click to import**

En la lista de File Uploads, hacer clic en **Import** para cada tabla. Estado: procesando (icono azul giratorio) → completado (icono verde).

---

#### In Data Integration: Create New Data Model

Referencia: HERE (enlace interno)

**Paso 10 — Click on Data Models**

Desde la vista del Data Pool "Woodcorp", hacer clic en el área **Data Models** (en la sección Output).

**Paso 11 — Click on Add Data Model**

En la pantalla "Data Models" (sin modelos existentes):
- Mensaje: You don't have any Data Models yet. Data Models build the basis for any application. In a Data Model, you can define all business objects and events as well as how they relate to each other.
- Click on **+ Add Data Model**

**Paso 12 — Name it**

Introducir nombre (ejemplo: "Woodcorp") → Click on **Save**

**Paso 13 — Select all (Tables)**

Paso 1 del asistente: Tables

Available items (2):
- _APX_WDCRP_ACTIVITIES
- _APX_WDCRP_CASES

Click on **Select all** → ambas tablas pasan a "Selected items".

Click on **Next**

**Paso 14 — Select an Activity Table**

Paso 2 del asistente: Activity Table

Esta tabla contiene toda la información sobre las actividades del event log (columna de nombre de actividad, columna de case ID, columna de timestamp y opcionalmente sorting y end timestamp).

Tablas disponibles:
- _APX_WDCRP_ACTIVITIES → Click to set activity table
- _APX_WDCRP_CASES

Seleccionar: **_APX_WDCRP_ACTIVITIES**

**Paso 15 — Elegir columnas / Click on Finish**

Paso 3 del asistente: Process

Choose:
- 'Case_Key' as Case ID
- 'Activity_EN' as Activity column
- 'Eventtime' as Timestamp column
- 'Sorting' as Sorting column

Vista previa de datos (case 11100091):
- Change price | 2019-05-20 14:04:19 | 80
- Change quantity | 2019-05-14 11:53:42 | 170
- (Check Credit Score) | 2019-04-17 11:…:54 | 19
- Confirm sale | 2019-04-17 11:54:07 | 10
- Finished production | 2019-05-21 02:00:00 | 40
- Goods delivered | 2019-05-21 02:00:00 | 60
- Load shipment | 2019-05-20 14:04:19 | 50
- Order received | 2019-04-17 11:46:34 | 0
- Start production | 2019-02-18 01:00:00 | 30
- (Change production st…) | 2019-04-17 11:38:02 | 90

Click on **Finish**

**Paso 16 — Click on Set Foreign Keys**

En la vista del modelo de datos resultante (dos tablas: _APX_WDCRP_AC… y _APX_WDCRP_CASES), aparecen advertencias:
- Missing Foreign Keys: Not all of your data model tables are connected via foreign key.
- Missing Identifiers: The Identifier has not been set for at least one of the tables. Identifiers are optional and only needed to enable Delta Data Model loads and other functionalities that require identifying unique rows when building apps in Studio.

Click on **Set foreign Keys** (botón azul superior derecho)

**Paso 17 — Match corresponding columns in the table with each other**

En el diálogo "Foreign key settings":
- Dimension table (1): _APX_WDCRP_CASES — columna: CASE_KEY
- Fact table (N): _APX_WDCRP_ACTIVITIES — columna: CASE_KEY

Columnas de _APX_WDCRP_CASES: CASE_KEY, DELIVERY_COMPANY, PRODUCT_TYPE, FACTORY, ORDERED_QUANTITY, DELIVERED_QUANTITY, MIN_ORDER_TOLERANCE, MAX_ORDER_TOLERANCE…

Columnas de _APX_WDCRP_ACTIVITIES: CASE_KEY, ACTIVITY_EN, EVENTTIME, SORTING, _CELONIS_CHANGE_DATE

Hacer la correspondencia CASE_KEY ↔ CASE_KEY → Click on **Save**

**Paso 18 — Go to Data Loads / Click on Load Data Model**

En la pestaña **Data loads** del Data Model "Woodcorp":
- Estado: No Data Model load in progress
- Currently loaded Data Model: Start 2024-09-20 16:45:38 / End 2024-09-20 16:45:51 — 2 tables successfully loaded (estado: completado en verde)

Click on **Load Data Model**

---

#### In Studio: Create your Views

**Paso 19 — Go to Studio / Click on Create Space**

En la pantalla de Studio, hacer clic en **Create space** (esquina superior derecha).

**Paso 20 — Name it**

Diálogo "Create space":
- Space Icon: (seleccionar icono)
- Space Name: (introducir nombre)
- Suggested Data Models: Optional
- Description: Optional
Click on **Create**

**Paso 21 — Click on Create Package**

En el Space recién creado (vacío):
- Mensaje: Nothing here yet. Create your first package and let's get started.
- Click on **Create package**

**Paso 22 — Name Package / Select Views / Pick your Data Model / Click on Create**

Diálogo "Create package":
- Package name: (introducir nombre)
- Description: Optional
- Initial content: **View** (seleccionado) / Analysis / Automation / Empty package
- Data Model: **Woodcorp** (seleccionado en el desplegable)
Click on **Create**

**Paso 23 — Start Building!**

Vista del editor del paquete en Studio. Panel izquierdo: árbol de assets (Knowledge (1), Views (1)). Editor central: grid vacía con el nombre del View. Panel derecho — Components:

- **KPIs**: KPI list, KPI card
- **Process visualizations**: Variant Explorer, Process Explorer, Network Explorer, Case Explorer, Event Explorer, Throughput T…
- **Tables**: Table, Condition…
- **Category charts**: (barras horizontales, etc.)

---

#### How to create groups in the Celonis Platform

**Paso 1 — Select Admin & Settings**

Desde el menú lateral izquierdo, hacer clic en **Admin & Settings**.

**Paso 2 — Select Users**

En la barra de iconos de Settings, hacer clic en el icono de **Users** (personas).

**Paso 3 — Click on Invite New Users**

En la pantalla "Users":

Resumen de usuarios:
- Total Users: 1
- Members: 0
- Analysts: 0
- Admins: 1 (Number of seats unlimited)

Tabla de usuarios: You - Mateo Sav… / m.savlandmoreno@c… / Admin / Admin / 0 grupos / Active / Last log in: 08 Oct 2024

Click on **Invite new users** (botón azul superior derecho)

**Paso 4 — Enter the emails of those in your team**

Diálogo "Invite new users to the team":
- Campo: Enter one or more email addresses
- Opción: Import CSV
- Toggle: ☑ Send Invitation E-Mail
- Campo opcional: Add a message (optional)
- Toggle: Active until (Enable and set when the invited users become locked)

Click on el campo de email e introducir las direcciones de los compañeros de equipo.

**Paso 5 — Recommended to select Admin**

En el desplegable de permisos:
- Member (can view)
- Analyst (can edit)
- **Admin (all permissions)** ← recomendado

**Paso 6 — Click Send Invitation**

Una vez introducidos los emails y seleccionado el rol Admin, hacer clic en **Send Invitation**.

**Paso 7 — Aceptar la invitación**

Once the Invitation has been sent, the other party will receive an email and need to accept in order to access the team space.

El email recibido dice:
"You've been invited to join a Celonis team!
Hey there!
**Mateo Savland Moreno** has invited you to join the **Mateo's Academic Team** team.
[Accept invite]
This invite expires on 22 Oct 2024, don't miss out!"

**Paso 8 — Access the Team Space**

Una vez aceptada la invitación, el usuario accede al espacio del equipo en Studio y puede ver los spaces compartidos (ejemplo: "TEAM 1" con el paquete "TEAM 1" en estado Draft).

---

### 04 — Q&A

---


### Thank you.

---

## Transcripción — Process Discovery & Conformance (Eugenio Hernández)

<!-- Fuente: Video Process Discovery & Conformance - Eugenio Hernández.vtt -->

### Presentación e introducción

Buenas tardes y bienvenidos a la sesión de hoy. Un pequeño recordatorio: para la gente que todavía no ha podido apuntarse a un equipo para hacer el challenge, tiene hasta mañana a las 12:00 de la noche para poder hacerlo. Para que quede todo bien registrado, hemos habilitado una consulta en Moodle donde simplemente hay que acceder e indicar si solamente se podría realizar o se solicita hacer una evaluación individual. Nosotros prepararemos un mecanismo de evaluación alternativo, que lo más probable es que se trate al final de algún test o cuestionario de evaluación final del curso.

Eugenio Hernández es Lead Partner Manager de Celonis, de la alianza académica, que es una rama fundamental de Celonis por ese acercamiento a la universidad, de toda esta tecnología de minería de procesos, de inteligencia de procesos. La sesión de hoy va a ser la primera de un bloque de 3 sesiones centradas en la herramienta de Celonis.

Ya conocéis la base fundacional de esta tecnología, donde se encaja dentro de otra serie de tecnologías de mayor alcance como BPM. Estuvisteis hablando de BPMN y de aspectos de Process Mining teórico con Ricardo al principio de la semana, y ahora nos vamos a meter de lleno en 2 de las técnicas de Process Mining desde un punto de vista más aplicado, con la herramienta de Celonis.

Yo estudié ADE en la Universidad de Extremadura, soy de Cáceres, estudié luego un máster en relaciones internacionales en México. Mi carrera profesional ha estado siempre vinculada al mundo de la universidad desde dentro o desde fuera. He trabajado en 2 universidades en Reino Unido, además de unas prácticas cortas que hice en la Universidad de Guadalajara en México. Siempre en este entorno de relación empresa-universidad. Me uní a Celonis hace 5 años. Éramos aquí en Madrid 80 personas cuando vine a la empresa y ahora somos 730, así que ese ha sido el crecimiento que hemos tenido en los últimos 5 años.

En Academic Alliance, además de lo mencionado, también ayudamos a nuestros partners (las consultoras tecnológicas con las que trabajamos) y a nuestros clientes a vincularse al mundo académico y viceversa, y a los alumnos que quieren formarse más en esta tecnología para luego incorporarse al mercado laboral y encontrar puestos de trabajo en este sector. Tratamos de crear esa vinculación con empresas que están contratando perfiles en este sector, ya sean recién graduados o alumnos que están haciendo programas de upskilling o reskilling como es el caso de esta microcredencial.

### Estructura de las sesiones con Eugenio

Esta primera sesión va a ser muy aplicada, muy en torno a la tecnología y la herramienta Celonis. Vamos a ver las 2 técnicas: Process Mining Discovery y Process Mining Conformance. La semana siguiente vamos a hablar del frontend y del backend: cómo se construyen los modelos de datos, cómo se cargan datos a Celonis, cómo se eligen las columnas clave del Event Log y cómo se construyen dashboards básicos. En la sesión número 6 se lanzará el reto. En la sesión número 9 (la penúltima) se hablará del futuro de Process Mining: Object Centric, la relación entre la minería de procesos y la inteligencia artificial, y automatización de procesos con Action Flows.

### Qué es Process Mining (resumen)

Process Mining, en muy resumidas cuentas, trabaja con una serie de actividades conectadas entre sí que siguen una secuencia para lograr un objetivo: un proceso. Esas actividades, para poder aplicar esta tecnología, tienen que estar registradas de manera digital en alguno de los sistemas de gestión de las empresas, ya sea un CRM como Salesforce, un ERP como Oracle o SAP, o sistemas más simples como una tabla en Excel o en Google Sheets. Siempre que esas actividades queden registradas de manera digital en un sistema de gestión, se puede aplicar esta tecnología.

A partir de los event logs (logs de eventos), Celonis o cualquier otro software de minería de procesos construye un gemelo digital. Se visualiza el proceso de una manera bastante sencilla, con una especie de mapa de la realidad del proceso, para ver dónde hay cuellos de botella, dónde hay loops, dónde hay retrabajos, cosas que no funcionan tan bien y cosas que sí funcionan, para así facilitar la exploración y entender dónde puede haber oportunidades de valor y de mejora.

Lo mínimo imprescindible para aplicar esta tecnología es un log de eventos con 3 atributos: identificador de caso (Case ID), descripción de la actividad (Activity) y la huella temporal (Timestamp). Con estos 3 atributos es suficiente para aplicar esta tecnología. Si queremos hacer el análisis más rico, añadimos otras variables al modelo de datos.

Una de las grandes dificultades está en encontrar las tablas necesarias, ya que esa información está muy repartida entre múltiples sistemas de gestión de las empresas. No, una empresa no tiene solamente un SAP donde esté toda la información; la realidad es que está muy fragmentada. Extraer esa información resulta complejo, especialmente cuando hay discrepancias entre diferentes ramas de la empresa (la rama de Japón lo hace de una manera, la rama de Alemania de otra).

### ¿Por qué Celonis?

Es importante ser objetivos en un ambiente académico: no somos los únicos que realizan minería de procesos. Fuimos los pioneros, la primera empresa que puso en práctica los conocimientos teóricos del área de investigación de la minería de procesos. Desde un pequeño proyecto que salió de la Universidad Tecnológica de Múnich se creó una empresa, pero no somos los únicos. Hay más empresas con soluciones similares.

Aproximadamente en el año 2021-2022 cambió por completo el panorama competitivo. Hasta ese momento había muchas empresas pequeñas principalmente en Europa del Este que se dedicaban exclusivamente a la minería de procesos (empresas de Finlandia, Chequia, Rumanía, Alemania). A partir de 2021-2022 muchas empresas tecnológicas multinacionales (Microsoft, IBM, SAP, UiPath) vieron el potencial de esta tecnología y compraron esas empresas pequeñitas. De repente Celonis pasó de competir contra empresas de tamaño similar a estar compitiendo contra los aparatos de venta de IBM, de Microsoft, de UiPath.

Actualmente, somos la única empresa de todas las del sector que se dedica exclusivamente a hacer process mining o inteligencia de procesos. Desde 2022, Gartner, que es una consultora tecnológica que analiza los diferentes proveedores de software en varias categorías (a través de los llamados Magic Quadrants), nos ha considerado líderes de manera consistente.

Celonis funciona, empezando desde abajo hacia arriba: primero encuentra todas las fuentes de datos y extrae esa información (ya sea estructurada, semiestructurada o no estructurada). Esa información se carga a Celonis de 2 maneras: en tiempo real (incrustando directamente un conector a un SAP, Oracle, Salesforce, ServiceNow, Workday) o de manera estática (descargando los archivos CSV, XLS y cargándolos al sistema). A partir de ahí se genera un modelo de datos y un gemelo digital en el Process Intelligence Graph que visualiza la realidad del proceso. En los últimos años, especialmente en el último año y medio, hemos apostado fuertemente por la inteligencia artificial: agentes, el Process Copilot, el Annotation Builder, etcétera.

La licencia académica difiere de la licencia comercial principalmente en que no nos podemos conectar directamente a una fuente de datos en tiempo real (no se puede conectar a SAP, Salesforce, etc.), sino que solo se pueden cargar datos estáticos (archivos Excel, CSV, XLS, XES, etc.). Lo positivo es que sí se pueden cargar casos de uso ya precargados y también cargar los propios datos desde Data Integration.

### Process Discovery — La técnica de descubrimiento

La primera técnica es el descubrimiento: entender cuál es la realidad del proceso partiendo de un log de eventos. A partir de ese log de eventos se puede observar y entender esa realidad, encontrar cuellos de botella, encontrar las cosas que funcionan y las que no, y también se puede generar un modelo a partir de esa realidad.

En la práctica, normalmente la empresa da un modelo: "nosotros hemos diseñado que el proceso funcione de esta manera, siguiendo esta serie de pasos en esta secuencia determinada para lograr este objetivo; este es nuestro modelo ideal". A partir de ahí se explora la realidad del proceso.

**Demostración práctica en Celonis — Variant Explorer (Purchase to Pay)**

En la demostración se trabajó con el caso de uso Purchase to Pay (proceso de compras) en la licencia académica de Celonis, en la pestaña Variant Explorer.

El Variant Explorer muestra la variante más común: la manera más frecuente en la cual se ha realizado el proceso durante el período analizado (en este ejemplo, el año 2016). La variante más común consta de 6 actividades: Create Purchase Requisition Item → Create Purchase Order → Send Purchase Order → Record Goods Receipt → Record Invoice Receipt → Pay Invoice.

Al añadir la segunda variante más común se observa que no incluye la actividad "Create Purchase Requisition Item" y que el tiempo medio de throughput es diferente (30 días la primera variante, 28 días la segunda). Esta segunda variante puede darse en situaciones como: cuando el departamento de compras tiene la regla de que no necesita hacer esa solicitud previa, cuando hay acuerdos marco o compras recurrentes ya negociadas, cuando la compra no excede un determinado umbral (por ejemplo, en Celonis: si no supera 5.000 EUR no se necesita solicitud previa), o cuando hay errores u omisiones (actividades que tienen lugar pero no se registran).

La tercera variante más común incluye la actividad "Change Price" (cambio de precio) y muestra una diferencia de aproximadamente 9 días respecto a la segunda variante. Si el objetivo es reducir costes, un cambio de precio a la baja sería positivo; si el objetivo es reducir los pasos del proceso al mínimo, este paso adicional sería negativo.

Se pueden usar filtros para analizar subconjuntos específicos: por ejemplo, analizar todos los casos en los que no exista la actividad inicial, o solo aquellos que incluyan la compra de un determinado material (como margarina). Todos los dashboards son completamente dinámicos: al introducir un filtro, todos los números y gráficos se actualizan.

Una observación clave sobre la calidad del dato: cuando un proceso o una actividad no está registrada en ningún sistema, no se puede analizar con esta tecnología. No podemos inventarnos la información. Hay sectores más proclives a dejar de registrar ciertas actividades; el sector público en principio debería ser más estricto por tema de auditorías. A veces llegamos a la conclusión de que hay actividades que no nos están aportando valor registrar, y puede ser una decisión consciente no hacerlo.

**Preguntas de práctica — Purchase to Pay, Variant Explorer:**

1. ¿Cuántas actividades tiene la variante más común? **6** (Start y End no cuentan como actividades, son ayuda a la visualización).
2. ¿Cuántas variantes diferentes existen? **655** (visible en la parte izquierda del panel de control).
3. ¿Qué características tiene la decimoséptima variante más común? **Hay un cambio de cantidad después de que la solicitud de adquisición se haya creado** (opción A).
4. ¿Cuántas variantes existen cuando hay cambios de precio? **68** (introduciendo el filtro "Change Price" con la opción "Include" para incluir todas las variantes donde aparezca esa actividad).

**Preguntas de práctica — Purchase to Pay, pestaña Overview:**

5. Observa los pedidos sin solicitud de compra. ¿Cuál es el principal proveedor en cuanto a valor neto? **C.E.B. Barcelona** (opción B). Para llegar a la respuesta: filtrar por "without this activity" en Create Purchase Requisition Item, cambiar la tabla de proveedores a "vendor", y ordenar por net order value en lugar de por número de pedidos.

### Process Conformance — La técnica de conformidad

La técnica de conformidad (Conformance Checking) compara el modelo ideal (to-be) con la realidad de los datos (as-is). A partir de esta comparación se establece un diagnóstico entre el modelo ideal y la realidad del proceso. Se empiezan a ver las ineficiencias y las cosas que se están desviando de la manera ideal de realizar el proceso.

La solución de Celonis para esta técnica se llama **Process Adherence Manager (PAM)**. Permite modelar el proceso y comparar modelo y realidad. Se puede crear un modelo de 3 formas: cargando un archivo BPMN diseñado con otra herramienta, minando el modelo a partir de la realidad del proceso (que es lo más habitual cuando se empieza desde cero) o importándolo de un repositorio de procesos.

**Demostración práctica en Celonis — PAM (Process Adherence Manager):**

En la demostración se creó un PAM para el caso Purchase to Pay desde Studio. Se seleccionó "Start Mining" para minar el modelo a partir de la realidad del proceso, se eligió el log de eventos de P2P y se seleccionaron las variantes consideradas como ideales (por ejemplo, aquellas que no incluyen cambio de precio, porque se ha decidido internamente que una negociación de precio siempre va a ir mal). Con las variantes seleccionadas (1, 2 y 5) se obtuvo un conformance rate del 42%: en el 42% de los casos la realidad ha seguido a ese modelo.

También se pueden establecer restricciones de tiempo en el modelo: por ejemplo, que desde la creación del Purchase Order Item hasta el final del proceso no pasen más de 25 días. Al aplicar este filtro se puede ver qué porcentaje de los pedidos cumple esa restricción.

En la parte de desviaciones se puede observar: información adicional de eventos que no tienen lugar en el modelo pero sí en la realidad, secuencias alteradas que ocurren frecuentemente pero no están en el modelo, y actividades adicionales que no están en el modelo pero sí en la realidad.

### Preguntas y respuestas al final de la sesión

**¿Se puede utilizar esta tecnología si el proceso no está registrado?** No. Si es un proceso que ha existido pero que no está registrado en ningún sitio, no se puede analizar con esta tecnología. Se necesita que haya registros digitalizados de las transacciones que hayan formado parte de esa secuencia de actividades.

**¿Se puede aplicar en pymes?** Desde un punto de vista técnico, sí se puede. Solo se necesita un log de eventos. Sin embargo, Celonis y otras empresas de minería de procesos multinacionales se orientan más a ayudar a empresas multinacionales porque el retorno de la inversión va a ser mayor y porque estos productos son caros. Además, las empresas más grandes suelen estar más digitalizadas. Si la mitad del proceso no está digitalizado, primero hay que hacer un proceso de digitalización.

**¿Se pueden reflejar la lógica de negocio y las metas en la herramienta?** Sí, los dashboards de empresas reales son más complejos e incluyen parámetros que indican cuándo el proceso está dentro o fuera del rango aceptable, generando alertas cuando hay desviaciones significativas respecto al objetivo.

---

## Transcripción — Process Mining Front and Back End (Eugenio Hernández)

<!-- Fuente: Video Process mining Front and Back End - Eugenio Hernández.vtt -->

### Introducción y repaso de la sesión anterior

Buenas tardes a todos. En la sesión de hoy vamos a continuar con lo que dejamos el otro día. La semana pasada estuvimos hablando de Discovery principalmente (el 80% de la clase) y el 20% final fue conformance. Discovery es la técnica que se utiliza para entender la realidad de un proceso; conformance es la técnica que se utiliza para comparar esa realidad con un modelo.

Hoy vamos a trabajar en el backend primero, construyendo un modelo de datos en Celonis, y luego vamos a hacer un dashboard muy básico con 2-3 componentes en Celonis. El miércoles (sesión 6) se va a dividir en 2: la primera parte (unos 15-20 minutos) para explicar en qué consiste el reto, y luego una carga de datos ya del reto con las tablas que se van a utilizar. La última media hora aproximadamente se crearán grupos en Teams. Desde el miércoles habrá unas semanas para seguir preparando el reto. El 6 de mayo (sesión 9) se verán los temas de futuro de Process Mining: agentes con inteligencia artificial, Action Flows, Object Centric Process Mining.

**¿A qué se resume esta tecnología?** Esa serie de actividades que siguen una secuencia para lograr un objetivo (nuestro proceso) tiene lugar en el mundo real: las interacciones que tienen los diferentes empleados con diferentes partes de la maquinaria a la hora de ensamblar un coche, las llamadas por teléfono que hacemos a una compañía aseguradora, los pasos que tiene que hacer una empresa para dar de alta a un empleado nuevo (alta en la Seguridad Social, creación de cuentas de email, etc.). Todas esas series de actividades conectadas son procesos y las huellas digitales de esos procesos se registran en los sistemas de gestión empresarial: un Salesforce, un Oracle, un SAP, un Workday, sistemas diseñados ad hoc, o incluso una tabla Excel.

Un ejemplo real: un amigo que tiene un estudio de tatuaje hizo toda una digitalización de sus actividades (compra de tinta, agujas, materiales) en una tabla Excel. Si eso no está digitalizado, no puede aplicar esta tecnología; pero una vez digitalizado, aunque sea en un Excel, y si tiene un log de eventos (Case ID + Activity + Timestamp), ya puede aplicarla.

Caso práctico citado: la Universidad Católica de Chile aplica Process Mining para ver la eficacia de la enseñanza de la medicina en quirófanos. Una persona toma notas del registro de actividades que van haciendo los alumnos de los pasos que recuerdan, para luego comparar ese modelo (la manera ideal de realizar el proceso) con la realidad de cómo lo están haciendo los alumnos, y evaluar si el método de enseñanza del profesor es eficaz o no.

### Ingesta de datos en Celonis — Conceptos teóricos

Para ingestar datos en Celonis lo primero es encontrar dentro de un log de eventos los 3 atributos esenciales:
- **Case ID**: el identificador único (número de proveedor, número de pedido, número de venta, número de empleado).
- **Activity**: descripción de la actividad (se ha creado un trabajo, se ha movido stock, se ha creado un evento en el calendario, etc.).
- **Timestamp**: cuándo ha tenido lugar esa actividad (año, mes, día, hora, minutos, segundos). En algunos casos se necesita incluso el segundo.

**Principales retos con los datos:**

1. **Encontrar el dato**: la información está muy repartida entre cientos de sistemas a lo largo de toda la empresa, con discrepancias entre diferentes ramas (la rama de Japón lleva la relación con proveedores en un determinado software; la de Alemania, en otro).

2. **Extraer la información**: se puede hacer en tiempo real (si se cuenta con conectores a Salesforce, Oracle, SAP, etc.) o de manera estática (descargando históricos y cargando archivos a Celonis).

3. **Entender qué significa**: si una empresa tiene 2 sucursales, a lo mejor en México registran "cambio de precio" para cuando sube el precio y en Francia lo registran para cuando baja, generando discrepancias en el significado de la misma actividad.

4. **Problemas de calidad del dato**: información errónea, actividades no guardadas, actividades que han tenido lugar y nunca se han registrado, o viceversa.

5. **Escalabilidad**.

6. **Elegir un identificador de caso**: esto es un reto importante. Si una empresa de seguros analiza los siniestros de un cliente de manera independiente, no ve la frustración acumulada que va en aumento. Sin embargo, si elige como Case ID el número de póliza o el DNI del cliente, sí ve esa relación entre todos los casos que ese cliente va creando, y puede darle una prioridad extra. Dependiendo del identificador de caso que se elija en un contexto u otro, el enfoque y el objetivo de negocio que se quiere lograr cambian.

**Ejercicio de calidad del dato (pizzería):**

En el log de eventos de una pizzería (izquierda) se identificaron los siguientes problemas:
- Formato de fecha no estandarizado: algunas filas usan mm.dd.yy y otras dd.mm.yy.
- Mismo timestamp para dos actividades distintas en el caso 298 (Departure pizza y Plan route, ambas a las 04:30): es imposible que se den las 2 actividades al mismo tiempo. Habría que añadir segundos para saber cuál va primero.
- En el caso 298, la pizza sale de la pizzería antes de que se planifique la ruta (secuencia incorrecta).

En la tabla de casos (derecha):
- Divisas mezcladas: el caso 65 tiene Revenue en €10.23 mientras los demás están en $.

### Demostración práctica — Carga de datos en Celonis (pizzería)

**Paso a paso de la carga de datos:**

Se trabajó con 3 tablas en Excel: Pizza Event, Pizza Case y Pizza Customer Info (disponibles en Moodle o enviadas por WhatsApp).

**Desde Data Integration:**

1. Ir al icono "Data" en el menú izquierdo → Data Integration.
2. Crear un nuevo Data Pool: clic en "New Data Pool" → "Create from Scratch" → asignar nombre (ej. "UCLM Abril 26") → Save.
3. En el gráfico resultante (Input / Data Processing / Output): clic en "Connect to Data Source" → clic en "Upload Files".
4. Seleccionar los 3 archivos desde el ordenador (se pueden cargar todos a la vez con Ctrl + clic) → Open.
5. Antes de importar, configurar cada tabla: clic en los 3 puntos → "Configure Data Schema":
   - Marcar "Sheet has header row".
   - Configurar separadores de miles y decimales si es necesario.
   - Verificar tipos de datos: cifras → INTEGER, texto → STRING, fechas → DATETIME con el formato correcto (ej. dd.MM.yyyy HH:mm:ss).
   - Clic en Next → Save.
6. Clic en "Import" para cada tabla. Cuando aparezca un tick verde, la tabla se ha cargado correctamente.

**Creación del modelo de datos:**

7. Clic en "Data Models" (sección Output) → "Add Data Model" → asignar nombre → Save.
8. Seleccionar las 3 tablas → Next.
9. Seleccionar la Activity Table: "Pizza Event" (la tabla que contiene el log de eventos).
10. Mapear las columnas del log de eventos:
    - Case ID → "Case Key"
    - Activity column → "Activity Name"
    - Timestamp column → "Event Time" (cuándo ha tenido lugar cada actividad, NO la columna de Celonis Change Date que indica cuándo se cargó)
    - Sorting (opcional, para resolver empates de timestamp)
11. Clic en Finish.
12. Establecer Foreign Keys (claves foráneas) para relacionar las tablas:
    - Event Table (N) ↔ Case Table (1): campo común "Case Key". Nota: un pedido puede tener N actividades, pero una actividad pertenece a un único pedido (relación 1:N), así que la tabla de dimensión (1) es Cases y la tabla de hechos (N) es Events.
    - Case Table (1) ↔ Customer Info (N): campo común "Customer ID". Un cliente puede tener N pedidos.
13. Ir a la pestaña "Data Loads" → clic en "Load Data Model". Esperar hasta que aparezca el estado completado (verde). Tarda unos 30 segundos.

**Nota sobre la relación entre tablas:** Con que exista un campo único que esté en ambas tablas es suficiente para relacionarlas. No se necesitan más de uno, aunque si hay más, también funciona.

### Construcción de dashboards en Celonis — Demostración práctica

**Desde Studio:**

14. Ir al icono "Studio" en el menú izquierdo → clic en "Create Space" → asignar nombre → seleccionar el modelo de datos creado ("UCLM Abril 26") → Create.
15. Clic en "Create Package" → asignar nombre → seleccionar "View" como tipo de contenido inicial → seleccionar el modelo de datos → Create.
16. Se abre un canvas en blanco. En el panel derecho aparecen los componentes disponibles.

**Componentes añadidos en la demostración:**

- **Variant Explorer**: arrastrarlo al centro del canvas. Muestra de principio a fin todas las variantes del proceso. A partir de las 3 columnas esenciales del log de eventos (Case ID, Activity, Timestamp), con datos cargados en media hora, se obtiene una visualización de 118 variantes y ~1.830 pedidos. La variante más común: Order by phone → Start preparing pizza → Start baking pizza → Baking pizza ready → Plan route → Departure pizza → Pizza arrives at customer → Payment customer.
- **Pestañas (Tabs)**: se pueden añadir múltiples pestañas para organizar el dashboard. Ejemplo: "Explorador de variantes" e "Información adicional".
- **KPI Card**: arrastrarlo al canvas → clic en "Add data" → seleccionar "Case Key" y la fórmula COUNT → Done. Aparece el número total de pedidos (1.998). Se puede renombrar y cambiar el formato (redondeado, porcentaje, abreviado, custom formatting).
- **Pie Chart (gráfico circular)**: arrastrarlo → en "Dimensions" seleccionar "Pizza Type" → en la métrica usar COUNT → Done. Muestra la distribución de tipos de pizza (salami, fungi, margarita, calzone, etc.). Se puede cambiar el número de categorías visibles, los colores y el tipo de gráfico (pie, donut, etc.).

**Lenguaje PQL (Process Query Language):** es el lenguaje propietario de Celonis, basado en SQL pero orientado a procesos. Celonis lo ideó hace aproximadamente 8-9 años. Conociendo SQL se entiende perfectamente PQL; sin conocerlo también se aprenden las cosas básicas para construir un dashboard decente. No es estrictamente necesario para los requisitos del challenge.

**Consejo para el dashboard:** No se valora la complejidad sino la claridad. El mayor reto de un dashboard es mantenerlo simple. En grupos de 3-4, cada miembro puede encargarse de diseñar 2 componentes, resultando en 6-8 componentes en total, suficiente para una presentación decente.

### PAM y exportación de datos

Desde Studio también se puede crear un Process Adherence Manager (PAM) dentro de los paquetes. Se mina el modelo a partir de la realidad del proceso (seleccionando las variantes consideradas ideales) y Celonis muestra directamente las desviaciones. Se puede descargar el BPMN resultante.

Los dashboards se pueden exportar a PDF (estático), pero no de manera interactiva. Se pueden añadir imágenes y logos a los componentes del dashboard.

### Arquitectura de datos y semántica (debate con alumnos)

Se discutió dónde encaja Celonis en la arquitectura empresarial de una empresa moderna:
- **Operaciones diarias**: a través de Task Mining, que monitorea el tiempo que un usuario pasa dentro de un software (caso de uso con Telefónica y los operadores del 1004).
- **Capa de datos (Data Corp)**: gestión de la relación entre logs de eventos e información adicional, creación de modelos de datos.
- **Capa semántica**: el Process Intelligence Graph (el gemelo digital de los procesos) transforma los datos a contexto de negocio.
- **Consumo**: visualización, copilotos con IA, automatización.

La capa semántica es clave porque si seguimos cargando tablas físicas sin una semántica bien construida, replicamos el problema que ya existía en otro sistema informático. Celonis entra en cada una de estas líneas. La semántica de los modelos es importantísima especialmente de cara a la inteligencia artificial.

**Sobre la digitalización como prerrequisito:** Si los procesos no están digitalizados, esta tecnología no se puede utilizar. Primero hay que hacer un proceso de digitalización completo e íntegro. A partir de esa digitalización, con solo un log de eventos (Case ID + Activity + Timestamp) ya se puede aplicar Process Mining.

### Trabajo en grupo y próximos pasos

Para el challenge, un "capitán" por equipo se encargará de hacer la carga de los datos (2 tablas) y dar acceso al resto de los miembros del grupo a su misma licencia. Cada miembro puede encargarse de diseñar 2 componentes del dashboard. Entre todos los miembros del equipo se construye el dashboard completo. El miércoles se explicará cómo invitar a otros usuarios a la propia licencia de Celonis.

---

## Transcripción — Futuro de Process Mining (Eugenio Hernández)

<!-- Fuente: Video Futuro de Process Mining - Eugenio Hernández.vtt -->

### Introducción — Los 3 ejes del futuro de Process Mining

Esta es la penúltima sesión antes de las presentaciones del lunes. El futuro de Process Mining se engloba en 3 aspectos principales:

1. **Object Centric Process Mining**: un nuevo enfoque frente al Case Centric Process Mining tradicional con el que se ha estado trabajando hasta ahora.
2. **Action Flows**: la unión con otro tipo de tecnologías (automatización mediante APIs) para resolver más rápido y de manera más efectiva los problemas encontrados.
3. **Process Intelligence**: la evolución de la minería de procesos hacia una nueva categoría que incorpora inteligencia artificial.

### 1. Object Centric Process Mining

**El enfoque tradicional (Case Centric Process Mining):**

El enfoque más tradicional analiza los procesos de manera individual, a partir de identificadores de casos y de un log de eventos tradicional. Se centra en esa secuencia de actividades, en encontrar las que no aportan tanto valor, tratar de eliminarlas y hacer más eficiente ese proceso de manera individual.

El problema es que en las empresas los procesos no funcionan de manera independiente. Volviendo al ejemplo de la pizzería: el proceso de pedidos (order to delivery) está conectado con el proceso de compras. Tenemos que tener todos los ingredientes lo más frescos posibles, tenemos que ir haciendo predicciones de cómo va a ser el proceso de ventas para alinear el proceso de compras, y tenemos que ver qué relación tienen esos 2 procesos para que sean lo más eficientes posible.

Hasta hace 3-4 años, cuando hablábamos con diferentes clientes de Celonis, les decíamos "hay que analizar de manera independiente el proceso". Llegó un momento en que empezamos a comentar que hay un nuevo enfoque, una nueva manera de utilizar esta tecnología: relacionando varios de los procesos mediante el concepto de objeto.

**El nuevo enfoque — Object Centric Process Mining:**

Surgió del mundo académico por parte del profesor **Wil van der Aalst**. Hace aproximadamente 6-7 años empezó a hacer investigaciones y publicaciones sobre este nuevo enfoque. Hace 3-3,5 años es cuando se empezó a llevar al mundo comercial, iniciándose una transición no solo en Celonis sino en muchos softwares de Process Mining de Case Centric a Object Centric.

Lo que hace principalmente este enfoque es entender la relación que hay entre varios procesos que trabajan de manera simultánea o siguiendo justo después de que acabe otro, y buscar una manera diferente de relacionar todos esos procesos mediante objetos.

**Reacción de los clientes:** Nosotros pensábamos que iba a ser un cambio demasiado complejo para los clientes a la hora de entender el concepto de objeto y la relación entre los procesos. Todo lo contrario: nos dijeron "es exactamente así como queremos operar, es exactamente así como es la realidad de nuestro negocio. Los procesos no son independientes, los procesos están conectados unos con otros". La primera empresa pionera en España que apostó por este nuevo enfoque fue una farmacéutica que quería entender la relación entre el proceso de compra de ingredientes activos, la fabricación de pastillas y los pedidos y entrega de pastillas.

**Terminología nueva en Object Centric:**
- **Objeto**: puede ser físico o digital. Ejemplos: un usuario, un pedido (sales order), los diferentes ítems de ese pedido (order items), una entrega (delivery), una factura (invoice).
- **Actividad**: no es nueva en sí, pero ahora una actividad puede pertenecer a varios objetos.
- **Relación (object-to-object)**: cómo se relacionan los objetos entre sí a través de las actividades.

**Beneficios:**
- Es más rápido entender el valor que se da al aplicar la tecnología.
- Es más verídico a la hora de analizar la relación entre más de un proceso.
- Permite ver cuál ha sido un bottleneck en un proceso de compras que está afectando al proceso de ventas. Ejemplo: si cada vez que se pide pizza de pepperoni se aumenta el número de pasos (como llamar al cliente para decirle que no hay pepperoni), sin entender el proceso de compra no podemos entender del todo por qué tenemos que realizar actividades adicionales en el proceso de ventas.

**Retos del enfoque tradicional (Case Centric) que resuelve Object Centric:**
- Determinar cuál es el identificador de caso a utilizar.
- Múltiples logs de eventos relacionados que no se podían analizar en conjunto.
- Estar enfocados solamente en una perspectiva.

**¿Por qué el challenge se hizo con Case Centric y no con Object Centric?**

Se debatió si plantear el reto con Object Centric o con Case Centric. La decisión fue usar Case Centric porque:
- Entendiendo los conceptos fundacionales (la minería de procesos tradicional con Case Centric) es fácil entender esa relación entre procesos y pasar a Object Centric.
- Hubiera sido más complejo pedir trabajar con muchos logs de eventos a la vez, con muchos objetos a la vez, en el poco tiempo disponible.
- Para alguien que quizás no ha estado en el mundo de los procesos de manera profesional, quizás no le resulta tan fácil esa interrelación.
- Si solo se hubiera trabajado con Object Centric, faltaría la base fundacional de entender un proceso de manera individual.

Si en un futuro se quiere dedicar uno profesionalmente a esta tecnología, no habrá ningún problema en entender el salto de Case Centric a Object Centric.

**Demostración práctica — Object Centric en Celonis:**

En la licencia académica hay un caso de uso de Object Centric: "Object Centric Order Management" (caso número 6 en la sección de Apps). Este caso fue diseñado en conjunto con un profesor de la Universidad Politécnica de Múnich (TUM) especializado en minería de procesos y automatización.

En el Variant Explorer del caso Object Centric se puede cambiar de objeto: de Sales Order a Customer Invoice Item, por ejemplo, para ver cuántas variantes existen analizando el objeto factura (346.000 facturas que se han producido de solo 4 maneras diferentes, siendo la más común: Create Invoice → Send Invoice → Pay Invoice, en el 87% de los casos).

En el Process Explorer del caso Object Centric se puede ver la relación entre objetos: el objeto Sales Order tiene sus actividades (crear items, confirmar pedido, crear entrega, enviar bienes, crear factura), y cuando se añade el objeto Customer Invoice se ve que hay una relación en la actividad de creación de la factura. Se puede ir añadiendo más objetos y más conexiones para ver cómo va aumentando la complejidad y la riqueza del análisis.

**Preguntas de práctica — Object Centric Order Management:**

1. ¿Cuáles son los principales objetos en cuanto a recurrencia? **Sales Order Items** (1,18 millones — opción B). Se obtiene desde el Process Explorer reduciendo conexiones y eventos al mínimo y observando el número junto a cada objeto.
2. ¿Cuál es el evento de inicio más común para un Sales Order? **Create Sales Order** (opción C). Es no solo el más común sino el único: el 100% de los 441.000 sales orders empieza con esa actividad.
3. ¿Qué variante del objeto Sales Order resulta en el menor throughput time? **Create Sales Order → Create Sales Order Item → Produce Order** (opción A). Se obtiene desde el Variant Explorer seleccionando el objeto Sales Order y ordenando por average throughput time de menor a mayor.

### 2. Action Flows — Automatización de procesos

Action Flows es una herramienta de automatización que tiene Celonis. Una vez que se han encontrado las ineficiencias en un proceso, es posible hacer acciones automatizadas mediante conexiones entre diferentes programas a través de APIs, utilizando una plataforma iPaaS (Integration Platform as a Service). La automatización es una de las posibles consecuencias para resolver esos problemas de los procesos que no están funcionando bien.

Esta tecnología procede del motor de **Make** (anteriormente llamado Integromat), una empresa de la República Checa que nació como una iPaaS para hacer conexiones mediante APIs de diferentes programas. Es similar a otros software conocidos como Zapier o N8N. Celonis compró Integromat/Make hace unos años e incorporó ese motor a Celonis bajo el nombre de Action Flows. Make también existe de manera independiente con su propia marca.

**Demostración práctica — Action Flows:**

Se creó un ejemplo desde Studio dentro de un paquete (el de la pizzería creado anteriormente):

1. Clic en "Create" → seleccionar "Automation" → asignar nombre (ej. "Test Action Flow").
2. Se puede definir un trigger: por ejemplo, "Watch Trigger" conectado al módulo de Celonis para monitorear datos en tiempo real.
3. Se añaden módulos: por ejemplo, enviar un mensaje de WhatsApp al jefe cada vez que se llegue al pedido número 50 del día.
4. Se puede añadir un "Router" para crear bifurcaciones: si se llegó a 50 pizzas margaritas, enviar un correo a un responsable; si se llegó a un mínimo de 50 pizzas pepperoni, enviar un mensaje al responsable de compras de alimentos frescos porque los inventarios pueden estar por debajo del rango.

Los programas disponibles para conectar son numerosos (Gmail, WhatsApp, Telegram, Twitter, etc.) con APIs prediseñadas. Si hay algún programa para el que no se tenga una API prediseñada, se puede construir; hay instrucciones en el Help Center de Celonis. Make también tiene módulos de IA (como OpenAI) que permiten crear flujos con lenguaje natural.

Cuando se trabaja con Action Flows dentro de Celonis, la automatización está relacionada con el proceso y conectada a los dashboards construidos. Si se quiere usar Make de manera más independiente (como conectar Twitter con WhatsApp sin pasar por Celonis), también se puede.

**Casos de uso reales de Action Flows:**
- Empresas con muchas sedes que monitorizan continuamente la gestión de inventario: cada vez que el inventario pasa de cierto stock, se lanza una comunicación (email, SMS, WhatsApp) al encargado del inventario regional de esa planta.
- Recibir un resumen diario automático de todas las actividades de los comerciales de una sede.

### 3. Process Intelligence — La IA en la minería de procesos

**Evolución del nombre de la categoría:**

La minería de procesos está cambiando. Está evolucionando hacia una nueva categoría de conocimiento que se llama **Inteligencia de Procesos**. Gartner (la consultoría tecnológica que evalúa los diferentes proveedores de software en varias categorías mediante sus Magic Quadrants) ha empezado a analizar esta categoría. Hasta ahora lo hacía como "Process Mining"; a partir de ahora lo hará como "Process Intelligence" (o quizás separando ambas, todavía no estaba claro en el momento de la sesión).

¿Qué es Process Intelligence? Básicamente incorpora inteligencia artificial a la minería de procesos tradicional.

**El problema de los LLMs sin contexto empresarial:**

Lo que se ha estado viendo hasta hace año y medio aproximadamente: cuando una empresa quiere saber cómo mejorar, por ejemplo, su on-time delivery rate, y le pregunta a Gemini, a Claude o a ChatGPT, lo que obtiene son opciones genéricas con un contexto que esos LLMs encuentran en información pública de Internet. No dan ese contexto empresarial específico.

Con Celonis se pretende dar ese contexto empresarial, porque toda esa información ha sido previamente recogida en la capa de datos, en el modelo de datos, y posteriormente se visualiza al ver el gemelo digital. Entonces, ¿por qué no explotar esa información? ¿Por qué no ayudar a esas empresas a aunar el mundo de los LLMs con el mundo de la minería de procesos?

Mediante esta unión se puede dar ese contexto empresarial para que las respuestas de los LLMs sean lo más detalladas posibles y con cifras reales del negocio. Por ejemplo: "¿Podemos mejorar? Podemos pasar de un 61% a un 78% (que es la media de la industria) cambiando el material en llantas en nuestra planta de tal ciudad de Alemania, o ajustando los límites de crédito para los clientes tal y cual".

**Casos de uso de IA que se habían trabajado hasta hace un año y medio:**
- Soporte para código de desarrolladores (copilots para ingenieros de software).
- Chatbots para apoyo al cliente (postventa, resolución de dudas, intranet).
- Búsqueda de información dentro de la plataforma de gestión de la información interna de la empresa.

**Nuevas oportunidades abiertas por la IA en el contexto de procesos:**
- Automatización de sustituciones de producto.
- Automatización de secciones de procesos que hasta ese momento no se habían explorado con IA.
- Hacer más eficiente la creación de modelos de datos muy complejos (con más de 10-15 tablas): ayudar a encontrar los foreign keys de manera más eficiente.
- Ayudar en la capa semántica para hacer más rápida la transformación de datos a contexto de negocio.

**Dónde encaja Celonis en la arquitectura empresarial:**

La arquitectura típica de una empresa moderna grande incluye:
- **Operaciones**: Office, Oracle/ERP, CRM, ITSM (ServiceNow), HRMS, etc.
- **Capa de datos**: data lakes, Data Bricks, Snowflake, etc.
- **Capa semántica**: transforma los datos a contexto de negocio (salud de los clientes, riesgo de churn, satisfacción de consumidores, etc.).
- **Consumo**: plataformas de visualización (Tableau, Power BI) y automatización (Power Platform, UiPath, etc.).

Celonis entra en cada una de estas líneas: en operaciones (Task Mining), en la capa de datos (gestión de la relación entre logs de eventos e información adicional, modelos de datos), en la capa semántica (Process Intelligence Graph, el gemelo digital) y en el consumo (visualización, copilotos con IA, automatización con Action Flows).

**Task Mining con Telefónica:** Se aplicó la tecnología de Task Mining (que monitorea el tiempo que un usuario pasa dentro de diferentes herramientas en su escritorio) con los operadores del 1004 de Telefónica para entender cómo hacer más eficiente el uso de las diferentes herramientas que tienen esos trabajadores. Fue un caso de uso bastante exitoso que se hizo hace 3-4 años.

**Demostración práctica — Process Copilot:**

Para activar los servicios de IA en la licencia académica: Admin & Settings → AI Settings → "Enable AI Services" → aceptar 2 popups de términos y condiciones → activar los proveedores de IA que se quieran (Claude, GPT — en este ejemplo GPT funcionó bastante bien con el caso de la pizzería).

Una vez activado, desde Studio → Case Centric Process Analytics → Pizzería Mamma Mia → en la pestaña Overview aparece el icono "AI Tools":
- **Summarize**: genera un pequeño resumen de lo que se está viendo en el dashboard. Ejemplo: "La pizzería ha procesado 1.998 pedidos y ha generado 14.000 EUR en beneficios. Sin embargo, hay posibles mejoras porque hay un conformance rate del 33% y la satisfacción del cliente es baja (2,3 sobre 5). Las pizzas pequeñas dominan las ventas y hay más pedidos los fines de semana."
- **Create Process Copilot**: genera en tiempo real un copiloto al que se le pueden hacer preguntas dependiendo de las variables que se hayan añadido al modelo. Se pueden añadir métricas en "Configuration → Knowledge Input" (ej. número de variantes, events per case, process variant, total throughput time). Una vez configurado, se le pueden hacer preguntas en español: "¿Cuál es mi variante más común?" → responde con la variante más común y detecta que hay una duplicación (llamada al cliente posiblemente para confirmar el pedido). También se pueden hacer preguntas como "¿cómo hacer más eficiente nuestro proceso?", y responde con información concreta basada en los datos (tasa de conformidad muy baja, impacto en eficiencia, satisfacción del cliente baja, etc.).

La idea es democratizar la visualización de estos dashboards e incluso la creación de los mismos: basándose en el análisis de los datos, identificar las principales oportunidades para hacer el proceso más eficiente, con cifras reales del propio negocio en lugar de respuestas genéricas de Internet.

### Reflexiones finales sobre el futuro

En 2-3 años, quizás los dashboards ya sean algo del pasado o queden en un segundo plano. Los dashboards requieren entender la lógica de cómo construirlos, las variables, las métricas y los modelos de datos. Pero si las tecnologías LLM pueden dar esas respuestas con la inmediatez que permiten, herramientas como Tableau o Power BI podrían quedarse atrás frente a esa inmediatez.

Hacia eso es hacia donde está girando ahora mismo el interés y la demanda, y también hacia donde Celonis está desarrollando más: hacia el mundo de la inteligencia artificial, no solo en la interfaz del usuario final sino también en cómo hacer más eficientes los modelos de datos, en cómo utilizarla en la capa semántica para dar mayor rapidez al entendimiento y la transformación de los datos a contexto de negocio.

Lo que se va a quedar es esa base: la objetividad a la hora de analizar los procesos, entender que el dato es importantísimo. Hay que entenderlo bien para luego utilizar la inteligencia artificial de la manera más eficiente posible.

**Hoja de ruta de Celonis con IA (lo compartido en la sesión):**

- El principal interés actualmente está en la parte del **data layer**: hacer más eficiente la extracción de información de los diferentes módulos, la construcción de modelos de datos muy complejos (encontrar foreign keys, relaciones entre tablas de manera más rápida con ayuda de IA).
- De manera paralela, capacitar a todos los trabajadores de Celonis en el uso de la inteligencia artificial para que salgan más y más casos de uso.
- A futuro, probablemente la interfaz de Celonis irá reduciendo el peso de los dashboards y dando más peso a los copilotos, aunque la línea exacta de tiempo es incierta.
