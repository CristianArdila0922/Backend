# 📚 Sistema de Gestión de Base de Datos — Librería

¡Bienvenido al repositorio del sistema de base de datos para la gestión de la librería! Este proyecto implementa un modelo relacional robusto diseñado para administrar de forma óptima clientes, autores, libros, pedidos y transacciones de pago, garantizando la integridad de la información y eliminando la redundancia de datos.

---

## 🗺️ Modelo Relacional (Arquitectura)

El diseño de la base de datos se rige estrictamente por la estructura de entidades y relaciones definida en el esquema del proyecto, el cual puedes visualizar detalladamente en el archivo **Captura desde 2026-06-18 12-59-42.png**.

A diferencia de un diseño desnormalizado de tabla única, este sistema distribuye la información en **6 tablas interconectadas**:

1.  **CLIENTES:** Almacena los datos básicos de los compradores (`Id`, `Nombre`, `Correo`).
2.  **AUTOR:** Registra a los escritores de las obras (`Id autor`, `Nombre autor`).
3.  **LIBRO:** Contiene el catálogo de libros (`Id libro`, `Titulo`, `Precio`) y se conecta con su respectivo escritor mediante la llave foránea `Id autor`.
4.  **PEDIDO:** Registra las órdenes de compra generales con su `Fecha`, `Total` e identifica al comprador con `Id cliente`.
5.  **DETALLE PEDIDO:** Tabla asociativa (rompe la relación de muchos a muchos entre Pedidos y Libros) que guarda la `Cantidad` de cada ejemplar por orden mediante una llave primaria compuesta (`Id pedido`, `Id libro`).
6.  **PAGO:** Gestiona las transacciones financieras asociadas a una orden (`Id transaccion`, `Id pedido`, `Metodo de pago`, `Estado de pago`).

---

## 🛠️ Scripts de Creación de la Base de Datos (SQL)

Para desplegar esta estructura en tu gestor de base de datos (siguiendo el estándar relacional de la arquitectura), se deben ejecutar las sentencias DDL en el siguiente orden secuencial para respetar las restricciones de llaves foráneas (FK):

```sql
-- 1. Crear tabla de Autores
CREATE TABLE AUTOR (
    id_autor NUMBER GENERATED ALWAYS AS IDENTITY NOT NULL,
    nombre_autor VARCHAR2(100) NOT NULL,
    PRIMARY KEY (id_autor)
);

-- 2. Crear tabla de Libros
CREATE TABLE LIBRO (
    id_libro NUMBER GENERATED ALWAYS AS IDENTITY NOT NULL,
    id_autor NUMBER NOT NULL,
    titulo VARCHAR2(150) NOT NULL,
    precio NUMBER(10,2) NOT NULL,
    PRIMARY KEY (id_libro),
    FOREIGN KEY (id_autor) REFERENCES AUTOR(id_autor)
);

-- 3. Crear tabla de Clientes
CREATE TABLE CLIENTES (
    id_cliente NUMBER GENERATED ALWAYS AS IDENTITY NOT NULL,
    nombre VARCHAR2(100) NOT NULL,
    correo VARCHAR2(150) NOT NULL,
    PRIMARY KEY (id_cliente)
);

-- 4. Crear tabla de Pedidos
CREATE TABLE PEDIDO (
    id_pedido NUMBER GENERATED ALWAYS AS IDENTITY NOT NULL,
    fecha DATE DEFAULT SYSDATE NOT NULL,
    total NUMBER(10,2) NOT NULL,
    id_cliente NUMBER NOT NULL,
    PRIMARY KEY (id_pedido),
    FOREIGN KEY (id_cliente) REFERENCES CLIENTES(id_cliente)
);

-- 5. Crear tabla de Detalles de Pedido
CREATE TABLE DETALLE_PEDIDO (
    id_pedido NUMBER NOT NULL,
    id_libro NUMBER NOT NULL,
    cantidad NUMBER NOT NULL,
    PRIMARY KEY (id_pedido, id_libro),
    FOREIGN KEY (id_pedido) REFERENCES PEDIDO(id_pedido) ON DELETE CASCADE,
    FOREIGN KEY (id_libro) REFERENCES LIBRO(id_libro)
);

-- 6. Crear tabla de Pagos
CREATE TABLE PAGO (
    id_transaccion NUMBER GENERATED ALWAYS AS IDENTITY NOT NULL,
    id_pedido NUMBER NOT NULL,
    metodo_pago VARCHAR2(50) NOT NULL,
    estado_pago VARCHAR2(50) NOT NULL,
    PRIMARY KEY (id_transaccion),
    FOREIGN KEY (id_pedido) REFERENCES PEDIDO(id_pedido) ON DELETE CASCADE
);
