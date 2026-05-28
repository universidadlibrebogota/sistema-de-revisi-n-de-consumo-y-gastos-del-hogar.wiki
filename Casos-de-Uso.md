# Índice de Casos de Uso - Sistema de Monitoreo de Consumo del Hogar

Esta página centraliza la documentación técnica de los flujos de interacción del sistema, vinculando cada proceso con su requerimiento funcional correspondiente.

## Listado de Fichas Técnicas

| ID | Caso de Uso (Enlace a Ficha) | Requerimiento Base | Descripción Breve |
| :--- | :--- | :--- | :--- |
| **CU01** | [CU01 Registro de Usuario](CU01-Registro-de-Usuario) | RQ-01 | Registro de nuevos usuarios en la plataforma con validación de datos. |
| **CU02** | [CU02 Inicio de Sesión](CU02-Inicio-de-Sesion) | RQ-02 | Autenticación del usuario para acceder al sistema. |
| **CU03** | [CU03 Registrar Gastos](CU03-Registrar-Gastos) | RQ-03 | Registro de gastos organizados por categoría y fecha. |
| **CU04** | [CU04 Visualizar Historial](CU04-Visualizar-Historial) | RQ-04 | Consulta del historial de gastos por periodos. |
| **CU05** | [CU05 Generar Reportes](CU05-Generar-Reportes) | RQ-05 | Generación de gráficos y estadísticas de consumo. |
| **CU06** | [CU06 Detectar Consumo Excesivo](CU06-Detectar-Consumo-Excesivo) | RQ-06 | Análisis automático para identificar gastos fuera de lo normal. |
| **CU07** | [CU07 Generar Alertas](CU07-Generar-Alertas) | RQ-07 | Notificación al usuario cuando se superan límites definidos. |
| **CU08** | [CU08 Definir Presupuesto](CU08-Definir-Presupuesto) | RQ-08 | Configuración de límites de gasto por categoría. |
| **CU09** | [CU09 Generar Recomendaciones](CU09-Generar-Recomendaciones) | RQ-09 | Sugerencias de ahorro basadas en hábitos de consumo. |
| **CU10** | [CU10 Calcular Balance Financiero](CU10-Calcular-Balance-Financiero) | RQ-10 | Cálculo de ingresos vs gastos para mostrar estado financiero. |

---

### Notas de Implementación

* **Estándar:** Todos los casos de uso siguen una arquitectura en capas (Presentación → Lógica de Negocio → Datos).
* **Persistencia:** La información se almacena en una base de datos relacional (MySQL/PostgreSQL).
* **Seguridad:** Se aplican validaciones de datos y autenticación de usuario antes de permitir operaciones críticas.
* **Análisis:** El sistema incluye reglas para detectar patrones de consumo y generar recomendaciones.

> **Importante:** Esta documentación es funcional y se basa en los requerimientos definidos para el sistema de monitoreo de consumo del hogar.