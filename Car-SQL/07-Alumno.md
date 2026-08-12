# Base de datos Alumno

## diagrama
![Diagrama](../IMG/image7.png)

## Codigo SQL
 ```SQL

CREATE DATABASE Alumno;
GO

USE Alumno;
GO


CREATE TABLE estudiante
(
    alumno_id INT NOT NULL,
    matricula_id INT NOT NULL,
    nombre VARCHAR(30) NOT NULL,
    apellido_p VARCHAR(15) NOT NULL,
    apellido_m VARCHAR(15),
    correo VARCHAR(50) NOT NULL,
    fecha_naci DATE,

    CONSTRAINT PK_estudiante
        PRIMARY KEY (alumno_id, matricula_id)
);
GO


CREATE TABLE credenciales
(
    Num_credencial VARCHAR(35) NOT NULL,
    fecha_exp DATE NOT NULL,
    vigencia DATE NOT NULL,
    alumno_id INT NOT NULL,
    matricula_id INT NOT NULL,

    CONSTRAINT PK_credenciales
        PRIMARY KEY (Num_credencial),

    CONSTRAINT FK_credenciales_estudiante
        FOREIGN KEY (alumno_id, matricula_id)
        REFERENCES estudiante(alumno_id, matricula_id)
);
GO


CREATE TABLE telefonos
(
    Telefono VARCHAR(25) NOT NULL,
    alumno_id INT NOT NULL,
    matricula_id INT NOT NULL,

    CONSTRAINT PK_telefonos
        PRIMARY KEY (Telefono),

    CONSTRAINT FK_telefonos_estudiante
        FOREIGN KEY (alumno_id, matricula_id)
        REFERENCES estudiante(alumno_id, matricula_id)
);
GO


CREATE TABLE departamentos
(
    Num_dep INT NOT NULL,
    Nom_Dep VARCHAR(30) NOT NULL,
    Edificio INT NOT NULL,

    CONSTRAINT PK_departamentos
        PRIMARY KEY (Num_dep)
);
GO


CREATE TABLE profesores
(
    Num_profesor VARCHAR(30) NOT NULL,
    nombre VARCHAR(30) NOT NULL,
    apellido_p VARCHAR(25) NOT NULL,
    apellido_m VARCHAR(25) NOT NULL,
    Num_dep INT NOT NULL,

    CONSTRAINT PK_profesores
        PRIMARY KEY (Num_profesor),

    CONSTRAINT FK_profesores_departamentos
        FOREIGN KEY (Num_dep)
        REFERENCES departamentos(Num_dep)
);
GO


CREATE TABLE dependientes
(
    Nomb_Dep VARCHAR(20) NOT NULL,
    fecha_nac DATE NOT NULL,
    Parentesco VARCHAR(30) NOT NULL,
    Num_profesor VARCHAR(30) NOT NULL,

    CONSTRAINT PK_dependientes
        PRIMARY KEY (Nomb_Dep),

    CONSTRAINT FK_dependientes_profesores
        FOREIGN KEY (Num_profesor)
        REFERENCES profesores(Num_profesor)
);
GO


CREATE TABLE materias
(
    Clave_materia VARCHAR(60) NOT NULL,
    Nom_materia VARCHAR(40) NOT NULL,
    creditos DECIMAL(4,2) NOT NULL,

    CONSTRAINT PK_materias
        PRIMARY KEY (Clave_materia)
);
GO


CREATE TABLE cursos
(
    curso_id INT NOT NULL,
    Clave_materia VARCHAR(60) NOT NULL,
    alumno_id INT NOT NULL,
    matricula_id INT NOT NULL,
    Fecha_inscri DATE NOT NULL,
    cali_final DECIMAL(4,2) NOT NULL,

    CONSTRAINT PK_cursos
        PRIMARY KEY
        (curso_id, Clave_materia, alumno_id, matricula_id),

    CONSTRAINT FK_cursos_estudiante
        FOREIGN KEY (alumno_id, matricula_id)
        REFERENCES estudiante(alumno_id, matricula_id),

    CONSTRAINT FK_cursos_materias
        FOREIGN KEY (Clave_materia)
        REFERENCES materias(Clave_materia)
);
GO


CREATE TABLE proyectos
(
    Num_proy INT NOT NULL,
    Nombre VARCHAR(30) NOT NULL,
    Presupuesto DECIMAL(12,2) NOT NULL,

    CONSTRAINT PK_proyectos
        PRIMARY KEY (Num_proy)
);
GO


CREATE TABLE participantes
(
    Num_parti VARCHAR(50) NOT NULL,
    Num_proy INT NOT NULL,
    alumno_id INT NOT NULL,
    matricula_id INT NOT NULL,

    CONSTRAINT PK_participantes
        PRIMARY KEY (Num_parti, Num_proy),

    CONSTRAINT FK_participantes_proyectos
        FOREIGN KEY (Num_proy)
        REFERENCES proyectos(Num_proy),

    CONSTRAINT FK_participantes_estudiante
        FOREIGN KEY (alumno_id, matricula_id)
        REFERENCES estudiante(alumno_id, matricula_id)
);
GO