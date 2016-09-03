|  | |
|----------------------|-------------------------------------------|
|Id caso de uso:| R023 |
|Nombre caso de uso:| Qualify Artwork |
|Autor: | Adriana Marcela Osorio F. |
|Actores:| Client |
|Resumen:| 1. El cliente puede calificar una obra de arte dentro de la aplicación |
|        | 2. El cliente puede ver la calificación general de una obra de arte dentro de la aplicación|
|Precondición: | El usuario debe estar autenticado en la aplicación |
|Curso básico de eventos:| 1. El usuario ingresa a la aplicación con el caso de uso R001. |
|                        | 2. El usuario ve el detalle de una obra de arte en la aplicación. |
|                        | 3. En el detalle de la obra de arte se visualiza la calificación general de obra.|
|                        | 4. El usuario otorga una calificación de 1 a 5 a la obra de arte |
|                        | 5. El usuario publica su calificación. |
|                        | 6. En el detalle de la obra se actualiza la calificación general de la obra, teniendo en cuenta la calificación otorgada por el cliente. |
|Postcondición:| La calificación general de la obra se obtiene del siguiente calculo: Promedio de las calificaciones recibidas por parte de los clientes |
|Caminos de excepción: | Si la obra de arte no tiene calificaciones, no se mostrará ninguna calificación general |