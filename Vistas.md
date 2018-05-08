# 9. Vistas #

En los próximos párrafos se describirán algunas de las vistas identificadas y se documentarán de acuerdo con las instrucciones definidas en la guía de aprendizaje.

Vista | Stakeholders | Restricciones | Atributos de calidad | Escenarios
:- | :- | :- | :- | :- | 
Context | ST-01, ST-02, ST-03, ST-04, ST-05 | TC001, TC002, TC003, TC004, TC005 | AT011, AT013 | 11, 13, 15
Loader | ST-01, ST-02, ST-04, ST-05 | TC001, TC002, TC004, TC006 | AT002, AT003, AT004, AT007, AT008, AT010, AT011, AT013 | 2, 3, 4, 7, 8, 10, 11, 13
Agents | ST-01, ST-03, ST-04, ST-05 | TC001, TC002, TC003, TC005, TC006, TC007 | AT001, AT005, AT006, AT008, AT009, AT012, AT013 | 1, 5, 6, 8, 9, 12, 13, 15

En los catálogos y en las vistas se han definido tanto los elementos obligatorios como opcionales (voluntarios). Es responsabilidad de cada equipo eliminar los que no vaya a implementar.

## 9.1 Contexto ## 

La vista de sistema describe los dos subsistemas en interacción, así como sus interfaces.

### 9.1.1 Presentación principal ### 

![Vista Contexto](https://github.com/Arquisoft/inci_e2a/blob/master/wiki_imagenes/Contex%20View.png)

### 9.1.2 Catálogo de elementos ### 

*9.1.2.1 Elementos*

Elemento | Propiedades |
:- | :- |
Loader | Se encarga de la introducción de las listas de agentes, asi como sus tipos, en el sistema. Lee un fichero xls con los datos de los agentes y un fichero csv con los tipos de los mismos. Crea las claves. Añade los emails para los usuarios dados de alta.
Agents | Es el módulo usado por los agentes para comprobar que han sido dados de alta y opcionalmente para hacer el cambio de clave u otros datos. Tambien lo utilizarán para enviar las incidencias al sistema.
DataBase | Este módulo encapsula los accesos a la base de datos.

*9.1.2.2 Relaciones*

Los datos de los agentes se introducen en el sistema a través de la interface ReadList del módulo Loader. Para cada usuario, se crea una clave y se emite un email con todos los datos del usuario.

Posteriormente se envían a la base de datos a través de la interfaz UpdateDB del módulo DataBase.

El módulo Agents permite al usuario entrar en sesión a través del servicio web AgentsService con el método getAgentsInfo, para comprobar sus datos. Para ello, Agents pide los datos al módulo DataBase a través de la interfaz AgentsService.

Opcionalmente se puede implementar el método changeInfo que permite al usuario cambiar el mail y/o contraseña. Para este fin, el módulo Agents solicita al módulo DataBase el cambio de clave a través del método comentado anteriormente.

*9.1.2.3 Interfaces / Puertos*
_9.1.2.3.1 Loader_

Interface | Tipo | Tecnología | Propiedades
:- | :- | :- | :- |
ReadList | Interface | Invocación mediante línea de comandos | Se invocará como un programa en consola

_9.1.2.3.2 Agents_

Interface | Tipo | Tecnología | Propiedades
:- | :- | :- | :- |
AgentService | Interface | Servicio Web | Este servicio se invocará a través de una petición HTTP

_9.1.2.3.3 DataBase_

Interface | Tipo | Tecnología | Propiedades
:- | :- | :- | :- |
GetParticipant | Interface | Invocación a Método | Devuelve los datos de un ciudadano.
UpdateDB | Interface | Invocación a Método | Inserta en la base de datos los datos de un ciudadano, incluida su contraseña
UpdateInfo | Interface | Invocación a Método | Actualiza la clave del usuario en la base de datos.

*9.1.2.4 Comportamiento*

_9.1.2.4.1 Loader_

Ver el párrafo 9.2.2.3.4.

Además, puede hacer las siguientes opciones:

* (Opcional) el subsistema que cree los emails debería implementarse de forma que permita emails o cartas en el futuro en diferentes formatos (Word, ODT, PDF, RTF, ETC.).

* (Opcional) Si el fichero viniera con errores, se detectarían y se enviarían los datos a un fichero de LOG para su posterior tratamiento.

* (Opcional) El parser de los datos de entrada debería ser configurable para permitir datos en diferentes formatos (Excel, TXT, etc.)

_9.1.2.4.2 Agents_

Permite a los usuarios poder acceder al sistema para comprobar que han sido dados de alta, usando la información recibida en el email. Los usuarios podrían no acceder directamente mediante un navegador Web, sino a través de un sistema externo que invoca el módulo como un servicio Web.

_9.1.2.4.3 DataBase_

Este módulo encapsulará las operaciones de acceso a la base de datos así como la tecnología a utilizar.

## 9.2 Loader ##

La vista de Agents Reader muestra el primer nivel de descripción de los componentes.

### 9.2.1 Presentación principal ###
![Vista Loader](https://github.com/Arquisoft/inci_e2a/blob/master/wiki_imagenes/Vista%20Loader.jpg)

### 9.2.2 Catálogo de elementos ### 

*9.2.2.1 Elementos*

Elemento | Propiedades
:- | :- |
Parser | Lee los datos de entrada del Excel (así como del fichero CSV que contiene los tipos de agentes), y los transforma en un contenedor de objetos que puede ser recorrido para su inserción en la base de datos. También crea el usuario/password de los agentes, y el identificador usado para la comunicación. Durante el diseño y la implementación hay que partir este componente en los subcomponentes necesarios para separar todos estos servicios y hacerlo de manera que se cumplan los atributos de calidad AT002, AT003, AT004 y AT007.
Business | Encapsula todas las operaciones de base de datos usando interfaces para permitir el acceso a la base de datos.
ReportWriter | Recibe cadenas de información con los datos del usuario que fue imposible de dar de alta y las razones de dicho fallo y escribe un registro en un fichero de texto secuencial, indicando toda la información necesaria para poder revisar visualmente los fallos.

*9.2.2.2 Relaciones*

El componente Parser recibe los ficheros de entrada Excel y CSV y, mediante un parser específico para cada fichero, los convierte en objetos. Añade a éstos objetos el identificador (usuario) y el password (generado de forma aleatoria), y lo añade a la base de datos utilizando el componente DBUpdate.

Si se producen errores en la carga de datos (DNI duplicados, campo DNI vacío, etc.) o si el componente de la base de datos devuelve un error, esta información se escribe en un fichero de LOG mediante la interface WriteReport y el componente ReportWriter.

(Opcional) Si aparecen otras situaciones de error se pueden documentar usando el mismo componente ReportWriter.

*9.2.2.3 Interfaces / Puertos

_9.2.2.3.1 Parser_

Interface | Tipo | Tecnología | Propiedades
:- | :- |:- | :- |
ReadList | Interface | Invocación a Métodos | Lee el fichero de Excel con los datos de una lista de ciudadanos.
Loader | Port |  | Crea los subcomponentes del parser necesarios para procesar el fichero de entrada.

_9.2.2.3.2 Business_

Interface | Tipo | Tecnología | Propiedades
:- | :- |:- | :- |
AgentService | Interface | Invocación a Métodos | Recibe un objeto con la información para insertar/modificar/eliminar en la base de datos.
AgentServiceImpl | Port |  | En cada método llama a los métodos execute de la interfaz Command.
Command | Interface | Invocación a Métodos | Interfaz encargada de definir el método execute, que redefinirán las clases definidas en AgentService.
CommandExecutor | Port |  | Clase que se encarga de ejecutar el método execute() de una clase de tipo Command, de tal manera que las operaciones llevadas a cabo por el execute() queden persistentes en la base de datos, abriendo un contexto de persistencia.

_9.2.2.3.3 ReportWriter_

Interface | Tipo | Tecnología | Propiedades
:- | :- |:- | :- |
EmailWriter | Interface | Invocación a Métodos | Interfaz que define el metodo write(string)
txtEmailWriter | Port |  | Clase que implementa la interfaz EmailWriter, encargada de escribir el email en el fichero log.
LogWriter | Port |  | Clase estática que añade al fichero log una línea pasada por parámetro.

_9.2.2.3.4 Parser_

Introduce las listas de ciudadanos en el sistema a partir de ficheros Excel formados por filas de ciudadanos, cada una con la siguiente información (excepto la primera fila que contiene las cabeceras):

* Nombre (y apellidos para las Personas) : String

* Email (con un formato acorde a las convenciones de correo electrónico) : String

* Tipo (representa el tipo de agente) : int

* Identificador (será único para cada agente, así como su nombre de usuario) : String

* Localización (opcional para las Personas y Entidades) : String

La invocación se hará mediante un programa batch ejecutado en línea de comando por el administrador del sistema. Durante la importación las listas de ciudadanos, se creará un usuario por cada ciudadano, cuyo nombre de usuario coincidirá con el correo electrónico y se generará una contraseña aleatoria. La combinación adecuada de email/contraseña permitirá al usuario entrar al sistema, acceder a su información y participar en el portal.

Este componente también creará los emails personales comunicando al usuario que ha sido añadido al Sistema de Incidencias, e informando de su clave de acceso.

_9.2.2.3.5 DBUpdate_
Actualiza la base de datos. Ver 9.1.2.4.3.

_9.2.2.3.6 ReportWriter_

Guarda en un fichero de texto la información de los errores producidos en el proceso de conversión. La información básica a guardar es:

*Identificador del usuario del que se ha obtenido el error*

*Descripción del error (con toda la información necesaria)*

### 9.2.3 Diagrama contextual ###
Ver 9.1.

### 9.2.4 Justificación de las decisiones ###

Las decisiones que han llevado a este diseño son:

Escenario | Atributos de calidad | Justificación
:- | :- | :- |
2 | AT002 | El acceso al parser a través de la implementación de una interfaz, garantiza un cambio rápido de parser sin tocar el código ya realizado en otras partes de la aplicación, siempre y cuando se implemente dicha interfaz con sus respectivos métodos.
3 | AT003 | Prever una interfaz y un objeto que pueda estar vacío para el informe de errores (WriteReport) facilita la modificabilidad en caso de añadir nuevos tipos de registros posteriormente.
5 | AT005 | La utilización de una base de datos relacional ofrecerá un acceso eficiente a la información de los usuarios
6 | AT006 | Utilizar una base de datos con características de seguridad habilitadas podrá garantizar que los datos están aislados de accesos indebidos. El envío de la contraseña d manera individualizada evita que la información pueda ser leída por otros ciudadanos.
8 | AT008 | La utilización de una base de datos relacional con acceso mediante SQL puede permitir a los alumnos verificar que los datos han sido cargados adecuadamente
10 | AT010 | La utilización de una aplicación batch que pueda ser ejecutada manualmente o configurada para su ejecución automatizada es una práctica común entre los administradores de sistemas
14 | AT014 | Una aplicación batch independiente puede ser ejecutada directamente sin ninguna necesidad especial para su despliegue

<a name="Agents"></a>
## 9.3 Agents ##

### 9.3.1 Presentación principal ###

![Vista Agents](https://github.com/Arquisoft/inci_e2a/blob/master/wiki_imagenes/Vista%20Participants.png)

### 9.3.2 Catálogo de elementos### 

*9.3.2.1 Elementos*

Elemento | Propiedades
:- | :- |
Agents | Se accede a través de un servicio web: AgentsService, que permite al usuario acceder a sus datos en el sistema con getAgentsInfo y el método changeInfo que permite al usuario cambiar su clave de acceso y el mail.
DBManagement | Se accede a través de la interfaz CitizenDAO, que es llamada desde el servicio AgentsService, y devuelve los datos de un agente con getAgents y (opcional) para actualizar la información del agente con updateInfo.

*9.3.2.2 Relaciones*

El Sistema de Incidencias invoca Agents utilizando una llamada a un servicio web que es procesada por getAgentsInfo (enviado email/contraseña/kind) y éste accede a los datos encapsulados en DBManagement mediante la interface CitizenDAO. Si la combinación email/contraseña/kind es correcta se devuelve la información del usuario en formato JSON.

(Opcional) El usuario (agente) accede a Agents de forma manual al servicio web AgentsService enviado usuario/password/newPasswod y éste llama a changeInfo para modificar la clave a través del componente DBManagement.

(Opcional) Se pueden crear tantas interfaces como elementos a modificar o usar la anterior con algún tipo de código para definir los datos a modificar.

*9.3.2.3 Interfaces / Puertos*

_9.3.2.3.1 Agents_

Interface | Tipo | Tecnología | Propiedades
:- | :- | :- | :- |
AgentsService | Interface | Servicio Web | Permite el acceso a los datos de un agente mediante la combinación email/contraseña/kind a través del método getAgentInfo. Con el método changeInfo permite cambiar el usuario y/o contraseña.
GetPIP | Port |  | Hace la validación del usuario antes de pedir los datos.
ChangeIP | Port |  | Hace la validación del usuario antes de solicitar el cambio de clave.
AgentController | Interface (Requerida)  | Controlador | Recibe los datos del usuario y los acepta en caso de que sean válidos.
UInfoR | Port |  | --
GetPR | Port |  | --

9.3.2.3.2 DBManagement

Interface | Tipo | Tecnología | Propiedades
:- | :- | :- | :- |
AgentDAO | Interface | Invocación a Métodos | Permite la solicitud de la información para el usuario con el método getAgent y la solicitud de cambio de contraseña y/o usuario a través de updateInfo.
UInfoP | Port |  | --
GetPP | Port |  | --

9.3.2.4 Comportamiento

9.3.2.4.1 Agents Ver 9.3.2.2.

Implementa un servicio web REST para gestionar las peticiones de información sobre los usuarios. La petición principal será una petición HTTP POST que se realizará a la dirección:

<URIServicioWeb>/info

Donde <URIServicioWeb> representa la URI en la que está desplegado el servicio Web. La petición POST contiene datos JSON con la siguiente estructura:

```json
{
   "login": "email",
   "password": "password", 
   "kind": "tipo_usuario" 
}
```
En caso de que la combinación login/password/kind aparezca en la base de datos, la respuesta será 200 OK con el cuerpo JSON de la forma:

```json
{
   "id": "id_usuario",
   "name": "nombre_usuario",
   "surname": "apellido_usuario",
   "email": "email",
   "kind": "tipo_usuario",
   "kindCode": "id_kind",
   "location": "localizacion_usuario"
}
```
En caso de que la combinación (email, password, kind) no aparezca, la respuesta será “404 Not found”. Si los parámetros no son correctos se deuelve un código de error HTTP 406.

(Opcional) Se puede implementar un interfaz HTML para que el servicio Web pueda también ser utilizado por personas a través de un navegador Web convencional.

(Opcional) El servicio Web puede ser extendido para permitir a los usuarios cambiar su password.

_9.3.2.4.2 DBManagement_

Encapsula todos los accesos a la base de datos.

### 9.3.3 Diagrama contextual ###
Ver 9.1.

### 9.3.4 Justificación de las decisiones### 

Las decisiones que han llevado a este diseño son:

Escenario | Atributos de calidad | Justificación
:- | :- | :- |
1 | AT001 | La utilización de un servicio web REST aprovecha de la tecnología HTTP y facilita el despliegue del sistema en infraestructuras de alta disponibilidad como pueden ser servidores Web, tanto locales como en la nube.
4 | AT005 | La encapsulación de las características del modelo que afectan a la base durante el desarrollo y la utilización de un framework basado en MVC facilitará el desarrollo de nuevas funcionalidades como las vistas basadas en HTML o el cambio de clave o nuevos servicios de los usuarios.
6 | AT006 | La utilización del framework Spring Boot facilitará el desarrollo posterior de características comunes de la web como la negociación de contenido, dado que el framework ya contiene herramientas para su implementación.
8 | AT008 | La restricción de acceso mediante email/password se considera suficientemente segura para este proceso. Las claves deberían almacenarse encriptadas.
9 | AT009 | El desarrollo de un servicio web REST basado en formatos JSON facilitará la creación de pruebas. El framework Spring Boot contiene varias herramientas para pruebas unitarias y de integración.
12 | AT012 | El uso de un servicio web REST permitirá el acceso automático al sistema a través de software cliente.
13 | AT013 | El API del servicio web es simple y contiene la funcionalidad mínima necesaria. La utilización del framework Spring Boot facilitará el desarrollo por los estudiantes dado que el framework tiene soluciones para toda la funcionalidad requerida.
14 | AT014 | La utilización del framework Spring Boot facilita el despliegue. Hay varios ejemplos que muestran cómo desplegar aplicaciones basadas en Spring Boot en servidores de producción.

## 9.4 Vista de Paquetes ##

### 9.4.1 Presentación principal ### 

### 9.4.2 Catálogo de elementos ### 

*9.4.2.1 Elementos*

*9.4.2.2 Relaciones*

*9.4.2.3 Interfaces / Puertos*

*9.4.2.4 Comportamiento*

### 9.4.3 Diagrama contextual ### 

Ver …

### 9.4.4 Justificación de las decisiones ### 

Las decisiones que han llevado a este diseño son:

Escenario | Atributos de calidad | Justificación
:- | :- | :- |
 | | |

## 9.5 Vista de Despliegue ##

### 9.5.1 Presentación principal ### 

### 9.5.2 Catálogo de elementos ### 

*9.5.2.1 Elementos*

*9.5.2.2 Relaciones*

*9.5.2.3 Interfaces / Puertos*

*9.5.2.4 Comportamiento*

### 9.5.3 Diagrama contextual ### 

Ver …

### 9.5.4 Justificación de las decisiones ### 

Las decisiones que han llevado a este diseño son:

Escenario | Atributos de calidad | Justificación
:- | :- | :- |
 | | |