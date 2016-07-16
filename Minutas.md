# Descripción del segmento

***

En esta página se irán recopilando las minutas de las reuniones que se mantengan con el cliente, además de un registro de actividades y del proceso de desarrollo.


***

## Jueves 17/3/16 Entrevista con Emanuel. 18Hs. Facultad de Informática UNLP.
En este primer encuentro con el cliente se recavaron datos acerca del sistema que el cliente desea. Se obtuvieron ademas algunos requisitos de los usuarios del nuevo sistema.
El objetivo del sistema es brindar una plataforma que posibilite a la gente ofrecer un espacio de su hogar para alojar a visitantes que busquen convivir con nativos del lugar.
Los usuarios que se registren en el sitio van a poder ser tanto propietarios como inquilinos ademas van a acceder a una modalidad premium (mediante un pago), que les permite colocar una foto de su propiedad para el catalogo.
Se conoció ademas que los datos de registro solicitados serán: nombre, apellido, fecha de nacimiento, teléfono, correo (username) y clave.
De los usuarios no registrados se sabe que pueden: ver la página, utilizar el buscador y ver tanto la lista de resultados como los detalles del propietario. Lo único que NO puede hacer es aplicar solicitud de alojamiento.


***

## Jueves 31/3/16 Entrevista con Emanuel. 18Hs. Facultad de Informática UNLP.
Se supo que el sistema actual es mantenido por un conocido de los dueños y que ellos no tienen conocimiento de sistemas. Por lo cual se va a requerir una interfaz de administración amigable y de fácil de usar, ya que los dueños van hacerse cargo de la administración del nuevo sistema.
Dada la naturaleza del requerimiento del cliente, el sistema va a permitir que pueda ser administrado desde cualquier lugar, sin depender de un solo lugar físico.
Los alojamientos son voluntarios. Solo al momento de obtener el tipo de usuario Premium se requiere un pago por tarjeta de crédito.
En el sitio se van a identificar cuatros tipos de usuarios (visitante o no registrado, registrado, registrado Premium y administrador). Los usuarios registrados (común o Premium) pueden ser al mismo tiempo viajero/propietario.
Los usuarios deben tener la posibilidad de ver una lista con las solicitudes de couch y su estado.
El administrador puede modificar los tipos de couch.
Las cuentas de usuario pueden ser eliminadas por el administrador.
Los administradores deben poder hacer a un usuario administrador y también poder sacarlo de administrador.
Se conocieron los datos de una publicación de alojamiento: Ciudad, Título, Descripción, Fotos, Capacidad y Tipo.
El nuevo sitio WEB debe respetar el logo y los colores del blog actual.
El blog actual maneja de 144 a 150 conexiones diarias. Los usuarios del blog actual deberán registrarse en el nuevo sistema.


***

## Viernes 1/4/16 Videoconferencia con Emanuel. 18Hs. Facultad de Informática UNLP.
Se requiere que el sistema pueda generar para el
administrador un listado de usuarios existentes. Que los administradores puedan ver el
historial de todas las reservas hechas y los usuarios solamente su propia lista de
reservas. Es necesario un sistema de seguridad para las conexiones cliente/servidor.
La velocidad de respuesta del sitio debe ser óptima para brindar una buena experiencia
de uso. El sistema debe poder generar copias de seguridad a diario para evitar pérdidas
de datos ante situaciones adversas. El sistema debe ser estable y evitar todo tipo de
situaciones que generen problemas de conexión con los usuarios. El sistema deberá
poder agregar nuevas funcionalidades en el futuro. El tiempo de finalización del
proyecto debe estar estipulado en no más de 3 meses.

***

## Martes 12/4/16 Encuentro grupal.
Se corrigió el documento Std 830 - SRS V1.0 y se generó una nueva versión del mismo: Std 830 - SRS V1.1.
Se empezó a construir el modelo conceptual de la base de datos que tendrá el sistema y además comenzamos con la identificación de algunas historias de usuario .

***

## Martes 19/4/16 Encuentro grupal.
En esta ocasión se escribieron todas las historias de usuario identificadas hasta el momento. Posteriormente fueron subidas, con su correspondiente descripción y criterios de aceptación, a Pivotal Tracker para que estén disponibles al momento de la planificación de los sprints.

***

## Jueves 28/4/16 Encuentro grupal.
Comenzamos con la confección del documento PGP (Plan de Gestión de Proyecto) V1.0. El armado del documento consistió en nombrar y describir las metodologías de desarrollo a utilizar, como así también nos encargamos de hacer un analisís y revisión de los costos del proyecto, para elaborar un presupuesto del mismo.

***

## Martes 03/5/16 Encuentro grupal.
Se corrigieron y se agregaron más historias de usuario al Pivotal Tracker.
Finalizamos con la confección del documento PGP V1.0. 
También se hicieron algunas pruebas relacionadas con la base de datos que utilizará el proyecto (conexión de la página web con la base de datos y transacciones entre la base de datos y la página web).

***

## Martes 10/5/16 Encuentro grupal.
Se confeccionó la tabla de riesgos y se elaboraron algunos de los items del documento diseño de interfaz.

***

## Lunes 16/5/16 Encuentro grupal.
Se terminó de definir la tabla y se distribuyeron los riesgos a cada integrante para desarrollar.
Se terminó de completar el documento diseño de interfaz.

***

## Miércoles 18/5/16 Encuentro mediante videoconferencia.
Se unificaron en el documento riesgos los tratamientos de cada uno de los riesgos anteriormente distribuidos.
Se verificó que todos los documentos se encuentren en orden para entregar. 

***

## Jueves 19/5/16 Nuevo encuentro con el cliente y firma de documentos - Comienzo del primer SPRINT.
A partir de este momento comienza el sprint hacia la primer demo.
Ya se encuentra lista la lista de funcionalidades a realizar.
Miguel Macagno es seleccionado como Scrum Master para este Sprint.

***

## Lunes 23/5/16 Comienzo del desarrollo.
Cada uno de los desarrolladores toma historias de usuario del pivotal tracker para desarrollar.

***

## Viernes 27/5/16 Resumen de semana.
Durante la semana de han desarrollado la mitad de las historias de usuario.
Hemos tenido que agregar una nueva historia a este sprint debido a que tenia dependencia con una historia solicitada
por el cliente.

***

## Miércoles 1/6/16 Fin de desarrollo.
Se han terminado de desarrollar las historias solicitadas por el cliente para el primer sprint.
Comienza la etapa de testeo de las funcionalidades y solución de errores.

***

## Jueves 2/6/16 Algunos cambios menores en el código.
Hemos actualizado el código para que sea mas funcional al requerimiento del cliente.

***

## Sábado 4/6/16 Primera demo del sistema.
Se han mostrado y probado las funcionalidades establecidas para la primer demo.
Se rechazaron 2 historias de usuario y serán re-entregadas en la próxima demo.
La primer historia rechazada refiere a la eliminación de cuentas del sistema, en la cual se debe comprobar en el caso de que la cuenta sea administrador que no sea la ultima cuenta de esa clase, o el sistema quedaría sin administradores.
La segunda historia rechazada es en cuanto a las cuentas "premium" las cuales deben informar el estado "premium" al usuario una vez que éste ha abonado la membresía.

***

## Lunes 6/6/16 Reunión de equipo de desarrollo para planificación del segundo Sprint - Comienzo del segundo Sprint.
Nos hemos reunido y votado los puntajes de las historias de usuario para la próxima demo.
Se comienza con el desarrollo de las historias de usuario del segundo Sprint.

***

## Martes 7/6/16 Primeras funcionalidades del segundo Sprint terminadas.
Se ha comenzado el desarrollo de las primeras historias de usuario.

***

## Jueves 9/6/16 Reunión con el cliente.
Nos hemos reunido con el cliente a fin de aclarar algunas dudas surgidas durante el desarrollo del sistema.
Se han aclarado dudas respecto a al sistema de reservas y puntuaciones tanto de couchs como de usuarios.
También se han establecido ciertas pautas respecto a los títulos de los couchs de un mismo usuario evitando que se agreguen dos couchs de igual titulo para el mismo dueño.

***

## Miércoles 15/6/16 Nuevas funcionalidades del segundo Sprint terminadas.
Se han terminado las historias referentes a couchs (Búsqueda, creación, modificación y baja).
Surgen dudas respecto a reservas (estados y cancelaciones)

***

## Jueves 16/6/16 Reunión con el cliente.
En la reunión planteamos nuestras dudas y se corrigieron aspectos del cuadro de búsqueda
El cliente nos definió como quiere el sistema de reserva.

***

## Miércoles 22/6/16 Resumen de semana.
Se han terminado las historias referentes a reservas, calificaciones y comentarios.
Se han mejorado aspectos visuales.
Se han preparado casos de prueba para la segunda demostración con el cliente.
Se ha mejorado la modificación de couch.
Se modifico el cuadro de búsqueda para cumplir con las especificaciones del cliente.

***

## Viernes 24/6/16 Segunda demo del sistema.
Se han mostrado y probado las funcionalidades establecidas para la segunda demo.
Se rechazo una historias de usuario referida a las reservas que ya fueron concretadas, ahora se debe mostrar que la reserva que fue aceptada y que cuando pasó su tiempo se mostrara con un nuevo estado "finalizada" e indicada correctamente al usuario y será re-entregada en la próxima demo.

***

## Martes 28/6/16 Corrección de la historia rechazada para la segunda demo y nuevas funcionalidades.
Se ha corregido la historia, generando un nuevo estado de las reservas "finalizada" y mostrando ahora correctamente dicho estado en el menú de reservas.
Se han terminado nuevas funcionalidades respecto a eliminación de comentarios por parte del administrador.

***

## Miércoles 29/6/16 Organización y Planificación del Tercer Sprint.
Nos hemos juntado para planificar el orden e importancia de las historias a desarrollar en el tercer sprint y que serán mostradas al cliente el día de mañana.

***

## Jueves 30/6/16 Reunión con el cliente.
Nos hemos juntado con el cliente para mostrar el orden de las historias a desarrollar para el tercer sprint.
También el cliente nos informó nuevos requerimientos.

***

## Sábado 2/7/16 Nuevas funcionalidades.
Se ha terminado la historia de usuario referida a eliminación de usuarios por parte del Administrador del sistema,
el cual ahora tiene habilitado un botón "Eliminar" en la lista de usuarios.

***

## Lunes 4/7/16 Nuevas funcionalidades.
Se termino de desarrollar la historia de usuario "Ver donde me alojé", en la cual el usuario puede consultar, mediante un botón en el menú mis reservas, todos los lugares donde se ha alojado.

***

## Miércoles 6/7/16 Nuevas funcionalidades.
Se termino de desarrollar la historia de usuario "Modificar costo de membresía", "Listar Administradores", "Listar Usuarios Premium", "Listar ganancias de cierto periodo", "Convertir usuario en administrador".

***

## Jueves 7/7/16 Reunión con el cliente.
El cliente solicito que en el la modificación de costos de membresia premium se muestre un historial con los últimos costos.

***

## Lunes 11/7/16 Nueva funcionalidad.
Se termino de desarrollar la historia de usuario "Ver estado de mi couch".

***

## Miércoles 13/7/16 Nuevas funcionalidades.
Se termino de desarrollar la historia de usuario "Usuarios registrados en un periodo", "Reservas aceptadas en un periodo", "Listar todas las reservas".

***

## Jueves 14/7/16 Reunión con el cliente.
El cliente solicito que los periodos de búsqueda de reservas también contengan reservas que empiezan o finalizan dentro del periodo seleccionado.

***

## Viernes 15/7/16 Corrección.
Se corrigieron aspectos solicitados por el cliente en la ultima reunión.

***

## Viernes 15/7/16 Tercera demo del sistema.
Se han mostrado y probado las funcionalidades establecidas para la tercera demo y el cliente aceptó todas las historias pendientes.
El sistema ya se encuentra en funcionamiento.