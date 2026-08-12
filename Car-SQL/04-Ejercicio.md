# Base de datos Ejercicio

## diagrama
![Diagrama](../IMG/image4.png)

## Codigo SQL
 ```SQL


CREATE DATABASE Ejercicio;
GO

USE Ejercicio;
GO

CREATE TABLE cliente (
    Id_Cliente int not null IDENTITY(1,1),
    Nom_pr varchar(30) not null,
    Apelli_p varchar(20) not null,
    Apelli_m varchar(20) not null,

    CONSTRAINT pk_Id_Cliente
    PRIMARY KEY (Id_Cliente)
);
GO


CREATE TABLE pedido (
    Id_pedido int not null,
    Fecha date not null,
    Id_Cliente int not null,

    CONSTRAINT pk_Id_pedido
    PRIMARY KEY (Id_pedido),

    CONSTRAINT fk_pedido_Id_Cliente
    FOREIGN KEY (Id_Cliente)
    REFERENCES cliente(Id_Cliente)
);
GO


CREATE TABLE producto (
    Id_prod int not null,
    Nom_prod varchar(30) not null,
    Pre_product decimal(10,2) not null,
    Precio_Ven decimal(10,2) not null,

    CONSTRAINT pk_Id_prod
    PRIMARY KEY (Id_prod)
);
GO


CREATE TABLE contiene (
    Id_Contiene int not null,
    Id_pedido int not null,
    Id_prod int not null,
    Cantidad_Ven int not null,
    Precio_Venta decimal(10,2),

    CONSTRAINT pk_contiene
    PRIMARY KEY (Id_Contiene, Id_prod),

    CONSTRAINT fk_contiene_Id_pedido
    FOREIGN KEY (Id_pedido)
    REFERENCES pedido(Id_pedido),

    CONSTRAINT fk_contiene_Id_prod
    FOREIGN KEY (Id_prod)
    REFERENCES producto(Id_prod)
);
GO