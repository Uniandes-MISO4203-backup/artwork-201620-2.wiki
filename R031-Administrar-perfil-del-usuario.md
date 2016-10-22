|  | |
|----------------------|-------------------------------------------|
|Id caso de uso:| R031 |
|Nombre caso de uso:| Administrar perfil del usuario |
|Autor: | Adriana Marcela Osorio Fernández |
|Actores:| Cliente, Artista|
|Resumen:| El actor se encuentra autenticado en la aplicación, puede ver el icono de My Profile en la parte derecha de la pantalla y en el menú principal, al presionar el icono ingresa a la pantalla donde encuentra su nombre con los botones edit y detail, el actor da click en el botón Detail y puede ver la información detallada de su perfil. |
|Precondición: | El actor debe estar autenticado en la aplicación |
|Curso básico de eventos:| 1. El actor ingresa a la aplicación con el caso de uso R001. |
|                        | 2. El actor puede ver el icono del perfil, en la parte superior derecha de la pantalla y en el menú principal. |
|                        | 3. El  actor da click en el icono del perfil. |
|                        | 4. El sistema abre la pagina básica de perfil, donde se encuentra el nombre del actor y los botones Edit y Detail|
|                        | 5. El actor da click en el botón detail y puede ver la información detallada de su perfil:Nombre, Apellidos, edad, dirección de correo electrónico, estado y rol. Adicionalmente para el rol de cliente se visualizaran los botones: Tarjeta de Credito, Lista de deseos y Mensajes y para el rol de Artista se visualizara el botón Obras de arte.|
|                        | 5. El actor presiona el botón Tarjetas de Credito y se visualizan en la parte de abajo de la pantalla las tarjetas de crédito que el actor tenga registradas|
|                        |  6. El actor presiona el botón lista de deseos y se visualiza en una nueva pantalla la lista de deseos con los items agregados por el cliente.|
|                        |  7. El actor presiona el botón "Mensajes" y se visualiza en una nueva pantalla la lista de mensajes que el actor a enviado al administrador .|
|Postcondición:| Si el cliente no tiene Medios de Pagos registrados, mensajes o lista de deseos, estos se mostrarán vacíos. |
|Caminos de excepción: | Si el usuario autenticado tiene perfil de artista y puede ver la información detallada de su perfil:Nombre, Apellidos, nacionalidad, score, dirección de correo electrónico, estado y rol. Adicionalmente se visualizará el botón Artwork, donde se visualizaran las obras de arte del artista|