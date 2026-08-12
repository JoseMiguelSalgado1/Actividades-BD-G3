# Base de datos Escuela

## diagrama
![Diagrama](../IMG/image3.png)

## Codigo SQL
 ```SQL

CREATE DATABASE escuela;

USE escuela;


CREATE TABLE alumno (
    Alumno_id int not null identity(1,1),
    Semestre int not null,
    matricula_id varchar(25) not null,
    Nombre varchar(25) not null,
    Apellido_p varchar(25) not null,
    Apellido_m varchar(25) not null,

    CONSTRAINT pk_Alumno_id
    PRIMARY KEY (Alumno_id),

    CONSTRAINT uq_matricula
    UNIQUE (matricula_id)
);

CREATE TABLE curso (
    curso_id int not null,
    Clave_materia varchar(25) not null,
    Nombre_materia varchar(25) not null,
    Creditos decimal(10,2),

    CONSTRAINT pk_curso
    PRIMARY KEY (Clave_materia)
);

CREATE TABLE inscribe (
    inscribe_id varchar(25) not null,
    Fecha_inscr date not null,
    Clave_materia varchar(25) not null,
    matricula varchar(25) not null,

    CONSTRAINT pk_inscribe
    PRIMARY KEY (inscribe_id),

    CONSTRAINT fk_inscribe_alumno
    FOREIGN KEY (matricula)
    REFERENCES alumno(matricula_id),

    CONSTRAINT fk_inscribe_curso
    FOREIGN KEY (Clave_materia)
    REFERENCES curso(Clave_materia)
);
