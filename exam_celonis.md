# Práctica Individual Celonis — Pizzeria Mamma Mia

<!-- AI_CONTEXT_START
Fichero de preparación del examen individual "Práctica Individual Celonis - Pizzeria Mamma Mia".
Curso: Microcredencial subvencionada en Inteligencia de Procesos. Ed. I — UCLM + Celonis.
Cierre: 2026-05-17 23:59. Intentos permitidos: 2. Calificación: promedio de intentos.
El examen es un cuestionario en el campus sobre el proceso Order-to-Cash de una pizzería analizado con Celonis.
Los datos de práctica están en: 04-Inteligencia-Procesos-Celonis/datos-pizza/
- 8c Pizza_Customer Info.xlsx — dimensión cliente
- 8c Pizza_Case 123.xlsx — tabla de casos (pedidos)
- 8c Pizza_Event.xlsx — tabla de eventos (actividades + timestamps)
Join key entre tablas: Case ID (case_key o similar).
Este fichero registra las preguntas del examen y sus respuestas razonadas con todo el contenido del curso.
AI_CONTEXT_END -->

---

## Contexto del examen

| Campo | Valor |
|-------|-------|
| Nombre | Práctica Individual Celonis - Pizzeria Mamma Mia |
| Tipo | Cuestionario individual (alternativa al challenge grupal) |
| Cierre | 2026-05-17 23:59 |
| Intentos | 2 |
| Calificación | Promedio de los intentos |
| Plataforma | Celonis Academic Alliance |

---

## El proceso de la pizzería — Contexto del caso

El caso de la pizzería fue el **ejemplo de aprendizaje principal** de las sesiones de Eugenio Hernández (bloque 04). Se usó para enseñar a construir el Data Model en Celonis antes de pasar al challenge de Woodcorp.

### Proceso modelado
Proceso **Order-to-Delivery** de una pizzería: desde que se recibe un pedido hasta que se entrega.

### Datos disponibles (3 tablas Excel)

| Fichero | Tipo de tabla | Descripción |
|---------|---------------|-------------|
| `8c Pizza_Customer Info.xlsx` | **Dimensión** | Datos de clientes (Customer Info) |
| `8c Pizza_Case 123.xlsx` | **Case Table** | Tabla de casos — cada fila es un pedido |
| `8c Pizza_Event.xlsx` | **Activity Table** | Event log — cada fila es una actividad/evento de un pedido |

### Relación entre tablas
- **Case Table ↔ Activity Table**: relación `1 caso → N actividades` (un pedido tiene muchos pasos)
- **Join key**: `Case ID` (campo común entre la tabla de casos y la de eventos)
- La relación **nunca es al revés**: una actividad no puede pertenecer a N pedidos

### Cómo cargar en Celonis (pasos)
1. **Data Integration** → New Data Pool → Create from Scratch → nombre: `UCLM [nombre]`
2. Connect to Data Source → Upload Files → seleccionar los 3 Excel
3. Para cada tabla: Configure Data Schema → confirmar tipos (string, integer, datetime)
4. Importar ambas tablas (esperar tick verde)
5. **Data Models** → Add Data Model → seleccionar las tablas
6. Configurar **Activity Table**: columnas → `Case ID`, `Activity Name`, `Timestamp`
7. **Foreign Key**: relacionar Case Table (1) → Activity Table (N) por `Case_Key`
8. Data Loads → Load Data Model
9. **Studio** → New Space → seleccionar el Data Model → crear Package

> **Error frecuente**: hacer la relación al revés (actividad → N casos). Celonis a veces lo corrige automáticamente, pero si el Variant Explorer no muestra datos correctos hay que rehacer la relación.

---

## Conceptos clave para el examen

### Process Mining — Fundamentos

| Concepto | Definición |
|----------|------------|
| **Event Log** | Registro de eventos con mínimo: Case ID, Actividad, Timestamp |
| **Case** | Instancia del proceso (= un pedido de pizza) |
| **Activity** | Paso/evento dentro del proceso (= preparar masa, meter al horno...) |
| **Trace** | Secuencia de actividades de un case concreto |
| **Variant** | Grupo de cases con la misma secuencia de actividades |
| **Happy Path** | Variante ideal/esperada del proceso (la más eficiente y correcta) |
| **Discovery** | Algoritmo que genera un modelo de proceso a partir del event log |
| **Conformance** | Compara el modelo ideal (happy path) con el log real para detectar desviaciones |
| **Throughput Time** | Tiempo total de un case de principio a fin |
| **Retrabajo** | Repetición de una actividad dentro del mismo case |

### Celonis — Elementos de la plataforma

| Elemento | Función |
|----------|---------|
| **Data Pool** | Contenedor donde se cargan los datos fuente (CSV, Excel, BD) |
| **Data Model** | Modelo que relaciona las tablas (Case Table + Activity Table) |
| **Studio** | Entorno donde se construyen los dashboards y análisis |
| **Package/Space** | Agrupación de vistas y componentes de análisis |
| **Variant Explorer** | Componente que muestra todas las variantes del proceso y su frecuencia |
| **Process Explorer** | Vista del grafo del proceso (DFG — Directly-Follows Graph) |
| **PAM (Process Adherence Manager)** | Define el modelo ideal y mide conformance |
| **Action Flows** | Automatizaciones que conectan Celonis con otros sistemas |
| **PQL** | Process Query Language — lenguaje de consultas de Celonis |
| **Knowledge Model** | Capa de KPIs reutilizables definidos en PQL |

### BPMN — Elementos básicos

| Elemento | Tipo | Descripción |
|----------|------|-------------|
| Evento inicio | Círculo fino | Dispara el proceso |
| Evento fin | Círculo grueso | Termina el proceso |
| Tarea | Rectángulo redondeado | Actividad/trabajo a realizar |
| Gateway XOR | Rombo con X | Decisión exclusiva (solo un camino) |
| Gateway AND | Rombo con + | Paralelismo (todos los caminos) |
| Gateway OR | Rombo con O | Uno o más caminos |
| Pool | Contenedor grande | Participante del proceso |
| Lane | División del pool | Rol/departamento dentro del participante |
| Flujo de secuencia | Flecha sólida | Orden de actividades |
| Flujo de mensaje | Flecha discontinua | Comunicación entre pools |

### BPM — Ciclo de vida del proceso

1. **Diseño & Análisis** — modelar el proceso AS-IS, identificar mejoras, diseñar TO-BE
2. **Configuración** — implementar el proceso en un BPMS o RPA
3. **Ejecución** — el proceso corre y genera el event log
4. **Evaluación** — analizar el log con Process Mining → volver al diseño (mejora continua)

### Áreas del Process Mining

| Área | Qué hace |
|------|----------|
| **Discovery** | Extrae el modelo real del proceso desde el event log |
| **Conformance Checking** | Detecta desviaciones respecto al modelo ideal |
| **Enhancement / Performance** | Añade dimensiones de tiempo, coste, frecuencia al modelo |
| **Predictive Mining** | Predice comportamientos futuros del proceso |

---

## El Challenge Woodcorp — Referencia cruzada

Aunque el examen individual es sobre la pizzería, el challenge grupal (Woodcorp O2C) enseña los mismos conceptos aplicados a mayor escala. Referencia para entender preguntas comparativas:

### Dataset Woodcorp
- **~20.000 cases** (pedidos Order-to-Cash)
- **7.690 variantes** — la variante más común cubre solo el 9% de los casos (proceso muy disperso)
- **2 tablas**: Case Table + Activity Table (join por `CASE_KEY`)

### Actividades del proceso O2C Woodcorp (Happy Path)
1. Order received
2. Confirm sale
3. Check Credit Score
4. Start production
5. Finished production
6. Load shipment
7. Goods delivered

### Actividades de desviación (fuera del happy path)
- Change price
- Change quantity
- Change delivery date
- Change production start date
- Credit order block

### KPIs del Challenge
| KPI | Descripción |
|-----|-------------|
| **OTD** (On-Time Delivery) | % de pedidos entregados antes de la fecha prometida. Objetivo: ≥ 80% |
| **OTIF** | On-Time In-Full — entregado a tiempo Y en la cantidad correcta |
| **Days to Deadline** | `DAYS_TO_DEL_DEADLINE` — positivo = entregado antes, negativo = tarde |
| **Penalización** | 0,75 € por cada kg entregado tarde |
| **Conformance Rate** | % de cases que siguen el happy path |

### Columnas clave de los CSV
**Case Table**: `CASE_KEY`, `DELIVERY_COMPANY`, `PRODUCT_TYPE`, `FACTORY`, `ORDERED_QUANTITY`, `DELIVERED_QUANTITY`, `DAYS_TO_DEL_DEADLINE`, `ORDER_TOLERANCE_MET`, `ORDER_DATE_MET`, `DELIVERED_DATE`, `PROMISED_DATE`, `CUST_COUNTRY`, `ORDER_VALUE`, `UNIT_PRICE`, `WAREHOUSE_TYPE`

**Activity Table**: `CASE_KEY`, `ACTIVITY_EN`, `EVENTTIME`, `SORTING`

---

## Preguntas del examen y respuestas

> Estado: preguntas registradas. Respuestas pendientes de confirmar con capturas de Celonis (Pizzeria Mamma Mia).

---

### Pregunta 1 — Número total de variantes

**Enunciado completo:**
¿Cuántas variantes de proceso diferentes existen?

**Opciones:**
- a) 8
- b) 207
- c) Ninguna de las anteriores.
- d) 378

**Respuesta correcta:** b) 207

**Razonamiento:**
El Variant Explorer muestra claramente "1 of 207 variant" — hay 207 variantes diferentes en el proceso de la pizzería.

---

### Pregunta 2 — Casos cubiertos por la primera variante

**Enunciado completo:**
¿Cuántos casos cubre la primera variante?

**Opciones:**
- a) Ninguna de las anteriores.
- b) 2.000
- c) 378
- d) 207

**Respuesta correcta:** c) 378

**Razonamiento:**
El Variant Explorer muestra "378 of 2K cases" para la variante 1. La opción d) también es 207 (número de variantes, no de casos). La respuesta correcta es 378.

---

### Pregunta 3 — Casos cubiertos por las tres primeras variantes

**Enunciado completo:**
¿Cuántos casos están cubiertos por las tres primeras variantes?

**Opciones:**
- a) 851
- b) Ninguna de las otras respuestas.
- c) 192
- d) 659

**Respuesta correcta:** a) 851

**Razonamiento:**
Variant Explorer expandido muestra: Variante 1 = 378 casos, Variante 2 = 281 casos, Variante 3 = 192 casos. Suma: 378 + 281 + 192 = **851**.

---

### Pregunta 4 — Qué muestra la primera variante

**Enunciado completo:**
¿Qué muestra la ruta inicial (primera variante)?

**Opciones:**
- a) La ruta inicial muestra el proceso objetivo 'a ser' (to be).
- b) La ruta inicial muestra el proceso 'a ser' (to be) más frecuente en los datos de registro.
- c) La ruta inicial muestra el proceso completo 'tal cual' (as is).
- d) La ruta inicial muestra el proceso 'tal cual' (as is) más frecuente en los datos de registro.

**Respuesta correcta:** d)

**Razonamiento:**
El Variant Explorer de Celonis muestra variantes extraídas del event log real — es decir, el AS-IS (tal cual ocurre en realidad). La primera variante es la secuencia de actividades más frecuente observada en los datos reales, no un modelo diseñado TO-BE. Por tanto, es el proceso "tal cual" (AS-IS) más frecuente en los datos de registro.

**Referencia:** Bloque 03 y 04 — definición de variante y Discovery (AS-IS vs TO-BE).

---

### Pregunta 5 — Número de actividades del happy path

**Enunciado completo:**
¿De cuántas actividades consta el camino feliz (variante más común)?

**Opciones:**
- a) 15
- b) 10
- c) 8
- d) 7

**Respuesta correcta:** c) 8

**Razonamiento:**
La variante 1 (happy path) tiene: Order by phone → Start preparing pizza → Start baking pizza → Baking pizza ready → Plan route → Departure pizza → Pizza arrives at customer → Payment customer. Son **8 actividades** del proceso (sin contar Start y End, que son eventos de control, no actividades). La captura del Variant Explorer confirma exactamente esta secuencia.

---

### Pregunta 6 — Pizzas vendidas con el happy path

**Enunciado completo:**
¿Cuántas pizzas se han vendido con el camino feliz?

**Opciones:**
- a) 119
- b) 1.830
- c) 378
- d) 1.330

**Respuesta correcta:** c) 378

**Razonamiento:**
La variante 1 (happy path = Order by phone sin desviaciones) cubre 378 casos según el Variant Explorer ("378 of 2K cases"). Esas son las pizzas vendidas siguiendo el camino feliz.

---

### Pregunta 7 — Tiempo de espera medio de producción en el happy path

**Enunciado completo:**
¿Cuál es el tiempo de espera medio de producción en minutos en el camino feliz?

**Opciones:**
- a) 40.99
- b) No hay forma de saberlo
- c) 43
- d) 41.7

**Respuesta correcta:** d) 41.7

**Razonamiento:**
Filtrando solo la variante 1 (happy path), la vista Customer Satisfaction muestra "Average Time to Delivery: 41.70 min". El 40.99 es el valor global (todas las variantes). La pregunta pregunta específicamente "en el camino feliz", por tanto la respuesta correcta es **41.7**, que coincide exactamente con la opción d).

---

### Pregunta 8 — Índice de satisfacción del cliente en el happy path

**Enunciado completo:**
¿Cuál es el índice de satisfacción del cliente del camino feliz?

**Opciones:**
- a) 3 de 5
- b) 2 de 5
- c) 4 de 5
- d) 5 de 5

**Respuesta correcta:** a) 3 de 5

**Razonamiento:**
Filtrando solo la variante 1 en Customer Satisfaction, Celonis muestra "Average Customer Satisfaction: 3.06 out of 5". El breakdown confirma que el 64.29% de los casos del happy path tienen puntuación 3, el 20.9% tienen 4, y el 14.81% tienen 2. La media de 3.06 redondea a **3 de 5**.

---

### Pregunta 9 — Descripción de la 4ª variante más común

**Enunciado completo:**
Visualice las cuatro primeras variantes en el explorador de variantes ¿Cómo es la 4ª variante más común?

**Opciones:**
- a) La pizza está lista pero hay que hornearla de nuevo.
- b) La pizza se pide por teléfono pero hay que volver a llamar al cliente.
- c) La pizza se pide en el mostrador.
- d) La pizza se pide a través del sitio web pero hay que volver a llamar al cliente.

**Respuesta correcta:** b) La pizza se pide por teléfono pero hay que volver a llamar al cliente.

**Razonamiento:**
La variante 4 (173 casos, 9%) muestra en el Process Explorer: Order by phone → Start preparing pizza → bucle con Call Customer (173 veces) → Start baking pizza → Baking pizza ready → Plan route → Departure pizza → Pizza arrives at customer → Payment customer. La actividad diferencial respecto al happy path es "Call Customer" intercalada durante la preparación — es un pedido por teléfono donde hay que volver a llamar al cliente.

---

### Pregunta 10 — Objetivo de "Pedir por teléfono"

**Enunciado completo:**
¿Cuál es el objetivo de la actividad "Pedir por teléfono" en el proceso de pedido de pizza?

**Opciones:**
- a) Es una de las tres formas en que se pide pizza y se toman 1.998 pedidos de esa manera.
- b) Es la única forma en que se pide pizza y se toman 1.117 pedidos de esa manera.
- c) Es la única forma en que se pide pizza y se toman 159 pedidos de esa manera.
- d) Es una de las tres formas en que se pide pizza y se toman 1.219 pedidos de esa manera.

**Respuesta correcta:** d) Es una de las tres formas en que se pide pizza y se toman 1.219 pedidos de esa manera.

**Razonamiento:**
El Process Explorer muestra al clicar sobre "Order by phone": **1.219 of 1.998 cases (61%)**, con Activity Frequency de 1.22K veces. Hay tres canales de pedido (teléfono: 1.219 cases, mostrador: 390 cases, web: 338 cases) más un 4º camino directo a cocina (136 cases). Por tanto no es la única forma (descarta b y c) y el número exacto es 1.219 (descarta a que dice 1.998).

---

### Pregunta 11 — Variante más común para pedidos por web

**Enunciado completo:**
¿Cómo es la variante más común para las pizzas que se han pedido a través del sitio web?

**Opciones:**
- a) Ninguna de las anteriores.
- b) El cliente paga con tarjeta de crédito antes de que se prepare la pizza.
- c) Una vez recibido el pedido en el sitio web es necesario volver a llamar al cliente.
- d) El cliente cancela el pedido antes de que se entregue la pizza.

**Respuesta correcta:** c) Una vez recibido el pedido en el sitio web es necesario volver a llamar al cliente.

**Razonamiento:**
Filtrando por "Start order website" en el Variant Explorer, la variante 1 (64 cases, 19%) muestra la secuencia: Start order website → Approve order website → Receive order website → **Call Customer** → Start preparing pizza → Start baking pizza → Baking pizza ready → Plan route → Departure pizza → Pizza arrives at customer → Payment customer. La actividad diferencial respecto al happy path es "Call Customer" justo tras recibir el pedido web.

---

### Pregunta 12 — Pedidos por web el viernes

**Enunciado completo:**
¿Cuántos pedidos de pizza se han tomado a través de la web el viernes?

**Opciones:**
- a) 518
- b) 468
- c) 82
- d) 27

**Respuesta correcta:** c) 82

**Razonamiento:**
Con el filtro "Include all activity: Start order website" activo (338 cases web totales), el gráfico "Orders Received by Weekday" en la vista Overview muestra: 5 - Friday → # of Orders: 82.

---

## Guía rápida para responder preguntas

### Si la pregunta es sobre qué es un event log / case / activity
→ Un **case** es una instancia del proceso (un pedido). Una **activity** es un paso. El **event log** es la tabla con todos los eventos: mínimo `Case ID + Activity + Timestamp`.

### Si la pregunta es sobre cómo se relacionan las tablas en Celonis
→ Relación `1 Case → N Activities`. Join por `Case_Key`. La Activity Table es la que tiene la columna de timestamp y se configura como "Activity Table" en el Data Model.

### Si la pregunta es sobre variantes
→ Una **variante** es un grupo de cases que comparten exactamente la misma secuencia de actividades. El **Variant Explorer** de Celonis las muestra ordenadas por frecuencia.

### Si la pregunta es sobre conformance / happy path
→ El **happy path** es la secuencia ideal del proceso. El **conformance checking** (PAM en Celonis) mide qué % de cases sigue ese camino ideal y detecta las desviaciones.

### Si la pregunta es sobre Discovery
→ **Process Discovery** extrae automáticamente el modelo real del proceso desde el event log. Muestra el **DFG (Directly-Follows Graph)**: grafo que indica qué actividades se siguen entre sí y con qué frecuencia.

### Si la pregunta es sobre BPMN
→ Recordar los tipos de gateways: **XOR** (exclusivo, un camino), **AND** (paralelo, todos), **OR** (uno o más). Los **pools** son participantes, las **lanes** son roles dentro del pool.

### Si la pregunta es sobre BPM / ciclo de vida
→ Las 4 fases: **Diseño & Análisis → Configuración → Ejecución → Evaluación**. La Evaluación usa Process Mining para cerrar el ciclo de mejora continua.

### Si la pregunta es sobre Celonis específicamente
→ Flujo de trabajo en Celonis: `Data Pool → Data Model → Studio → Package → Componentes (Variant Explorer, Process Explorer, KPIs en PQL)`.
