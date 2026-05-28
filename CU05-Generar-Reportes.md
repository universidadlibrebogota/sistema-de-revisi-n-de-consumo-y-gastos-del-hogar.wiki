## Identificación
| Campo | Información |
| :--- | :--- |
| **Actor** | Usuario |
| **Nombre** | Generar reportes |
| **Descripción** | Permite visualizar estadísticas de consumo |
| **Datos entrada** | Periodo de tiempo |
| **Datos salida** | Gráficos |
| **Requerimiento** | RQ-05 |
| **Precondiciones** | Datos registrados |
| **Postcondiciones** | Reporte generado |

## Flujo
| Actor | Sistema |
| :--- | :--- |
| 1. Selecciona periodo | |
| | 2. Procesa datos |
| | 3. Genera gráficos |
## Excepciones
| Paso | Solución |
| :--- | :--- |
| 2. No hay datos suficientes | El sistema notifica que no se pueden generar gráficos. |
| 3. Error en generación de gráfico | El sistema muestra mensaje de error. |
