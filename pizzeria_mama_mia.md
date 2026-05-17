# Pizzeria Mamma Mia — Datos extraídos de Celonis

<!-- Fuente: capturas del paquete académico Celonis "2: Pizzeria Mamma Mia in Views" -->

---

## KPIs globales (sin filtros)

| KPI | Valor |
|-----|-------|
| # of Orders (casos totales) | **1.998** |
| # of Customers | **293** |
| Total Revenue | **42.987 €** |
| Total Costs | **28.920 €** |
| Total Profit | **14.067 €** |
| Average Time to Delivery | **40.99 min** (objetivo: 30 min) |
| Average Customer Satisfaction | **2.31 out of 5** (objetivo: 3.50) |
| Conformance Rate | **32.98%** (PAM: 34.48%) |
| Automation Rate | **12.75%** |
| Rework Rate | **36.69%** (en pedidos con retrabajo: 733 pedidos) |

---

## Variant Explorer — Datos clave

| Campo | Valor |
|-------|-------|
| Total de variantes | **207** |
| Variante 1 — casos | **378** (19%, Avg TPT 42 min) |
| Variante 2 — casos | **281** (14%, Avg TPT 13 min) |
| Variante 3 — casos | **192** (10%, Avg TPT 1 h) |
| Variante 4 — casos | **173** (9%, Avg TPT 49 min) |
| Variante 5 — casos | **76** (4%, Avg TPT 12 min) |
| Variante 6 — casos | **64** (3%, Avg TPT 56 min) |
| Variante 7 — casos | **47** (2%, Avg TPT 1 h) |
| Variante 8 — casos | **47** (2%, Avg TPT 41 min) |
| Variante 9 — casos | **38** (2%, Avg TPT 38 min) |
| Variante 10 — casos | **30** (2%, Avg TPT 1 h) |
| Otras (197 variantes) | **672** (34%, Avg TPT 43 min) |
| **Top 3 variantes (suma)** | **851 casos** (378+281+192) |
| Variante 1 — canal de entrada | **Order by phone** |

### Actividades de la Variante 1 (happy path — Order by phone)
1. Start
2. Order by phone
3. Start preparing pizza
4. Start baking pizza
5. Baking pizza ready
6. Plan route
7. Departure pizza
8. Pizza arrives at customer
9. Payment customer
10. End

**Total: 10 nodos (Start + 8 actividades de proceso + End)**
**Actividades del proceso (sin Start/End): 8**

---

## Actividades totales del proceso

**15 actividades** identificadas en el Process Explorer (Activities 15 of 15):

Canales de pedido (4 caminos de entrada):
- **Order by phone**: 1.219 cases (61%) — actividad aparece 1.22K veces
- **Order at the counter (shop)**: 390 cases (20%)
- **Start order website** → Approve order website → Receive order website: 338 cases (17%)
- **Start preparing pizza directo** (sin canal de pedido): 136 cases (7%)

Producción:
- Start preparing pizza
- Start baking pizza
- Baking pizza ready

Entrega:
- Plan route
- Departure pizza
- Pizza arrives at customer

Pago:
- Payment customer
- Payment via credit card

Otros / desviaciones:
- Call Customer (evento inesperado — desviación)
- Pizza received (?)

---

## Automation Rate por actividad

| Actividad | Automation Rate |
|-----------|----------------|
| Receive order website | 54.24% |
| Order by phone | 51.35% |
| Plan route | 50.76% |
| Start order website | 50.00% |
| Approve order website | 49.72% |
| Order at the counter (shop) | 48.71% |
| Payment via credit card | 46.22% |
| Baking pizza ready | 0.00% |
| Call Customer | 0.00% |

---

## Rework Rate por actividad

| Actividad | Rework Rate |
|-----------|------------|
| Start preparing pizza | 73.37% |
| Start baking pizza | 59.11% |
| Baking pizza ready | 54.40% |
| Departure pizza | 36.69% |
| Payment customer | 36.69% |
| Pizza arrives at customer | 36.69% |
| Plan route | 36.69% |
| Order by phone | 31.98% |
| Call Customer | 14.26% |

**Pedidos con retrabajo: 733** | Avg delivery time con retrabajo: **56.18 min** | Customer satisfaction con retrabajo: **1.02 out of 5**

---

## Conformance / PAM

- **Conformance rate: 34.48%**
- **20 tipos de desviaciones** detectadas

### Desviaciones principales

| Tipo | Actividad | Casos afectados | Impacto TPT |
|------|-----------|----------------|-------------|
| Occurred too often | Start preparing pizza | 730 (36.54%) | +15 min |
| Unexpected event | Call Customer | 476 (23.82%) | +5 min |
| Occurred too often | Start baking pizza | 446 (22.32%) | +21 min |
| Occurred too often | Baking pizza ready | 353 (17.67%) | +21 min |
| Occurred out of sequence | Departure pizza | 126 (6.31%) | +8 min |
| Violated exclusive gateway | Payment customer | 114 (5.71%) | -26 min |
| Occurred out of sequence | Start preparing pizza | (siguiente en lista) | — |

---

## Customer Satisfaction

| Puntuación | % de pedidos |
|-----------|-------------|
| 3 | 43.09% |
| 2 | 17.87% |
| 1 | 13.26% |
| 4 | 13.11% |
| Otros | 12.66% |

**Satisfacción media global: 2.31 / 5**
*(Con retrabajo: 1.02 / 5 — sin retrabajo implícitamente más alta)*

---

## Profit por Distribution Channel

| Canal | # Pedidos | Revenue | Costs | Profit |
|-------|-----------|---------|-------|--------|
| BestOrder Inc. | 483 | 89.583 € | 69.678 € | 19.904 € |
| Deliver Now... | 497 | 92.429 € | 68.791 € | 23.638 € |
| Deliveruu Inc. | 193 | 37.248 € | 28.821 € | 8.427 € |
| Feedera SE | 559 | 103.104 € | 74.530 € | 28.574 € |
| Heropizza L... | 67 | 13.121 € | 10.240 € | 2.882 € |
| Orderly SE | 94 | 17.763 € | 12.489 € | 5.273 € |
| TownExpres... | 105 | 18.578 € | 13.258 € | 5.320 € |

---

## Profit por Customer Type

| Tipo | # Pedidos | Revenue | Costs | Profit |
|------|-----------|---------|-------|--------|
| Adult | 332 | 62.191 € | 46.665 € | 15.526 € |
| Senior | 97 | 18.442 € | 13.377 € | 5.064 € |
| Student | 1.131 | 211.086 € | 160.964 € | 50.121 € |
| Teenager | 438 | 80.104 € | 56.799 € | 23.304 € |

---

## Profit por Customer Location (Munich Districts)

| Distrito | # Pedidos | Revenue | Costs | Profit |
|----------|-----------|---------|-------|--------|
| Munich District One | 914 | 169.059 € | 124.900 € | 44.159 € |
| Munich District Two | 231 | 44.129 € | 36.077 € | 8.052 € |
| Munich District Three | 358 | 65.785 € | 51.277 € | 14.508 € |
| Munich District Four | 337 | 63.290 € | 43.524 € | 19.766 € |
| Munich District Five | 158 | 29.561 € | 22.029 € | 7.533 € |

---

## Carbon Footprint

| Métrica | Valor |
|---------|-------|
| Total Carbon Emissions | 1.700 kg |
| Weight Transported | 1.239 kg |
| Distance Travelled | 11.491 km |
| Carbon Offset | 200 kg |
| Cost of Carbon Offset | 300 € |
| Net Carbon Emissions | 1.500 kg |
| Progress to Carbon Neutrality | 11.77% |

### Emisiones por modo de transporte
- Bike: 158 kg CO2 | 2.970 km | 575 kg peso
- Scooter: 211 kg CO2 | 1.816 km | 220 kg peso
- Car: 608 kg CO2 | 3.970 km | 285 kg peso
- Van: 723 kg CO2 | 2.735 km | 160 kg peso

---

## Data Model (Knowledge Model)

### KM - Pizzeria Mamma Mia
- **Pizzeria Case** (PIZZERIA_CASE)
- **Pizzeria Event Cases** — Case Table (PIZZERIA_EVENT_CASES)
- **Pizzeria Event Event Log** — Activity Table, Default (PIZZERIA_EVENT)

### KM - Pizzeria Carbon Emissions
- **Pizza Cases** — Case Table (PIZZA_CASES)
- **Pizza Customers** (PIZZA_CUSTOMERS)
- **Pizza Events Event Log** — Activity Table, Default (PIZZA_EVENTS)

---

## KPIs definidos en PQL (Knowledge Model)

| KPI | ID | Fórmula (resumen) |
|-----|----|--------------------|
| # of Customers | of_customers | COUNT(DISTINCT "Pizzeria_Case"."CU...") |
| # of Orders | of_orders | COUNT(DISTINCT "Pizzeria_Event_CA...") |
| Automation Rate | automation_rate | AVG(CASE WHEN "Pizzeria_Event"."AU...") |
| Average Customer Satisfaction | average_customer_s... | AVG("Pizzeria_Case"."CUSTOMER SATI...") |
| Average Time to Delivery | average_time_to_del... | AVG(CALC_THROUGHPUT("CASE_STAR...")) |
| Conformance Rate | conformance_rate | AVG(BPMN_CONFORMS("Pizzeria_Eve...")) |
| Number of Process Variants | NUMBER_OF_PROC... | COUNT(DISTINCT SHORTENED(VARIA...)) |
| Rework Rate | rework_rate | SUM(CASE WHEN PU_COUNT("Pizzze...")) |
| Total Costs | total_costs | SUM("Pizzeria_Case"."COSTS") |
| Total Profit | total_profit | KPI("total_revenue") - KPI("total_costs") |
| Total Revenue | total_revenue | SUM("Pizzeria_Case"."REVENUE") |

---

## Notas para el examen

- **Total pedidos: 1.998** (coincide con el # of Orders en todas las vistas)
- **Variantes: 207** (Variant Explorer: "1 of 207 variant")
- **Variante 1 (happy path): 378 casos** = 19% del total
- **Happy path = Order by phone** como canal de entrada
- **Tiempo medio entrega (global): 40.99 min**
- **Satisfacción media (global): 2.31/5**
- **Con retrabajo la satisfacción cae a 1.02/5**
- **Tres canales de pedido:** teléfono, mostrador (counter/shop), web (website)
- **"Call Customer"** es el evento inesperado más frecuente (desviación)
- El Variant Explorer con filtro web (Carbon Footprint Drilldown) muestra variante 1 con **347 casos de 1.31K** (144 variantes)
