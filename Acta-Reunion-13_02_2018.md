# Tercera Entrega #

Para esta entrega es necesario implementar los módulos inciManager e inciDashboard. Esta es la reunión que ha tenido lugar para la implementación del primero: InciManager

## Participantes en la reunión ##

+ Jesus García Minas.
+ Pelayo García Torre.
+ José Antonio García García.

## Decisiones tomadas ##

+ Se creará una clase ***User*** del tipo *@OneToMany* con los siguientes campos:
    + nombreAgente: String
    + passwordAgente: String
    + Set<Incidencia> incidencias

+ Se creará una clase ***Incidencia*** del tipo *@ManyToOne* con los siguientes campos:
    + usuario: User
    + nombreIncidencia: String
    + descripcion: String
    + localizacion: localization
    + etiquetas: List<String>
    + informacionAdicional: *multimedia*
    + listaCampos: Map<String,String> (Map<propiedad,valor>)
    + estado: enum = {ABIERTA,PROCESANDO,CERRADA,ANULADA}
    + caducidad: Date
    + entidadAsignada: String  **
    + comentarioOperario: String **

+ Para enviar la informacion al broker de Kafka se formaterán todos los datos que pueda llegar a necesitar el modulo InciDashboard de la siguiente forma y orden:
~~~
NombreUsuario@nombreIncidencia@descripcion@localizacion@etiquetas_#1@informacionAdicional_#2@listaCampos_#3@estado@entidadAsignada@comentarioOperario@caducidad
 ~~~

+ Es necesario crear un formulario para rellenar los datos de una incidencia.
+ Se creará una vista a modo de historial de incidencias enviadas por un agente.
+ (Opcional) Se creará un chat-bot con preguntas predefinidas para hacer mas dinámica la introdución de datos.

## Anotaciones ## 
+ Los campos con "**" al final son campos que igual no son necesarios, se preguntará al profesor sobre los mismos.
+ #1: Las etiquetas se separarán mediante "$". Un ejemplo seria:
 ~~~
 ...@Oviedo$Verano@...
 ~~~
+ #2: Se plantea la opción de subir los archivos multimedia a una Nube, por lo que este campo puede ser un enlace a dicho archivo
+ #3: Cada pareja ira separada por "$". La clave y el valor irán separados por ",". Un ejemplo seria el siguiente:
 ~~~
 ...@temperatura,20$viento,60@...
 ~~~