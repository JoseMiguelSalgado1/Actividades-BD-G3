# Base de datos Empresa

## diagrama
![Diagrama](../IMG/image5.png)

## Codigo SQL
 ```SQL


CREATE DATABASE Empresa1;
GO

USE Empresa1;
GO

CREATE TABLE empleados
(
    NSS VARCHAR(25) NOT NULL,
    Nombre VARCHAR(25) NOT NULL,
    Direccion VARCHAR(100) NOT NULL,
    Salario DECIMAL(10,2) NOT NULL,
    Sexo INT NOT NULL,

    PRIMARY KEY (NSS)
);
GO

CREATE TABLE dependientes
(
    Nombre VARCHAR(25) NOT NULL,
    Sexo INT NOT NULL,
    Parentesco INT NOT NULL,
    FechaNacimiento DATE NOT NULL,
    NSS VARCHAR(25) NOT NULL,

    PRIMARY KEY (Nombre),

    FOREIGN KEY (NSS)
        REFERENCES empleados(NSS)
);
GO

CREATE TABLE departamentos
(
    Numero INT NOT NULL,
    Nombre VARCHAR(25) NOT NULL,
    Gerente VARCHAR(25) NOT NULL,
    FechaInicio DATE,
    NSS VARCHAR(25) NOT NULL,

    PRIMARY KEY (Numero, Nombre),

    FOREIGN KEY (NSS)
        REFERENCES empleados(NSS)
);
GO

CREATE TABLE trabaja_en
(
    NSS VARCHAR(25) NOT NULL,
    NumeroProyecto INT NOT NULL,
    Horas INT,
    NumeroDepartamento VARCHAR(25),

    UNIQUE (NumeroDepartamento),

    PRIMARY KEY (NSS, NumeroProyecto, NumeroDepartamento),

    FOREIGN KEY (NSS)
        REFERENCES empleados(NSS)
);
GO

CREATE TABLE proyectos
(
    Nombre VARCHAR(25) NOT NULL,
    Numero VARCHAR(25) NOT NULL,
    Ubicacion VARCHAR(25) NOT NULL,
    NumeroDepartamento VARCHAR(25) NOT NULL,

    UNIQUE (Ubicacion),

    PRIMARY KEY (Nombre, Numero),

    FOREIGN KEY (NumeroDepartamento)
        REFERENCES trabaja_en(NumeroDepartamento)
);
GO

CREATE TABLE ubicaciones
(
    Nombre VARCHAR(25) NOT NULL,
    Numero VARCHAR(25) NOT NULL,
    NumeroDepartamento VARCHAR(25),
    Ubicacion VARCHAR(25) NOT NULL,

    PRIMARY KEY (Nombre),

    FOREIGN KEY (Ubicacion)
        REFERENCES proyectos(Ubicacion),

    FOREIGN KEY (NumeroDepartamento)
        REFERENCES trabaja_en(NumeroDepartamento)
);
GO