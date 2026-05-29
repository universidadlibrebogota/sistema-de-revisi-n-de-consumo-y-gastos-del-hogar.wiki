# Arquitectura del Sistema

El sistema de monitoreo de consumo y gastos del hogar está diseñado bajo una arquitectura de tres capas, lo que permite separar adecuadamente las responsabilidades y facilitar el mantenimiento, escalabilidad y organización del sistema.

---

## Tipo de Arquitectura

El sistema implementa una arquitectura en capas (3-tier architecture), dividida en:

- Capa de Presentación
- Capa de Lógica de Negocio
- Capa de Datos

---

## Descripción de Capas

### 1. Capa de Presentación (Frontend)

Responsable de la interacción con el usuario.

Funciones:
- Mostrar formularios de registro de gastos
- Visualizar reportes y gráficos
- Recibir datos ingresados por el usuario

Tecnologías sugeridas:
- HTML, CSS, JavaScript
- React (opcional)

---

### 2. Capa de Lógica de Negocio (Backend)

Responsable de procesar la información y aplicar las reglas del sistema.

Funciones:
- Validar datos ingresados
- Procesar gastos e ingresos
- Detectar consumos excesivos
- Generar alertas y recomendaciones

Tecnologías sugeridas:
- Node.js / Express
- Java / Spring (alternativo)

---

### 3. Capa de Datos (Base de Datos)

Responsable de almacenar la información del sistema.

Funciones:
- Guardar usuarios, gastos, ingresos y presupuestos
- Mantener la integridad de los datos

Tecnologías sugeridas:
- MySQL / PostgreSQL

---

## Flujo de la Arquitectura

1. El usuario interactúa con la interfaz (Frontend).
2. El sistema envía la información al Backend.
3. El Backend procesa la solicitud.
4. Se consulta o almacena información en la Base de Datos.
5. El Backend retorna una respuesta al usuario.
6. Se muestran resultados (gráficos, alertas, reportes).

---

## Diagrama de Arquitectura

<!-- Pega aquí tu imagen si decides hacerla -->

AQUI_PONES_IMAGEN_OPCIONAL

---

## Ventajas de esta Arquitectura

- Separación de responsabilidades
- Fácil mantenimiento
- Escalabilidad del sistema
- Reutilización de componentes

---

## Relación con el Sistema

Esta arquitectura soporta:

- Requerimientos funcionales (RQ-01 a RQ-10)
- Historias de usuario (HU001 a HU010)
- Casos de uso (CU01 a CU10)

---

## Conclusión

La arquitectura en tres capas permite estructurar el sistema de manera eficiente, facilitando su desarrollo, mantenimiento y evolución futura.
