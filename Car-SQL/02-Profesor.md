# Base de datos Profesor

## diagrama

![Diagrama](../IMG/image2.png)

## Codigo SQL
 ```SQL

CREATE DATABASE profesor;

USE profesor;

CREATE TABLE profesor(
Num_prof int not null IDENTITY
constraint pk_Num_prof
primary key,
Nombre varchar(30) not null,
Apellido_P varchar(20) not null,
Apellido_M varchar(20) not null
);

CREATE TABLE expecialidad(
Num_Exp int not null IDENTITY
constraint pk_Num_Exp
primary key ,
Num_prof int not null,
constraint fk_profesor_Num_prof 
foreign key (Num_prof)
references profesor(Num_prof),
Num_Expediente varchar (20) not null
);

CREATE TABLE curso(
Num_curso int not null,
Nom_curso varchar(50) not null,
Creditos int not null,
Num_prof int not NULL 
constraint pk_Num_curso 
primary key,
constraint fk_curso_Num_prof
foreign key (Num_prof )
references profesor(Num_prof)
);