## Identificación
| Campo | Información |
| :--- | :--- |
| **Actor** | Usuario |
| **Nombre** | Iniciar sesión |
| **Descripción** | Permite autenticarse en el sistema. |
| **Datos entrada** | Correo, contraseña |
| **Datos salida** | Acceso al sistema |
| **Requerimiento** | RQ-02 |
| **Precondiciones** | Usuario registrado |
| **Postcondiciones** | Usuario autenticado |

## Flujo
| Actor | Sistema |
| :--- | :--- |
| 1. Ingresa credenciales | |
| | 2. Valida datos |
| | 3. Permite acceso |

## Excepciones
| Paso | Solución |
| :--- | :--- |
| 2. Datos incorrectos | Mostrar error |