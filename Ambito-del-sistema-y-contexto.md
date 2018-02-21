# 7. Ámbito del sistema y contexto #

Para describir la solución se utilizarán diagramas contextuales y texto.

La aplicación está partida en dos procesos:
+ Loader: Se encarga de la carga de los ficheros. Utiliza el estilo Batch.
+ Agents: Se encarga de las comprobaciones de los agentes. Utiliza el estilo microservicios.

Ambos se integran usando el estilo arquitectónico de datos compartidos. En el diagrama de contexto de la Figura 1, se muestran las principales interfaces de cada sistema. El subsistema DataBase es común a ambos grupos, por tanto, hay que acordar la tecnología, el modelo de base de datos y el modo de acceso.

![Contexto de negocio del sistema](https://github.com/Arquisoft/inci_e2a/blob/master/wiki_imagenes/1_ContextoNegocio.png)

A continuación, se incluye un diagrama BPMN que define el proceso completo de ambos subsistemas.

A destacar:
+ Hay una base de datos común.
+ Los datos intercambiados usan formato JSON.
+ Los procesos de Loader y de Agents son asíncronos.

![Diagrama BPMN]()
