# CLAUDE.md — Curso Inteligencia de Procesos con Celonis (UCLM)

## INSTRUCCIÓN OBLIGATORIA — Lee esto antes de responder cualquier prompt

> **ACCIÓN REQUERIDA: Lee [index.md](index.md) al inicio de CADA conversación, sin excepción.**
>
> El `index.md` es el mapa completo del curso. Contiene el índice de los 6 bloques temáticos, los conceptos clave de cada uno, el glosario de 48 términos y el contexto AI necesario para orientar cualquier pregunta. Sin leerlo, no puedes saber a qué bloque o fichero pertenece la pregunta del usuario ni qué `contenido.md` consultar a continuación.
>
> **Flujo obligatorio ante cualquier prompt:**
> 1. Leer `index.md` → identificar a qué bloque(s) pertenece la pregunta
> 2. Leer el `contenido.md` del bloque correspondiente (ver tabla más abajo)
> 3. Si es pregunta de examen → leer también `exam_celonis.md`
> 4. Responder con razonamiento completo basado en el contenido del curso

---

## Para el agente de AI

Este repositorio contiene el material completo de la microcredencial **Inteligencia de Procesos con Celonis** (UCLM, Ed. I, 2026). El usuario está estudiando el curso y puede hacerte preguntas de temario, pedirte que respondas preguntas de examen, o que analices los datos de práctica.

---

## Ficheros clave — lee estos primero

### Raíz del proyecto (leer siempre al inicio)

| Fichero | Cuándo leerlo |
|---------|---------------|
| [index.md](index.md) | **Punto de entrada principal.** Contiene el índice completo del curso, conceptos clave de cada bloque, glosario de 48 términos y contexto AI. Léelo ante cualquier pregunta del temario. |
| [exam_celonis.md](exam_celonis.md) | **Examen individual** "Práctica Individual Celonis - Pizzeria Mamma Mia" (cierra 2026-05-17). Contiene el contexto del caso, conceptos clave, estructura de datos de la pizzería, referencia al challenge Woodcorp y el registro de preguntas+respuestas del cuestionario. Léelo cuando el usuario haga preguntas del examen. |

### Contenidos por bloque (leer según la pregunta)

| Fichero | Bloque | Cuándo leerlo |
|---------|--------|---------------|
| [01-Fundamentos-BPM/contenido.md](01-Fundamentos-BPM/contenido.md) | BPM | Preguntas sobre: qué es BPM, ciclo de vida, BPMS, fases (diseño/configuración/ejecución/evaluación), KPIs, Cuadrante del Diablo |
| [02-Modelado-Procesos-BPMN/contenido.md](02-Modelado-Procesos-BPMN/contenido.md) | BPMN | Preguntas sobre: elementos BPMN, gateways (XOR/AND/OR), eventos, tareas, pools, lanes, ejercicio de modelado |
| [03-Fundamentos-Inteligencia-Procesos/contenido.md](03-Fundamentos-Inteligencia-Procesos/contenido.md) | Process Mining | Preguntas sobre: qué es process mining, event log, trace, variant, discovery, conformance, algoritmos (Alpha/Heuristic/Inductive), XES, OCEL, herramientas (Gartner 2024) — **ATENCIÓN: fichero de 23.000 líneas, usar offset** |
| [04-Inteligencia-Procesos-Celonis/contenido.md](04-Inteligencia-Procesos-Celonis/contenido.md) | Celonis | Preguntas sobre: plataforma Celonis, Data Model, Variant Explorer, Process Explorer, PAM, PQL, Action Flows, carga de datos, dashboard |
| [05-Aplicacion-Practica-Inetum/contenido.md](05-Aplicacion-Practica-Inetum/contenido.md) | Inetum | Preguntas sobre: casos reales en administración pública, algoritmo de idoneidad, Process Copilot, OCPM, debate Process Mining vs RPA |
| [06-Challenge/contenido.md](06-Challenge/contenido.md) | Challenge | Preguntas sobre: caso Woodcorp O2C, criterios de evaluación, KPIs (OTD/OTIF), soluciones de los grupos |

---

## Datos de práctica

### Pizzería Mamma Mia (examen individual)
Carpeta: `04-Inteligencia-Procesos-Celonis/datos-pizza/`

| Fichero | Tipo | Descripción |
|---------|------|-------------|
| `8c Pizza_Customer Info.xlsx` | Dimensión | Datos de clientes |
| `8c Pizza_Case 123.xlsx` | Case Table | Un pedido por fila |
| `8c Pizza_Event.xlsx` | Activity Table | Event log (Case ID + Actividad + Timestamp) |

Join key entre tablas: **Case ID**. Relación: 1 case → N activities.

### Woodcorp O2C (challenge grupal — referencia)
Carpeta: `06-Challenge/datos-woodcorp/`

| Fichero | Tipo | Columnas clave |
|---------|------|----------------|
| `Woodcorp O2C Case Table.csv` | Case Table | CASE_KEY, FACTORY, DELIVERY_COMPANY, PRODUCT_TYPE, ORDERED_QUANTITY, DELIVERED_QUANTITY, DAYS_TO_DEL_DEADLINE, PROMISED_DATE, DELIVERED_DATE, ORDER_VALUE |
| `Woodcorp O2C Activity table.csv` | Activity Table | CASE_KEY, ACTIVITY_EN, EVENTTIME, SORTING |

Join key: **CASE_KEY**. ~20.000 cases, 12 actividades, objetivo OTD ≥ 80%, penalización 0,75 €/kg tarde.

---

## Comportamiento esperado del agente

- Cuando el usuario haga una **pregunta de examen**: leer `exam_celonis.md` + el `contenido.md` del bloque relevante, responder con razonamiento completo y registrar la pregunta+respuesta en `exam_celonis.md`.
- Cuando el usuario haga una **pregunta de temario**: empezar por `index.md` para orientarse, luego profundizar en el `contenido.md` del bloque correspondiente.
- Cuando el usuario pida **analizar datos**: leer los CSV/Excel de la carpeta correspondiente.
- El usuario habla en **español**. Responder siempre en español.
- El examen tiene **2 intentos** y la nota es el **promedio**. Priorizar respuestas correctas y bien razonadas.
