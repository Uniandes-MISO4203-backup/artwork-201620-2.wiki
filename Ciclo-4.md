## Objetivos y Métricas
### Objetivo 1: 
Al finalizar el ciclo 4, se espera disminuir la deuda técnica de la aplicación en un 10% para que la aplicación resulte sostenible.
> Qué significa sostenible? Por qué el 10%

### Métrica 1: 
Disminución de deuda técnica=(1-Deuda técnica actual/Deuda técnica al final del ciclo)*100

### Objetivo 2: 
Al finalizar el ciclo 4, se espera aumentar el cubrimiento de pruebas de la aplicación en un 5%, para que de esta forma la integración continua se facilite en la aplicación.

> Por qué Aumentar el cubrimiento mejora la integración continua? Por qué el 5% Cuántas pruebas? cuánto código nuevo? 

### Métrica 2: 
Diferencia en cubrimiento de pruebas=(1-Cubrimiento de pruebas actual/Cubrimiento de pruebas al final del ciclo)*100

### Objetivo 3: 
Al finalizar el ciclo 4, se espera que la aplicación reciba en promedio una apreciación favorable por usuarios sobre su estética.

> usabilidad y no estética

### Métrica 3:
Promedio de aprobación de la apariencia de la aplicación en una encuesta simple de 1 a 5 
> Promedio superior a 4.5 ?

## Identificación de Riesgos y Estrategias de Mitigación

### Riesgo 1:
Si los integrantes del equipo no tienen una definición clara del alcance de los requerimientos asignados, entonces se crearan funcionalidades incompletas, que no cumplen con las expectativas del cliente.<br>
#### Mitigación:
* Se deberá realizar una reunión con los integrantes del equipo en donde se discutan los requerimientos a realizar en el ciclo.
* Cada integrante del equipo deberá documentar los requerimientos asignados en la wiki, en donde se incluya el caso de uso detallado, que permita identificar el alcance del requerimiento.
* El líder de desarrollo del equipo revisará la documentación generada por cada integrante y validará si los alcances definidos en los Casos de Uso cumplen con la necesidad del cliente, en caso contrario solicitará las respectivas correcciones.
<br>

### Riesgo 2:
Si en el desarrollo de un requerimiento se encuentran dependencias con otros requerimientos asignados a otros miembros del equipo, se generaran retrasos en el desarrollo del requerimiento y los entregables del ciclo.<br>
#### Mitigación:
* Establecer una política de empezar a trabajar requerimientos en entregas parciales por capas de la arquitectura.
* Al inicio del ciclo se establecen los Hitos o entregas correspondientes a cada semana. 
<br>

### Riesgo 3:
Si el equipo no realiza una estimación de tiempo/esfuerzo adecuada de los requerimientos entonces se podrían generar sobre esfuerzos por parte de los integrantes del equipo e incumplimiento en los entregables del ciclo.<br>
#### Mitigación:
* Como el equipo ya tiene un conocimiento previo de las capacidades de cada uno de sus integrantes, se realizará una reunión en la que se definirá la estimación de tiempo de cada uno de los requerimientos a juicio de expertos, en la que participen todos los integrantes del equipo y los tiempos se determinen de acuerdo a un consenso. El líder de planeación generará las tareas de cada uno de los requerimientos según los tiempos definidos y realizará seguimiento a sus compañeros para validar que lo estimado esté acorde con el esfuerzo invertido.
* Para establecer el tamaño o dimensión de los requerimientos a implementar se utilizará el mecanismo o métrica de Puntos Funcionales, se tendrá en cuenta la experiencia en los ciclos anteriores para obtener una estadística de dimensión Vs tiempo de implementación para obtener la velocidad del equipo.
<br>

### Riesgo 4:
Si los integrantes del equipo no realizan la construcción de los requerimientos con código de alta calidad entonces se aumentará la deuda técnica del proyecto y se tendría que invertir tiempo en el siguiente ciclo para su corrección.<br>
#### Mitigación:
* Cada uno de los integrantes como parte de sus compromisos debe verificar en Sonar, que el código realizado no genere issues y por lo tanto aumento en la deuda técnica.

* Cada integrante del equipo tiene la responsabilidad de realizar las pruebas unitarias del codifico desarrollado.

* El líder de calidad estará pendiente del tablero de Sonar y en caso de evidenciar aumento en la deuda técnica y/o en la cobertura de las pruebas deberá realizar los correctivos necesarios para eliminar las issues generadas.

* El líder de calidad estará en capacidad de solicitar al integrante del equipo la mejora en la calidad del código implementado, con el fin de corregir las issues generadas o aumentar la cobertura de pruebas del código.

* Se planeará la ejecución de revisiones de pares en la implementación de los requerimientos.

## Estimación con Puntos de Función
[Ver Calculo de Puntos de función del Ciclo 4](Calculo Puntos Función Ciclo 4)

## Requerimientos Ciclo 4
[Ver Requerimientos Ciclo 4](Requerimientos Ciclo 4)

## Medición Costo de Calidad

#### Costo de Conformidad

* Costo de prevención: Corresponde al costo incurrido en promover la calidad del proyecto. Se medirá determinando el tiempo requerido para completar las actividades relacionadas con la construcción de las pruebas de unidad y de servicios, adicionalmente el tiempo incurrido en diseño relacionado con manejo de estándares o definición de decisiones de arquitectura se incluirán acá.

* Costo de detección: Corresponde al costo del proceso de pruebas de la aplicación. Este costo estará determinado por el tiempo requerido en realizar las pruebas funcionales de los requerimientos desarrollados, adicionalmente el tiempo que toma la revisión de pares en la implementación de requerimientos.

#### Costo de No-Conformidad

* Costo de fallas internas: Corresponde al costo de corrección de fallas antes de liberar la versión. El costo se determinará tomando el tiempo adicional no contemplado en la planeación requerido para solucionar los errores encontrados en la revisión final de los requerimientos durante la integración del entregable final. También se tendrán en cuenta los tempos requeridos para solucionar los problemas de calidad reportados por la herramienta de Sonar.

* Costo de fallas externas: Corresponde al costo de corrección de errores después de haber liberado la versión. Se medirá tomando el tiempo adicional requerido para corregir los errores encontrados por el usuario final

## Presentación entrega final de ciclo

## Conclusiones Ciclo4

