# Diseño de Arquitectura y UML

El sistema **Sistema de Monitoreo de Consumo y Gastos del Hogar** sigue una arquitectura de tres capas para separar la lógica de presentación, las reglas de negocio y el acceso a datos.

## Diagrama de Secuencia
A continuación se presenta el diagrama de secuencia que describe la interacción entre el usuario, la aplicación, la base de datos y el motor de análisis del sistema durante el proceso de registro y análisis de gastos.

[Ver Diagrama de Secuencia](Diagrama20secuencia.pdf)

---

## Descripción de Componentes

* **Usuario**: Interactúa con el sistema para registrar gastos y visualizar resultados.
* **Aplicación (Frontend/Backend)**: Procesa las solicitudes del usuario, valida los datos y gestiona la lógica del sistema.
* **Base de Datos**: Almacena la información de gastos, consumos y datos del usuario.
* **Sistema de Análisis**: Procesa la información registrada para identificar patrones de consumo.
* **Motor de Recomendaciones**: Genera sugerencias y alertas basadas en el análisis de los datos.