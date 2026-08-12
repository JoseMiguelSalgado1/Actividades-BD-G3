# Base de datos Comercializadora

## diagrama
![Diagrama](../IMG/image8.png)

## Codigo SQL
 ```SQL


CREATE DATABASE comercializadora1;
GO

USE comercializadora1;
GO


CREATE TABLE producto
(
    producto_id CHAR(5) NOT NULL,
    fabricante_id CHAR(3) NOT NULL,
    descripcion VARCHAR(40) NOT NULL,
    precio DECIMAL(10,2) NOT NULL,
    existencia INT NOT NULL,

    CONSTRAINT pk_producto
        PRIMARY KEY (producto_id, fabricante_id),

    CONSTRAINT uq_producto_descripcion
        UNIQUE (descripcion),

    CONSTRAINT ck_producto_precio
        CHECK (precio > 0),

    CONSTRAINT ck_producto_existencia
        CHECK (existencia BETWEEN 1 AND 100)
);
GO


CREATE TABLE representante
(
    representante_id INT IDENTITY(1,1) NOT NULL,
    nombre VARCHAR(20) NOT NULL,
    apellido_p VARCHAR(15) NOT NULL,
    apellido_m VARCHAR(15),
    fecha_contrato DATE NOT NULL,
    fecha_naci DATE NOT NULL,
    puesto VARCHAR(15) NOT NULL,
    cuota DECIMAL(10,2) NOT NULL,
    ventas DECIMAL(10,2),
    representante_id_jefe INT,
    oficina_id INT,
    created_at DATETIME2 NOT NULL,
    updated_at DATETIME2 NOT NULL,

    CONSTRAINT pk_representante
        PRIMARY KEY (representante_id),

    CONSTRAINT ck_representante_cuota
        CHECK (cuota > 0.0),

    CONSTRAINT ck_representante_venta
        CHECK (ventas > 0.0),

    CONSTRAINT FK_representante_representante
        FOREIGN KEY (representante_id_jefe)
        REFERENCES representante(representante_id),

    CONSTRAINT df_representante_created_at
        DEFAULT SYSDATETIME() FOR created_at,

    CONSTRAINT df_representante_updated_at
        DEFAULT SYSDATETIME() FOR updated_at
);
GO


CREATE TABLE oficina
(
    oficina_id INT NOT NULL,
    ciudad VARCHAR(30) NOT NULL,
    region VARCHAR(20) NOT NULL,
    objetivo DECIMAL(10,2) NOT NULL,
    venta DECIMAL(10,2) NOT NULL,
    created_at DATETIME2 NOT NULL,
    updated_at DATETIME2 NOT NULL,
    representante_id INT NOT NULL,

    CONSTRAINT pk_oficina
        PRIMARY KEY (oficina_id),

    CONSTRAINT uq_oficina_ciudad
        UNIQUE (ciudad),

    CONSTRAINT ck_oficina_region
        CHECK (region IN ('este','oeste')),

    CONSTRAINT ck_oficina_objetivo
        CHECK (objetivo > 0.0),

    CONSTRAINT ck_oficina_venta
        CHECK (venta > 0.0),

    CONSTRAINT fk_oficina_representante
        FOREIGN KEY (representante_id)
        REFERENCES representante(representante_id),

    CONSTRAINT df_oficina_created_at
        DEFAULT SYSDATETIME() FOR created_at,

    CONSTRAINT df_oficina_updated_at
        DEFAULT SYSDATETIME() FOR updated_at
);
GO


ALTER TABLE producto
ADD
    created_at DATETIME2 NOT NULL
        CONSTRAINT df_producto_created_at
        DEFAULT SYSDATETIME(),

    updated_at DATETIME2 NOT NULL
        CONSTRAINT df_producto_updated_at
        DEFAULT SYSDATETIME();
GO


ALTER TABLE representante
ADD CONSTRAINT fk_representante_oficina
    FOREIGN KEY (oficina_id)
    REFERENCES oficina(oficina_id);
GO


CREATE TABLE cliente
(
    cliente_id INT IDENTITY(1,1) NOT NULL,
    empresa VARCHAR(30) NOT NULL,
    limite_credito DECIMAL(10,2) NOT NULL,
    created_at DATETIME2 NOT NULL,
    updated_at DATETIME2 NOT NULL,
    representante_id INT NOT NULL,

    CONSTRAINT pk_cliente
        PRIMARY KEY (cliente_id),

    CONSTRAINT uq_cliente_empresa
        UNIQUE (empresa),

    CONSTRAINT ck_cliente_limite_credito
        CHECK (limite_credito BETWEEN 1000 AND 100000),

    CONSTRAINT df_cliente_created_at
        DEFAULT SYSDATETIME() FOR created_at,

    CONSTRAINT df_cliente_updated_at
        DEFAULT SYSDATETIME() FOR updated_at,

    CONSTRAINT fk_cliente_representante
        FOREIGN KEY (representante_id)
        REFERENCES representante(representante_id)
);
GO


CREATE TABLE pedido
(
    pedido_id INT IDENTITY(1,1) NOT NULL,
    fecha_pedido DATE NOT NULL,
    created_at DATETIME2 NOT NULL,
    updated_at DATETIME2 NOT NULL,
    cliente_id INT NOT NULL,
    representante_id INT NOT NULL,

    CONSTRAINT pk_pedido
        PRIMARY KEY (pedido_id),

    CONSTRAINT df_pedido_fecha_pedido
        DEFAULT GETDATE() FOR fecha_pedido,

    CONSTRAINT df_pedido_created_at
        DEFAULT SYSDATETIME() FOR created_at,

    CONSTRAINT df_pedido_updated_at
        DEFAULT SYSDATETIME() FOR updated_at,

    CONSTRAINT fk_pedido_cliente
        FOREIGN KEY (cliente_id)
        REFERENCES cliente(cliente_id),

    CONSTRAINT fk_pedido_representante
        FOREIGN KEY (representante_id)
        REFERENCES representante(representante_id)
);
GO


CREATE TABLE detalle_pedido
(
    pedido_id INT NOT NULL,
    producto_id CHAR(5) NOT NULL,
    fabricante_id CHAR(3) NOT NULL,
    cantidad INT NOT NULL,
    precio_venta DECIMAL(10,2) NOT NULL,
    created_at DATETIME2 NOT NULL,
    updated_at DATETIME2 NOT NULL,

    CONSTRAINT pk_detalle_pedido
        PRIMARY KEY (pedido_id, producto_id, fabricante_id),

    CONSTRAINT ck_detalle_pedido_cantidad
        CHECK (cantidad > 0),

    CONSTRAINT ck_detalle_pedido_precio_venta
        CHECK (precio_venta > 0),

    CONSTRAINT df_detalle_pedido_created_at
        DEFAULT SYSDATETIME() FOR created_at,

    CONSTRAINT df_detalle_pedido_updated_at
        DEFAULT SYSDATETIME() FOR updated_at,

    CONSTRAINT fk_detalle_pedido_pedido
        FOREIGN KEY (pedido_id)
        REFERENCES pedido(pedido_id),

    CONSTRAINT fk_detalle_pedido_producto
        FOREIGN KEY (producto_id, fabricante_id)
        REFERENCES producto(producto_id, fabricante_id)
);
GO