# 1. Introducción y Objetivos #

El objetivo de este documento es definir la estructura de una arquitectura que se encargará de gestionar una variedad de incidencias con la finalidad de solucionarlas. El sistema aquí descrito tiene como funcionalidad principal gestionar avisos por parte de diferentes agentes, que se listarán más adelante, y mejorar la eficiencia en su resolución.

La arquitectura aquí descrita forma parte del primer entregable de la asignatura Arquitectura del Software, impartida en el grado de Ingeniería Informática del Software, Escuela de Ingeniería Informática, Universidad de Oviedo por los autores de este documento.

El sistema se ha descompuesto en dos módulos iniciales:
- Loader: módulo encargado de cargar datos de los agentes participantes en el sistema para su utilización.
- Agents: módulo encargado de mostrar información sobre los agentes del sistema vía Web.

Estos dos primeros módulos han sido implementados en dos semanas de trabajo por los autores de este documento utilizando el proyecto base de los alumnos de esta misma asignatura en el curso 2016 - 2017 que figuran en esta lista: Sergio Flórez Vallina, Rubén García Ruiz, Sonia Gestal Huelga, Luis Irazusta Lorenzo, Daniel Bermejo Blanco, Pedro Fernández Álvarez, Darío Alonso Díaz, Jonathan Vallés Robla.

Posteriormente se han creado dos nuevos módulos:
- InciManager: módulo encargado de tramitar incidencias enviadas por los agentes.
- InciDashboard: módulo encargado de gestionar las incidencias a través de un cuadro de mandos.
