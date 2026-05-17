# Curso: Inteligencia de Procesos con Celonis — UCLM

Repositorio de estudio de la microcredencial **Inteligencia de Procesos con Celonis** impartida por la Universidad de Castilla-La Mancha (UCLM), Ed. I — 2026, financiada por NextGenerationEU.

## Contenido del curso

| # | Bloque | Descripción |
|---|--------|-------------|
| 1 | [Fundamentos de BPM](01-Fundamentos-BPM/) | BPM, ciclo de vida, BPMS, modelos de proceso |
| 2 | [Modelado con BPMN](02-Modelado-Procesos-BPMN/) | BPMN 2.0, gateways, eventos, tareas, pools/lanes |
| 3 | [Fundamentos de Process Mining](03-Fundamentos-Inteligencia-Procesos/) | Event log, discovery, conformance, algoritmos |
| 4 | [Inteligencia de Procesos con Celonis](04-Inteligencia-Procesos-Celonis/) | Plataforma Celonis, Data Model, PQL, Variant Explorer |
| 5 | [Aplicación Práctica — Inetum](05-Aplicacion-Practica-Inetum/) | Caso real en administración pública española |
| 6 | [Challenge Woodcorp O2C](06-Challenge/) | Proceso Order-to-Cash, KPIs, análisis grupal |

## Estructura del repositorio

```
.
├── 01-Fundamentos-BPM/
│   ├── contenido.md              # Notas y conceptos clave
│   └── *.pdf                     # Materiales del ponente
├── 02-Modelado-Procesos-BPMN/
│   ├── contenido.md
│   ├── ejercicio/
│   └── *.pdf
├── 03-Fundamentos-Inteligencia-Procesos/
│   ├── contenido.md
│   └── *.pdf
├── 04-Inteligencia-Procesos-Celonis/
│   ├── contenido.md
│   ├── datos-pizza/              # Dataset Pizzeria Mamma Mia (Excel)
│   └── *.pdf
├── 05-Aplicacion-Practica-Inetum/
│   └── contenido.md
├── 06-Challenge/
│   ├── contenido.md
│   └── datos-woodcorp/           # Dataset Woodcorp O2C (CSV)
├── index.md                      # Índice completo del curso + glosario
├── exam_celonis.md               # Preguntas y respuestas del examen individual
└── pizzeria_mama_mia.md          # Datos y KPIs extraídos de Celonis
```

## Datasets de práctica

### Pizzeria Mamma Mia (examen individual)
Proceso **Order-to-Delivery** de una pizzería. Tres tablas relacionadas por `Case ID`:

| Fichero | Tipo | Descripción |
|---------|------|-------------|
| `8c Pizza_Case 123.xlsx` | Case Table | Un pedido por fila |
| `8c Pizza_Event.xlsx` | Activity Table | Event log (actividades + timestamps) |
| `8c Pizza_Customer Info.xlsx` | Dimensión | Datos de clientes |

**KPIs clave:** 1.998 pedidos · 207 variantes · happy path = 378 casos · satisfacción media 2.31/5

### Woodcorp O2C (challenge grupal)
Proceso **Order-to-Cash** de empresa ficticia de fabricación de palés. Dos tablas relacionadas por `CASE_KEY`:

| Fichero | Tipo | Descripción |
|---------|------|-------------|
| `Woodcorp O2C Case Table.csv` | Case Table | Atributos de cada pedido |
| `Woodcorp O2C Activity table.csv` | Activity Table | Event log con actividades y timestamps |

**KPIs clave:** ~20.000 casos · OTD objetivo 80% · OTD real ~64% · penalización 0,75 €/kg tarde

## Conceptos clave

- **Process Mining**: técnica en la intersección de Data Science y Process Science que extrae modelos de proceso reales a partir de event logs
- **Event Log**: registro con mínimo `Case ID + Activity + Timestamp`
- **Discovery**: extrae el modelo AS-IS desde el event log
- **Conformance Checking**: compara AS-IS con el modelo ideal TO-BE
- **Variant**: grupo de casos con idéntica secuencia de actividades
- **Happy Path**: secuencia ideal y mínima sin desviaciones ni retrabajo

Ver [index.md](index.md) para el glosario completo de 48 términos.

## Ponentes

| Bloque | Ponente | Sesión |
|--------|---------|--------|
| BPM | Andrea Delgado | 07/04/2026 |
| BPMN | Félix O. García | 08/04/2026 |
| Process Mining | Ricardo Pérez del Castillo | 20/04/2026 |
| Celonis | Eugenio Hernández | 15, 20 y 22/04/2026 |
| Inetum | Marcos Vega-Sanz | 27/04/2026 |

## Herramientas

- [Celonis Academic Alliance](https://signup.celonis.com) — plataforma de Process Mining usada en el curso
- Paquetes disponibles: Pizzeria Mamma Mia, Purchase-to-Pay, Order-to-Cash, Accounts Payable, Accounts Receivable

---

*Microcredencial subvencionada — UCLM + Celonis · NextGenerationEU · Ed. I, 2026*
