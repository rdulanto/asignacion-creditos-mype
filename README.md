# Asignación óptima de solicitudes de crédito MYPE a asesores de negocio

*English below.*

¿Qué asesor de negocio debe evaluar cada solicitud de crédito MYPE para que el lote cueste menos? Este notebook lo resuelve con programación con restricciones: 12 solicitudes, 5 asesores y 2 días, con reglas de SLA, especialización, conflicto de interés, grupo económico, concentración de riesgo y capacidad.

**Resultado:** el plan óptimo cuesta S/ 10,173.08 por lote, 8.8% menos que el reparto manual (S/ 984 por lote), sin horas extra ni postergaciones. Por S/ 27 más, un plan robusto no incumple el SLA Express en 5,000 simulaciones con tiempos variables (el óptimo lo incumple en 32.6%).

| Técnica | Resultado |
| --- | --- |
| Consistencia de nodo + AC-3 | 244 M → 2.56 M combinaciones (−98.95%) |
| Branch & Bound propio con FC, MRV y LCV | 61,772 → 13,145 nodos (−78.7%) |
| OR-Tools CP-SAT | Mismo óptimo en 308 ramas (~6 ms) |

Incluye escenarios (asesor enfermo, ráfaga de solicitudes, decisión del gerente, Fenómeno El Niño), sensibilidad al costo de la hora extra y una celda final que verifica todo (11 chequeos).

**Datos simulados**, con órdenes de magnitud de una microfinanciera peruana. La probabilidad de impago es un dato de entrada; en la práctica vendría de un modelo de riesgo.

Trabajo final del curso *Constraint Solving and Optimization*, Maestría en Inteligencia Artificial, UPC. Grupo 1: César Carrasco Hermoza, Ricardo Dulanto Ramírez y Marco Jurado Breña. Presentación: [`docs/presentacion.pdf`](docs/presentacion.pdf).

## Cómo ejecutarlo

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute asignacion_creditos_mype.ipynb
```

Tarda menos de un minuto. Probado con Python 3.13, OR-Tools 9.15, pandas 3.0 y matplotlib 3.11.

---

# Optimal assignment of small business loan applications to loan officers

Which loan officer should review each small business loan application so the batch costs the least? This notebook solves it with constraint programming: 12 applications, 5 officers and 2 days, with rules on SLA, specialization, conflict of interest, economic group, risk concentration and capacity.

**Result:** the optimal plan costs PEN 10,173.08 per batch, 8.8% less than manual assignment (PEN 984 per batch), with no overtime and no postponements. For PEN 27 more, a robust plan never misses the Express SLA across 5,000 simulations with variable times (the optimum misses it in 32.6%).

| Technique | Result |
| --- | --- |
| Node consistency + AC-3 | 244 M → 2.56 M combinations (−98.95%) |
| Custom Branch & Bound with FC, MRV and LCV | 61,772 → 13,145 nodes (−78.7%) |
| OR-Tools CP-SAT | Same optimum in 308 branches (~6 ms) |

It includes scenarios (sick officer, application surge, manager override, El Niño), sensitivity to the cost of overtime and a final cell that checks everything (11 checks). The notebook and slides are in Spanish.

**Simulated data**, with the orders of magnitude of a Peruvian microfinance lender. Default probability is an input; in practice it would come from a risk model.

Final project for the *Constraint Solving and Optimization* course, MSc in Artificial Intelligence, UPC (Lima). Team: César Carrasco Hermoza, Ricardo Dulanto Ramírez and Marco Jurado Breña.

## How to run it

Same commands as above. It takes under a minute.
