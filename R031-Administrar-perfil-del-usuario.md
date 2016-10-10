|  | |
|----------------------|-------------------------------------------|
|Id caso de uso:| R031 |
|Nombre caso de uso:| Administrar perfil del usuario |
|Autor: | Adriana Marcela Osorio Fernández |
|Actores:| Cliente, Artista, Administrador |
|Resumen:| El actor se encuentra autenticado en la aplicación, puede ver el icono de Información del Perfil, al presionar el icono puede ver la información detallada de su perfil. |
|Precondición: | El actor debe estar autenticado en la aplicación |
|Curso básico de eventos:| 1. El actor ingresa a la aplicación con el caso de uso R001. |
|                        | 2. El actor puede ver el icono del perfil, en la parte superior de la pantalla. |
|                        | 3. El actor da click en el icono del perfil. |
|                        | 4. El sistema abre la pagina Mi Perfil, en donde el actor puede ver la información detallada de su perfil:Nombre, Apellidos, dirección física ("para envío de comprobantes"), dirección de correo electrónico, estado y rol. Adicionalmente se visualizaran los botones: Medios de Pagos, Lista de deseos y Mensajes.|
|                        | 5. El actor presiona el botón Medio de pagos registrados y se visualizan las tarjetas de crédito que el actor tenga registradas|
|                        |  6. El actor presiona el botón lista de deseos y se visualiza la lista de deseos con los items agregados por el actor.|
|                        |  7. El actor presiona el botón "Mensajes" y se visualiza la lista de mensajes que el actor a enviado al administrador .|
|Postcondición:| Si el actor no tiene Medios de Pagos registrados, mensajes o lista de deseos, estos se mostrarán vacíos. |
|Caminos de excepción: | Si el actor no se encuentra autenticado, no podrá visualizar el icono de Información del Perfil. |