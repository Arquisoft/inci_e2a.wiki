# 7. Ámbito del sistema y contexto #

Para describir la solución se utilizarán diagramas contextuales y texto.

La aplicación está partida en cuatro procesos:
- Loader: Se encarga de la carga de los ficheros. Utiliza el estilo Batch.
- Agents: Se encarga de las comprobaciones de los agentes. Utiliza el estilo Call-Return.
- InciManager: Se encarga de tramitar las incidencias, enviadas por agentes con permisos. Utiliza el estilo MVC.
- InciDashboard: Se encarga de evaluar las incidencias en tiempo real y avisar de un posible problema. Utiliza el estilo MVC.
Todos se integran usando el estilo arquitectónico de datos compartidos.

En el diagrama de contexto de la Figura 1. Contexto de negocio del sistema, se muestran las principales interfaces de cada sistema. El subsistema Database es común a los módulos Agents y Loader, por tanto, hay que acordar la tecnología, el modelo de base de datos y el modo de acceso. Por otro lado, el módulo InciDashboard, encargado de gestionar las incidencias enviadas por el módulo InciManager.

![Contexto de negocio del sistema](https://github.com/Arquisoft/inci_e2a/blob/master/wiki_imagenes/1_ContextoNegocio.jpeg)

A continuación, se incluye un diagrama BPMN que define el proceso completo de ambos subsistemas.

A destacar:
- Hay una base de datos común.
- Los datos intercambiados usan formato JSON.
- Los procesos de Loader y de Agents son asíncronos.
- Apache Kafka se encarga de almacenar y transmitir las incidencias.

![BPMN](https://github.com/Arquisoft/inci_e2a/blob/master/wiki_imagenes/BPMN.jpg)
