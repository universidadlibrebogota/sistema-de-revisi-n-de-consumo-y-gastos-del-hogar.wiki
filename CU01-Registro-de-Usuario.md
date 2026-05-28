## Identificación
| Campo | Información |
| :--- | :--- |
| **Actor** | Usuario |
| **Nombre** | Registrar gasto |
| **Descripción** | Permite al usuario registrar un gasto del hogar especificando la categoría, el valor y la fecha, para llevar un control de sus consumos. |
| **Datos entrada** | Categoría del gasto, valor, fecha. |
| **Datos salida** | Confirmación de registro exitoso del gasto. |
| **Requerimiento** | RQ-03 |
| **Precondiciones** | El usuario debe haber iniciado sesión en el sistema. |
| **Postcondiciones** | El gasto queda almacenado en la base de datos y disponible para análisis y reportes. |

---

## Flujo
| Actor | Sistema |
| :--- | :--- |
| 1. Selecciona "Registrar gasto" | |
| 2. Ingresa los datos del gasto (categoría, valor, fecha) | |
| | 3. Valida que los datos sean correctos. |
| | 4. Almacena el gasto en la base de datos. |
| | 5. Muestra confirmación de registro exitoso. |

---

## Excepciones
| Paso | Solución |
| :--- | :--- |
| 3. Datos incompletos o inválidos | El sistema muestra un mensaje de error y solicita corregir la información. |
| 4. Error al guardar en base de datos | El sistema notifica al usuario y no registra el gasto. |
