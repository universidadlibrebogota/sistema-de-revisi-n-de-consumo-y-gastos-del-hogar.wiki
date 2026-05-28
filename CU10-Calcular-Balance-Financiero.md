## Identificación
| Campo | Información |
| :--- | :--- |
| **Actor** | Usuario |
| **Nombre** | Calcular balance financiero |
| **Descripción** | Muestra ingresos vs gastos |
| **Datos entrada** | Ingresos, gastos |
| **Datos salida** | Balance |
| **Requerimiento** | RQ-10 |
| **Precondiciones** | Datos registrados |
| **Postcondiciones** | Balance visible |

## Flujo
| Actor | Sistema |
| :--- | :--- |
| 1. Solicita balance | |
| | 2. Calcula diferencia |
| | 3. Muestra resultado |
## Excepciones
| Paso | Solución |
| :--- | :--- |
| 2. No hay ingresos registrados | El sistema calcula balance negativo o parcial. |
| 2. Error en cálculo | Se notifica error al usuario. |