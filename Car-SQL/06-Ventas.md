# Base de datos Ventas

## diagrama
![Diagrama](../IMG/image6.png)

## Codigo SQL
 ```SQL
CREATE DATABASE Ventas;
GO

USE Ventas;
GO

CREATE TABLE cliente
(
    Id_Cliente INT NOT NULL,
    nombre VARCHAR(25) NOT NULL,

    PRIMARY KEY (Id_Cliente)
);
GO


CREATE TABLE ventas
(
    Id_Ventas INT NOT NULL,
    Fecha DATE NOT NULL,
    Detalle VARCHAR(35) NOT NULL,
    Id_Cliente INT NOT NULL,

    PRIMARY KEY (Id_Ventas),

    CONSTRAINT fk_ventas_cliente
        FOREIGN KEY (Id_Cliente)
        REFERENCES cliente(Id_Cliente)
);
GO


CREATE TABLE producto
(
    Id_Producto INT NOT NULL,
    Nombre VARCHAR(25) NOT NULL,
    Precio DECIMAL(10,2) NOT NULL,
    Id_Ventas INT NOT NULL,

    PRIMARY KEY (Id_Producto),

    CONSTRAINT fk_producto_venta
        FOREIGN KEY (Id_Ventas)
        REFERENCES ventas(Id_Ventas)
);
GO


CREATE TABLE contiene
(
    Id_Contiene INT NOT NULL,
    Id_Venta INT NOT NULL,
    Id_Producto INT NOT NULL,
    Cantidad INT NOT NULL,
    Precio_Prdu DECIMAL(10,2) NOT NULL,

    PRIMARY KEY (Id_Contiene, Id_Producto),

    CONSTRAINT fk_contiene_venta
        FOREIGN KEY (Id_Venta)
        REFERENCES ventas(Id_Ventas),

    CONSTRAINT fk_contiene_producto
        FOREIGN KEY (Id_Producto)
        REFERENCES producto(Id_Producto)
);
GO