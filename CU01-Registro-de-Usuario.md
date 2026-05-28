## Identificación
| Campo | Información |
| :--- | :--- |
| **Actor** | Usuario |
| **Nombre** | Registrar usuario |
| **Descripción** | Permite al usuario registrarse en el sistema para acceder a la plataforma. |
| **Datos entrada** | Nombre, correo, contraseña. |
| **Datos salida** | Confirmación de registro exitoso. |
| **Requerimiento** | RQ-01 |
| **Precondiciones** | Ninguna |
| **Postcondiciones** | Usuario registrado en el sistema |

## Flujo
| Actor | Sistema |
| :--- | :--- |
| 1. Selecciona "Registrarse" | |
| 2. Ingresa datos | |
| | 3. Valida datos |
| | 4. Guarda usuario |
| | 5. Confirma registro |

## Excepciones
| Paso | Solución |
| :--- | :--- |
| 3. Datos inválidos | Mostrar error |
