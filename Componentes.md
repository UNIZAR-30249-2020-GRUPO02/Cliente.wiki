El front-end de la aplicación se ha desarrollado utilizando la versión 9.1 de Angular. Por lo que las pantallas del cliente quedan divididas por componentes. Además de las pantallas se describirán también algunos detalles de las entidades y los servicios que se utilizan. Los cuales se comentan a continuación:
* Componente "accept": Este componente se corresponde a la ventana de aceptar o rechazar las reservas solicitadas por los usuarios, actividad la cual realizan los gerentes.
* Componente "login": En este componente se dispone de la implementación de la ventana emergente que aparece cuando un usuario desee acceder a la sección de los gerentes de la aplicación.
* Componente "busqueda": Componente que muestra la pantalla desde la cual introducir parámetros de búsqueda y lanzar una petición de búsqueda de aquellos que se correspondan con los campos solicitados.
* Carpeta "entidades": En esta carpeta se dispone de las definiciones de los campos de las entidades que se utilizan en el cliente para crear los objetos DTO mediante los cuales se realizan algunas de las peticiones de la aplicación.
* Componente "gerencia" desde esta pantalla se puede tanto consultar las reservas pendientes y/o ya aceptadas, como realizar cambios a los espacios de la aplicación (accediendo mediante el botón espacios a la ventana "mod-datos").
* Componente "info-espacio"  muestra la información del espacio que ha sido seleccionado.
* Componente "inicio" es la primera ventana que aparece al acceder al cliente de la aplicación y dispone de 3 botones para acceder a distintas secciones de la aplicación.
* Componente "mod-datos" al cual se accede desde el botón de "espacios" del gerente y permite modificar los datos de un espacio en concreto.
* Componente "mod-horario" permite visualizar los horarios de un espacio en concreto.
* Componente "reserva" es la ventana desde la cual los usuarios pueden solicitar realizar una reserva de un espacio previamente buscado y seleccionado.
* Componente "ventana-dialogo" es una ventana emergente que se utiliza para mostrar distintos mensajes al usuario, como por ejemplo feedback de las llamadas al servidor, para saber si se han realizado corrrectamente.