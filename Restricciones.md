# 6. Restricciones #

Para realizar esta aplicación existen las siguientes restricciones

## 6.1. Restricciones técnicas ##

Código | Restricción | Motivación
:-- | :-- | :-- |
TC001 | El lenguaje de programación será Java | Es el lenguaje dominado por el equipo de desarrollo (ST001 y ST002)
TC002 | Se utilizará una base de datos relacional para almacenar los datos | El equipo de desarrollo (ST001 y ST002) tiene conocimientos de bases de datos relacionales y existen múltiples librerías para trabajar con bases de datos relacionales desde Java
TC003 | El servicio Web estará basado en estilo REST con formato de entrada JSON | El estilo REST es fácil de implementar y consumir. Y JSON es uno de los lenguajes más utilizados, por lo que es soportado por una gran variedad de sistemas.
TC004 | Los datos de entrada vienen en formato Excel | Excel es un formato de datos bastante popular y existen varias librerías Java para procesar ficheros Excel.
TC005 | El formato de salida de los emails personalizados será texto plano | Con el fin de facilitar la implementación se propone generar cartas personalizadas mediante texto plano. El equipo de desarrollo puede opcionalmente implementar otros formatos
TC006 | Pruebas automáticas y desarrollo basado en pruebas | Las pruebas deberán ser ejecutables automáticamente. Se propone un desarrollo basado en pruebas, así como la utilización de técnicas de integración continua.
TC007 | El servicio Web se implementará mediante el framework Spring Boot | El framework Spring Boot se basa en Spring, que es un framework Java muy popular en la industria. Existen muchos ejemplos y material de ayuda para facilitar el aprendizaje por parte de los estudiantes.
TC008 | Se utilizará Apache Kafka para recibir y procesar las incidencias realizadas por los agentes | Apache Kafka es un proyecto de intermediación de mensajes escrito en Scala que ofrece un alto rendimiento junto a una baja latencia para la manipulación en tiempo real de fuentes de datos.

## 6.2. Restricciones organizativas ##

Código | Restricción | Motivación
:-- |:-- |:-- |
OC001 | Cada sub-sistema será implementado por un equipo pequeño de estudiantes.  | El tamaño de los equipos será de unos 3 ó 4 estudiantes con el fin de que los estudiantes puedan aprender a desarrollar software de forma colaborativa mediante un proyecto simple.
OC002 | La estructura de la base de datos será la misma para los 2 sub-sistemas. | El pegamento entre los 2 sub-sistemas es la base de datos, cuya estructura debe ser acordada por los 2 equipos.
OC003 | El código fuente será gestionado mediante el sistema control de versiones Git en un repositorio público en github. | Los sistemas de control de versiones son utilizados por la mayoría de las empresas de desarrollo de software. Github ofrece un software de gestión de proyectos muy potente.

## 6.3 Restricciones ##

Las diferentes restricciones son de interés para alguno de los stakeholders. La siguiente tabla muestra la lista de intereses para el proyecto actual:

Atributos vs Interesados | ST-01 | ST-02 | ST-03 | ST-04 | ST-05
:- | :-| :-| :- | :-| :-|
TC001 | X | X | | | X
TC002 | X | X | | | X
TC003 | X | X | | | X
TC004 | X | X | X | | X
TC005 | X | X | | X | X
TC006 | X | X | | | X 
TC007 | X | X | | | X
TC008 | X | X | | | X
OC001 | X | X | | | X
OC002 | X | X | | | X
OC003 | X | X | | | X