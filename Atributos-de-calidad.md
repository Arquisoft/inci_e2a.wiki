# 5. Atributos de calidad #

Para el sistema se han identificado los siguientes atributos de calidad: Lista de atributos de calidad

Código | Descripción |  Tipo de Atributo |  Módulo afectado
:-- |:-- |:-- |:-- |
AT001 | Disponibilidad del sistema 364/365 | Disponibilidad | Agents, InciDashboard e InciManager
AT002 | Facilidad de cambio de diversas partes de la aplicación: Cambiar el parser de entrada de listas de agents. | Modificabilidad | Agents
AT003 | Facilidad de cambio de diversas partes de la aplicación: Añadir nueva información al fichero de log | Modificabilidad | Loader
AT004 | Facilidad para modificar partes de la aplicación: Añadir otros formatos de salida o de entrada | Modificabilidad | Loader
AT005 | BORRADO 
AT006 | Facilidad para cambiar partes de la aplicación: procesar y devolver información en otros formatos mediante negociación de contenido. Posibilidad de cambiar de JSON a otro estándar. | Modificabilidad | Agents
AT007 | El rendimiento del proceso de carga de datos de los ficheros es razonable (no demasiado lento, pero tampoco crítico) | Rendimiento | Loader
AT008 | El sistema debe garantizar la confidencialidad de los datos de los usuarios | Seguridad | Agents, Loader, InciManager, InciDashboard
AT009 | Debe ser posible chequear que el servicio web se comporta adecuadamente | Testabilidad | Agents
AT010 | Debe ser posible chequear el comportamiento del sistema de carga de datos | Testabilidad | Loader
AT011 | El sistema debe poder ser ejecutado por técnicos de sistemas familiarizados con herramientas tipo Unix | Usabilidad | Loader, Agents, InciDashboard e InciManager
AT012 | El servicio REST debe poder ser utilizado por procesos automáticos que consulten el estado de un usuario | Interoperabilidad | Agents
AT013 | El sistema debe ser sencillo y fácil de implementar | Simplicidad | Agents, Loader, InciDashboard e InciManager
AT014 | El sistema debe ser fácilmente desplegable | Desplegabilidad | Agents, InciDashboard e InciManager
AT015 | El sistema debe denegar el acceso a agentes que no se encuentren registrados. | Seguridad | InciManager, Agents
AT016 | El sistema debe enviar y procesar las incidencias lo antes posible. | Rendimiento | InciManager y InciDashboard
AT017 | BORRADO
AT018 | BORRADO
AT019 | El sistema debe permitir visualizar gráficamente las incidencias. | Usabilidad | InciDashboard
AT020 | BORRADO
AT021 | El sistema debe poder guardar la fecha de llegadas de las incidencias para futuras gestiones. | Persistencia | InciManager e InciDashboard
AT022 | Los agentes deben poder visualizar su historial de incidencias | Disponibilidad | InciManager
AT023 | Todos los datos del sistema serán guardados en una base de datos relacional. | Persistencia | Loader, InciDashboard
AT024 | Los operarios deben poder visualizar sus incidencias asignadas y gestionarlas | Disponibilidad | InciDashboard
AT025 | El uso del gestor de incidencias tendrá una curva de aprendizaje leve. | Usabilidad | InciDashboard

## 5.1 Atributos de calidad ##

Los diferentes atributos de calidad son de interés para alguno de los stakeholders. La siguiente tabla muestra la lista de intereses para el proyecto actual:

Atributos vs Interesados | ST-01 | ST-02 | ST-03 | ST-04 | ST-05
:- | :-| :-| :- | :-| :-|
AT001 | X | X | X | X | X | X
AT002 | X | X | | | | X 
AT003 | X | X | | | | X
AT004 | X | X | X | | | X
AT005 | - | - | - | - | - | -
AT006 | X | X | | | | X 
AT007 | X | X | X | | | X
AT008 | X | X | X | X | X | X
AT009 | X | X | X | X | | X
AT010 | X | X | X | | | X
AT011 | X | X | X | | | X
AT012 | X | X | | | | X
AT013 | X | X | X | | | X
AT014 | X | X | X | | | X
AT015 | X | X | | X | | X
AT016 | X | X | | X | X | X
AT017 | - | - | - | - | - | -
AT018 | - | - | - | - | - | -
AT019 | X | X | | | X | X
AT020 | - | - | - | - | - | -
AT021 | X | X | | | X | X
AT022 | X | X | | X | | X
AT023 | X | X | X | X | X | X
AT024 | X | X | | | X | X
AT025 | X | X | | | X | X