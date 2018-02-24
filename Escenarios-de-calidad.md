# 8. Escenarios de calidad #

Con toda la información anterior se procederá a definir los escenarios de calidad que influencian esta arquitectura.

En las próximas páginas se muestra una tabla con la lista de escenarios identificados.

Número de escenario:
 - Fuente de estímulo
 - Estímulo
 - Entorno
 - Artefacto
 - Respuesta
 - Medición de la respuesta
 - Atributo de calidad afectado

1:
 - Sistema de participación por parte de los agentes 
 - Realiza una petición de información sobre sus datos 
 - Tiempo de ejecución 
 - Agents 
 - El sistema recibe la respuesta adecuada 
 - La información es recibida en menos de 15 seg. A cualquier hora del día. 
 - AT001

2:
 - Desarrollador 
 - Se introduce un nuevo Parser 
 - Desarrollo 
 - Parser 
 - La modificación es introducida adecuadamente 
 - El sistema es compilado y pasa todas las pruebas 
 - AT002

3:
 - Desarrollador 
 - Se implementan nuevos registros para la generación de informes de error
 - Desarrollo 
 - ReportWriter, DBUpdate y Parser
 - La opción es implementada con cambios mínimos que solamente afectan al módulo de generación de informes 
 - Menos de un día de trabajo. 
 - AT003

4:
 - Desarrollador
 - Se añade un nuevo formato de salida 
 - Desarrollo 
 - Agents y DBManagement 
 - Se incluye el nuevo formato con cambios mínimos en el código 
 - Menos de un día de trabajo 
 - AT004

5: 
 - Desarrollador 
 - Se introduce la opción de cambio de información de los agentes 
 - Desarrollo
 - Agents y DBManagement 
 - La información se cambia adecuadamente o se genera el error identificando el problema 
 - Menos de un día de trabajo 
 - AT005

6:
 - Desarrollador 
 - Se añade un nuevo formato a los web-services 
 - Desarrollo 
 - Agents 
 - Se implementa el nuevo formato 
 - Menos de dos días de trabajo 
 - AT006

7:
 - Administrador del Sistema 
 - Cargar una hoja excel en el sistema (DB) 
 - Tiempo de ejecución 
 - Parser, DBUpdate and ReportWriter 
 - Se carga una Excel sin errores en un tiempo razonable < 1 segundo por cada 10 agentes 
 - AT007

8:
 - Desarrollador
 - Cargar un sistema en el sistema (DB) 
 - Desarrollo/ Tiempo de ejecución 
 - Parser, DBUpdate and ReportWriter (Optional) 
 - La carga debe hacerse de manera segura 
 - No es posible acceder a los datos personales de los usuarios salvo el administrador del sistema, que tampoco puede acceder a las contraseñas. 
 - AT008

9:
 - Participantes 
 - Accede a la aplicación 
 - Tiempo de ejecución 
 - Agents 
 - Cada agente puede acceder a sus datos, pero no a los datos de otros agentes 
 - El acceso a los datos se permite solamente cuando la información de email/contraseña son correctas. AT009

10:
 - Administrador del Sistema 
 - Carga un fichero Excel en la base de datos 
 - Tiempo de ejecución 
 - Parser, DBUpdate y ReportWriter 
 - El proceso de carga se realiza de una forma fiable y es posible chequear que los datos han sido cargados adecuadamente. 
 - No hay errores en la base de datos ni registros duplicados. Ningún agente tiene menos información que la requerida. 
 - AT010

11:
 - Administrador del Sistema 
 - Carga un fichero Excel en la base de datos 
 - Tiempo de ejecución 
 - Parser, DBUpdate y ReportWriter 
 - El proceso de carga se comporta de una forma habitual y las opciones son fáciles de comprender 
 - El sistema muestra ayuda si el usuario la solicita. Los mensajes de error y otra información son comprensibles por personal técnico 
 - AT011

12:
 - Sistema de Agentes 
 - Accede al servicio Web 
 - Tiempo de ejecución 
 - Agents 
 - El sistema de Agentes solicita información sobre un usuario pasando una combinación de email y contraseña 
 - Se envía respuesta 200 OK si la combinación aparece en el sistema o error en caso contrario 
 - AT012

13:
 - Desarrollador 
 - Implementa el sistema 
 - Desarrollo 
 - Agents, Loader 
 - Los desarrolladores pueden implementar el sistema 
 - El sistema puede implementarse en 2 semanas 
 - AT013

14:
 - Administrador del Sistema 
 - Despliega el sistema 
 - Despliegue 
 - Loader, Agents 
 - El sistema es desplegado en un entorno de producción 
 - El sistema puede desplegarse en menos de una hora 
 - AT014

15:
 - Sistema de Agentes 
 - Enviar correos a usuarios 
 - Tiempo de ejecución 
 - Agents 
 - El sistema de Agentes enviara un correo personalizado en texto plano a un usuario previamente seleccionado 
 - Se recibirá un correo con la información escrita que se desee enviar 
 - TC005