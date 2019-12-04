A gran escala la arquitectura es la siguiente:

[[https://github.com/GustavoMeza/FacebookCloneWebApp/blob/master/Arquitectura.png]]

Cada componente a su vez esta estructurado como un **MVC**
Para cada componente se especifica en su documento de configuración:
- URL del modelo en la API
- URL del view
- Un método Bind para adaptar el modelo en el view.

Esta configuracion es pasada a un `ComponentBuilderFactory` que regresa un `componentBuilder` para esa configuración.

Este `compenentBuilder` puede ser usado en la pagina o bien dentro de otro componente.

Para una mejor UX el componentBuilder regresa un template vacío y lo va llenando de manera asíncrona.

Todas las requests al API son procesadas por un `RequestHandler`, que obtiene los tokens de autenticación necesarios de un cookie y agrega los encabezados de autenticación a la petición HTTP.

También redirije a signin en caso de ocurrir un error de autenticación.