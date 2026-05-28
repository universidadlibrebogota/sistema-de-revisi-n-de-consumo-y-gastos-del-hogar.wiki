## Identificación
| Campo | Información |
| :--- | :--- |
| **Actor** | Usuario |
| **Nombre** | Ver historial de gastos |
| **Descripción** | Permite consultar los gastos registrados |
| **Datos entrada** | Filtros de fecha |
| **Datos salida** | Lista de gastos |
| **Requerimiento** | RQ-04 |
| **Precondiciones** | Usuario logueado |
| **Postcondiciones** | Visualización de datos |

## Flujo
| Actor | Sistema |
| :--- | :--- |
| 1. Solicita historial | |
| | 2. Consulta BD |
| | 3. Muestra resultados |

## Excepciones
| Paso | Solución |
| :--- | :--- |
| 2. No existen registros | El sistema muestra mensaje "No hay datos disponibles". |
| 2. Error en la consulta | El sistema notifica error al usuario. |