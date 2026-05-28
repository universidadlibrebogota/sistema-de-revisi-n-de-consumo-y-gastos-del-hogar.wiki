## Identificación
| Campo | Información |
| :--- | :--- |
| **Actor** | Sistema |
| **Nombre** | Generar alertas |
| **Descripción** | Notifica consumos altos |
| **Datos entrada** | Límites de gasto |
| **Datos salida** | Alertas |
| **Requerimiento** | RQ-07 |
| **Precondiciones** | Presupuesto definido |
| **Postcondiciones** | Usuario alertado |

## Flujo
| Actor | Sistema |
| :--- | :--- |
| | 1. Evalúa límites |
| | 2. Detecta exceso |
| | 3. Envía alerta |
## Excepciones
| Paso | Solución |
| :--- | :--- |
| 2. No se supera ningún límite | No se genera ninguna alerta. |