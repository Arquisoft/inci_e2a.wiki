# 5. Atributos de calidad #

Para el sistema se han identificado los siguientes atributos de calidad: Lista de atributos de calidad

Código:
 - Descripción
 - Tipo de Atributo
 - Módulo afectado

AT001:
 - Disponibilidad del sistema para consultar datos 24x7. 
 - Disponibilidad. 
 - Agents.

AT002:
 - Facilidad de cambio de diversas partes de la aplicación: Cambiar el parser de entrada de listas de ciudadanos. 
 - Modificabilidad.
 - Loader.


AT003: 
 - Facilidad de cambio de diversas partes de la aplicación: Añadir nueva información al fichero de log.
 - Modificabilidad.
 - Loader.

AT004:
 - Facilidad para modificar partes de la aplicación: Añadir otros formatos de salida o de entrada.
 - Modificabilidad.
 - Loader.

AT005:
 - Facilidad de cambio de diversas partes de la aplicación: Permitir el cambio de contraseña, permitir el cambio de email, permitir el cambio de dirección postal. Permitir cambiar los campos JSON de entrada/salida.
 - Modificabilidad.
 - Agents

AT006: 
 - Facilidad para cambiar partes de la aplicación: procesar y devolver información en otros formatos mediante negociación de contenido. 
 - Modificabilidad.
 - Agents.

AT007:
 - El rendimiento del proceso de carga de datos de los ficheros es razonable (no demasiado lento, pero tampoco crítico).
 - Rendimiento.
 - Loader.

AT008:
 - El sistema debe garantizar la confidencialidad de los datos de los usuarios. 
 - Seguridad.
 - Agents y Loader.

AT009:
 - Debe ser posible chequear que el servicio web se comporta adecuadamente.
 - Testabilidad.
 - Agents.

AT010:
 - Debe ser posible chequear el comportamiento del sistema de carga de datos.
 - Testabilidad.
 - Loader.

AT011:
 - El sistema debe poder ser usado por administradores de sistemas familiarizados con herramientas tipo Unix.
 - Usabilidad.
 - Loader.

AT012:
 - El servicio Web debe poder ser utilizado por procesos automáticos que consulten el estado de un usuario.
 - Interoperabilidad.
 - Agents.

AT013:
 - El sistema debe ser sencillo y fácil de implementar.
 - Simplicidad.
 - Agents y Loader.

AT014:
 - El sistema debe ser fácilmente desplegable.
 - Desplegabilidad.
 - Agents y Loader.

## 5.1 Atributos de calidad ##

Los diferentes atributos de calidad son de interés para alguno de los stakeholders. La siguiente tabla muestra la lista de intereses para el proyecto actual:

Atributos vs Interesados | ST-01 | ST-02 | ST-03 | ST-04 | ST-05
:- | :-| :-| :- | :-| :-|
AT001 | X | X | X | X | X
AT002 | X | X |   |   | X
AT003 | X | X |   |   | X
AT004 | X | X |   |   | X
AT005 | X |   | X |   | X
AT006 | X |   | X | X | X
AT007 | X | X |   |   | X
AT008 | X | X | X |   | X
AT009 | X | X |   | X | X
AT010 | X | X |   |   | X
AT011 | X | X |   |   | X
AT012 | X |   |   | X | X
AT013 | X |   |   |   | X
AT014 | X | X | X | X | X