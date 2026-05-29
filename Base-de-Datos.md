# Diseño de Base de Datos

El sistema de monitoreo de consumo y gastos del hogar utiliza una base de datos relacional para almacenar y gestionar la información de los usuarios, gastos, presupuestos e ingresos.

## Modelo de Datos

El sistema está compuesto por las siguientes tablas principales:

### 1. Tabla Usuarios
Almacena la información de los usuarios registrados en la plataforma.

Campos:
- id (PK)
- nombre
- correo
- contraseña

---

### 2. Tabla Gastos
Registra los gastos realizados por el usuario.

Campos:
- id (PK)
- usuario_id (FK)
- categoria
- valor
- fecha

---

### 3. Tabla Presupuestos
Permite definir límites de gasto por categoría.

Campos:
- id (PK)
- usuario_id (FK)
- categoria
- limite

---

### 4. Tabla Ingresos
Registra los ingresos del usuario.

Campos:
- id (PK)
- usuario_id (FK)
- valor
- fecha

---

## Relaciones

- Un usuario puede tener múltiples gastos.
- Un usuario puede tener múltiples presupuestos.
- Un usuario puede tener múltiples ingresos.

---

## Diagrama de Base de Datos

<!-- Pega aquí tu imagen del modelo -->



---

## Ejemplo de Script SQL

```sql
CREATE TABLE usuarios (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50),
    correo VARCHAR(100),
    contraseña VARCHAR(100)
);

CREATE TABLE gastos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    usuario_id INT,
    categoria VARCHAR(50),
    valor DECIMAL(10,2),
    fecha DATETIME,
    FOREIGN KEY (usuario_id) REFERENCES usuarios(id)
);
