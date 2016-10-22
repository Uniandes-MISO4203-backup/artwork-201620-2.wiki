|  | |
|----------------------|-------------------------------------------|
|Id caso de uso:| R031 |
|Nombre caso de uso:| Administrar perfil del usuario |
|Autor: | Adriana Marcela Osorio Fernández |
|Actores:| Cliente, Artista|
|Resumen:| El actor se encuentra autenticado en la aplicación, puede ver el icono de Información del Perfil en la parte derecha de la pantalla y en el menú principal, al presionar el icono puede ver la información detallada de su perfil. |
|Precondición: | El actor debe estar autenticado en la aplicación |
|Curso básico de eventos:| 1. El cliente ingresa a la aplicación con el caso de uso R001. |
|                        | 2. El cliente puede ver el icono del perfil, en la parte superior derecha de la pantalla y en el menú principal. |
|                        | 3. El  cliente da click en el icono del perfil. |
|                        | 4. El sistema abre la pagina client, en donde el cliente puede ver la información detallada de su perfil:Nombre, Apellidos, dirección física ("para envío de comprobantes"), dirección de correo electrónico, estado y rol. Adicionalmente se visualizaran los botones: Medios de Pagos, Lista de deseos y Mensajes.|
|                        | 5. El cliente presiona el botón Medio de pagos registrados y se visualizan las tarjetas de crédito que el actor tenga registradas|
|                        |  6. El cliente presiona el botón lista de deseos y se visualiza la lista de deseos con los items agregados por el actor.|
|                        |  7. El cliente presiona el botón "Mensajes" y se visualiza la lista de mensajes que el actor a enviado al administrador .|
|Postcondición:| Si el cliente no tiene Medios de Pagos registrados, mensajes o lista de deseos, estos se mostrarán vacíos. |
|Caminos de excepción: | Si el usuario autenticado tiene perfil de artista al presionar en el icono perfil se abrirá la pagina Artist, donde se puede ver la información detallada de su perfil:Nombre, Apellidos, dirección física ("para envío de comprobantes"), dirección de correo electrónico, estado y rol. Adicionalmente se visualizará el botón Artwork, donde se visualizaran las obras de arte del artista|