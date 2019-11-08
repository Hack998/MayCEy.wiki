# MayCEy

## Requisitos
### Sistema Operativo: Linux
### SWI-Prolog 7.7.20 o mayor

## Instrucciones de inicio
Se tiene que consultar los tres archivos:
* MayCEy
* DataBase
* sentenceRecognition

En ese orden especifico para evitar errores.

## Instrucciones de uso
Para iniciar MayCEy, se tiene que escribir
`conectar.`.
Una vez iniciada se debe escribir
`"hola".` _Para iniciar solicitud_ o
`"mayday".` _Para iniciar emergencia_.

### Sección de solicitud
En esta sección hay dos posibles acciones:
* aterrizar, un ejemplo `"Solicito aterrizar".`
* despegar, un ejemplo `"Solicito despegar".`

A partir de que se a elegido alguna de estas dos acciones las dos se van siguientes preguntas se van a comportar de la misma forma en los dos casos, en orden seria:
* Matricula, posible respuesta `"Mi matricula es tango".`
* Tipo de aeronave, posible respuesta `"Soy un cessna".`
* Dirección, posible respuesta `"Mi direccion es EsteOeste".`

Al responder todas las preguntas de manera satisfactoria se presentara la pista asignada y a la hora que tiene que llegar. Para terminar la sección se escribe `"gracias".`(por ejemplo).

### Sección de emergencia
En esta sección lo primero que se pregunta es la emergencia que posee, un ejemplo de respuesta seria `"perdida de Motor".`.

Después se seguirá con las preguntas habituales:
* Matricula, posible respuesta `"Mi matricula es delta".`
* Tipo de aeronave, posible respuesta `Soy un boeing717.`
* Dirección, posible respuesta `"Mi direccion es NorteSur".`

Al igual que la sección de solicitud, se presentara la pista asignada y la hora, mas un añadido que es la acción a tomar según la emergencia que se definió. Para terminar la sección se escribe `"gracias".`(por ejemplo).

## Consideraciones Finales
* Cada ves que se llama a `conectar.`, se liberan todas las pista, haciendo entender que a pasado el suficiente tiempo como para que los aviones hagan las acciones programadas.
* Las pistas solo se asignan durante "5 minutos".
* Para terminar la conexión con MayCEy se debe escribir `"cambio".`, al momento inicio de una nueva conversación.