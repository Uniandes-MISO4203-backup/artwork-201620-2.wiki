# Matriz de requerimientos 

|Req |Estado | Dueño |Revisado por| Comentarios | Fecha|
|---|----|---|---|----|---|
|R001 Login|Implementado||Carlos Felipe Agudelo|Los mensajes de error mostrados al usuario son por defecto de StormPath, y se acumulan el número de veces que se cometa el error|21/08/2016|
|R002 Create an account|Implementado| |Carlos Felipe Agudelo|El mensaje de error aparece antes de intentar la creación de la cuenta. La asignación de permisos en StormPath es incorrecta|21/08/2016|
|R003 View artist profile|Implementado ||Carlos Felipe Agudelo| |21/08/2016|
|R004 Edit artist profile|Implementado || Adriana Marcela Osorio | |23/08/2016
|R005 Create artwork|Implementado| | Adriana Marcela Osorio | No se realiza la validación del rol del usuario, que debe ser Artistas, para que pueda crear una obra de arte. Al menos no se encuentra definido en el CU |19/08/2016
|R006 Edit artwork|Implementado || Adriana Marcela Osorio | |23/08/016
|R007 Delete artwork|Implementado || Luis Florez | | 04/09/2016
|R008 View detail artwork|Implementado || Luis Florez | |04/09/2016
|R009 Create category|Implementado| | Luis Florez | |04/09/2016
|R010 Delete category|Implementado || Juan Beltran | No valida si la categoria es padre de otra al borrar, genera error 500 al intentar borrar una categoria que es padre de otra |27/08/2016|
|R011 View detailcategory|Implementado || Juan Beltran | El rotulo de la categoria padre aparece sin espacio entre las dos palabras "ParentCategory" |27/08/2016|
|R012 Edit category|Implementado || Juan Beltran | No es posible eliminar el padre de una categoria. Permite seleccionase a si misma como su padre |27/08/2016|
|R013 Add items to wishList|Implementado |  || |
|R014 Delete items to wishList|Implementado | | | |
|R015 Get wishList|Implementado ||  | |
|R016 Search artist|Implementado|Carlos Felipe Agudelo||Ciclo 1|25/08/2016|
|R017 Add nationality to artist|Implementado|Adriana Marcela Osorio F.||Ciclo 1|24/08/2016|
|R018 Add age to Client|Implementado|Luis Florez||Ciclo 1|26/08/2016|
|R019 Add Credit Cards to Client|Implementado|Juan Beltran||Ciclo 2|27/08/2016|
|R021 Send messages to administrators|Implementado|Juan Beltran||Ciclo 2|27/08/2016|
|R022 Post a comment|Implementado|Carlos Felipe Agudelo||Ciclo 2|03/09/2016|
|R023 Qualify Artwork|Implementado|Adriana Marcela Osorio F.||Ciclo 2|03/09/2016|
|R024 Add like to Artist|Implementado|Luis Florez||Ciclo 2|04/09/2016|
|R025 Banner y Footer|Implementado|Adriana Marcela Osorio F.|Adriana Marcela Osorio F|Ciclo 3|08/10/2016|
|R026: Ver obras de arte como visitante|Implementado|Juan Beltran|Adriana Marcela Osorio F|Ciclo 3|08/10/2016|
|R027: Comentar y calificar obra de arte|Implementado|Luis Florez|Adriana Marcela Osorio F|Ciclo 3|08/10/2016|
|R028: Mejorar interfaz de usuario|Implementado|Carlos Felipe Agudelo|Adriana Marcela Osorio F|Ciclo 3|08/10/2016|
|R029: Ver obras por categoria o artista|Implementado|Luis Florez|Adriana Marcela Osorio F|Ciclo 3|08/10/2016|
|R030: Lista de deseos|Implementado|Carlos Felipe Agudelo|Adriana Marcela Osorio F|Ciclo 3|08/10/2016|
|R031: Administrar perfil del usuario|Implementado|Adriana Marcela Osorio F.|Adriana Marcela Osorio F|Ciclo 3|08/10/2016|
|R032: Crear datos iniciales de prueba (mockaro) |Implementado|Juan Beltran|Adriana Marcela Osorio F|Ciclo 3|08/10/2016|
|R033: Artista, registrar obras |En desarrollo|Adriana Marcela Osorio F.||Ciclo 4|--/11/2016|
|R034: Ver detalle de obra |Sin implementar|Carlos Felipe Agudelo||Ciclo 4|--/11/2016|
|R035: Carrito de compras, agregar obras |Implementado|Juan Beltran||Ciclo 4|--/11/2016|
|R036: Comprar obras de arte |Sin implementar|Sin implementar|Juan Beltran|Ciclo 4|--/11/2016|
|R037: Editar Trayectoria del Artista |Sin implementar|||Ciclo 4|--/11/2016|
|R038: Ver nuevas adquisiciones |Sin implementar|Luis Florez||Ciclo 4|--/11/2016|