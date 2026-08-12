# Base de datos Examen

## diagrama
![Diagrama](../IMG/image9.png)

## Codigo SQL
 ```SQL


CREATE DATABASE Examen;
GO

USE Examen;
GO


CREATE TABLE proveedor
(
    Id_Proveedor INT NOT NULL,
    Region INT NOT NULL,
    Ciudad VARCHAR(20) NOT NULL,
    Direccion VARCHAR(20) NOT NULL,
    Contacto VARCHAR(20) NOT NULL,

    CONSTRAINT PK_proveedor
        PRIMARY KEY (Id_Proveedor)
);
GO


CREATE TABLE categoria
(
    Id_Categoria INT NOT NULL,
    Nombre_Categoria VARCHAR(20) NOT NULL,
    Descripcion VARCHAR(20) NOT NULL,

    CONSTRAINT PK_categoria
        PRIMARY KEY (Id_Categoria)
);
GO


CREATE TABLE producto
(
    Id_Producto INT NOT NULL,
    Nombre_Producto VARCHAR(30) NOT NULL,
    Existencia INT NOT NULL,
    Precio_Unitario DECIMAL(10,2) NOT NULL,
    Cantidad_Por_Unidad INT NOT NULL,
    Id_Proveedor INT NOT NULL,
    Id_Categoria INT NOT NULL,

    CONSTRAINT PK_producto
        PRIMARY KEY (Id_Producto),

    CONSTRAINT FK_producto_proveedor
        FOREIGN KEY (Id_Proveedor)
        REFERENCES proveedor(Id_Proveedor),

    CONSTRAINT FK_producto_categoria
        FOREIGN KEY (Id_Categoria)
        REFERENCES categoria(Id_Categoria)
);
GO


CREATE TABLE cliente
(
    Id_Cliente INT NOT NULL,
    Nombre_Empresa VARCHAR(20) NOT NULL,
    Ciudad VARCHAR(20) NOT NULL,
    Region VARCHAR(20) NOT NULL,
    Contacto VARCHAR(20) NOT NULL,

    CONSTRAINT PK_cliente
        PRIMARY KEY (Id_Cliente)
);
GO


CREATE TABLE direccion
(
    Id_Direccion INT NOT NULL,
    Codigo_Postal VARCHAR(20) NOT NULL,
    Direccion1 VARCHAR(20) NOT NULL,
    Direccion2 VARCHAR(20) NOT NULL,
    Id_Cliente INT NOT NULL,

    CONSTRAINT PK_direccion
        PRIMARY KEY (Id_Direccion),

    CONSTRAINT FK_direccion_cliente
        FOREIGN KEY (Id_Cliente)
        REFERENCES cliente(Id_Cliente)
);
GO


CREATE TABLE empleado
(
    Id_Empleado INT NOT NULL,
    Nombre VARCHAR(20) NOT NULL,
    Apellido VARCHAR(20) NOT NULL,
    Direccion VARCHAR(20) NOT NULL,

    CONSTRAINT PK_empleado
        PRIMARY KEY (Id_Empleado)
);
GO


CREATE TABLE transportista
(
    Id_Transportista INT NOT NULL,
    Nombre_Empresa VARCHAR(20) NOT NULL,
    Telefono VARCHAR(20) NOT NULL,

    CONSTRAINT PK_transportista
        PRIMARY KEY (Id_Transportista)
);
GO


CREATE TABLE pedidos
(
    Id_Pedido INT NOT NULL,
    Fecha_Pedido DATE NOT NULL,
    Fecha_Requerida DATE NOT NULL,
    Id_Cliente INT NOT NULL,
    Id_Empleado INT NOT NULL,
    Id_Transportista INT NOT NULL,

    CONSTRAINT PK_pedidos
        PRIMARY KEY (Id_Pedido),

    CONSTRAINT FK_pedidos_cliente
        FOREIGN KEY (Id_Cliente)
        REFERENCES cliente(Id_Cliente),

    CONSTRAINT FK_pedidos_empleado
        FOREIGN KEY (Id_Empleado)
        REFERENCES empleado(Id_Empleado),

    CONSTRAINT FK_pedidos_transportista
        FOREIGN KEY (Id_Transportista)
        REFERENCES transportista(Id_Transportista)
);
GO


CREATE TABLE detalles
(
    Id_Pedido INT NOT NULL,
    Id_Producto INT NOT NULL,
    Cantidad INT NOT NULL,
    Precio_Unitario DECIMAL(10,2) NOT NULL,
    Cantidad_Por_Unidad VARCHAR(50) NOT NULL,
    Descuento DECIMAL(5,2) NOT NULL,

    CONSTRAINT PK_detalles
        PRIMARY KEY (Id_Pedido, Id_Producto),

    CONSTRAINT FK_detalles_pedido
        FOREIGN KEY (Id_Pedido)
        REFERENCES pedidos(Id_Pedido),

    CONSTRAINT FK_detalles_producto
        FOREIGN KEY (Id_Producto)
        REFERENCES producto(Id_Producto)
);
GO