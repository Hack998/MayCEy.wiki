# Hechos 
Los hechos en este proyecto fueron implementados como tablas, las cuales siguen un formato específico según la necesidad de su uso, estas se exponen una a una a continuación.

## Tabla Aeronaves
El formato escogido para el manejo de las aeronaves fue el siguiente: `aeronave(tipo, naves)`. En este caso el tipo hace referencia a la clasficiación de la nave según su envergadura, ya sea pequeña, mediana o grande, mientras que naves corresponde a una lista que contiene todas las naves de la envergadura respectiva. Se escogió implementar la tabla de esta manera a causa del incremento en eficiencia que represantaba, ya que con este método se evitaba tener que definir una a una la aeronave con su respectivo tipo.

## Tabla Pistas
En el caso de las pistas, la tabla sigue el formato que se muestra: `pista(numero, largo, tipoNaves, direcciones, disponibilidad, horaAsig, Placa)`, donde numero hace referencia al numero de pista correspondiente, largo indica la longitud de la pista en kilometros, tipoNave es una lista con las envergaduras permitidas en la pista, direccion contiene una lista con las direcciones de aterrizaje o despegue aceptadas en la pista, disponibilidad indica si la pista esta disponible o si se encuentra ocupada por una nave especifica, horaAsig corresponde a la hora en la que se asigno la pista en caso de estar ocupada y la placa contiene el número de matrícula de la Nave que la ocupa en caso de ser así. Es importante mencionar que esta tabla posee un atributo dinámico, es decir, será modificada durante la ejecucipon del programa a conveniencia.

Se utilizaron listas tanto para el tipo de Naves como para las direcciones, debido a que algunas pistas podían recibir naves de distintas envergaduras y distintas direcciones, y resultaba más eficiente que definirlas una por una.

## Tabla Emergencias
La tabla de emergencias fue definida junto con su atención respectiva de la siguiente forma: `respuestaE(emergencia, respuesta)`. Se realizó de esta forma con el propósito de reducir la cantidad de código y hacer el programa más eficiente. De esta forma, para una emergencia dada, se obtendrá de inmediato la respuesta necesaria.

## Tabla Condiciones de Vuelo
Por último, la tabla para las condiciones de vuelo posee la siguiente estructura: `condicion(cond, valor)`, donde cond corresponde a la condición de vuelo, ya sea viento, velocidad, peso o distancia, mientras que el valor, como su nombre lo indica hace referencia al valor respectivo de cada condición.

# Reglas
En cuanto reglas se estableció lo siguiente:

## Miembro
Esta regla se encarga de verificar si un elemento dado se encuentra dentro de una lista, de igual manera, dada. La regla posee la estructura `miembro(elemento, lista)`. Retorna un valor de true si lo encuentra y false en caso contrario.

## TipoNave
La regla del tipo de nave se encarga de verificar a que envergadura corresponde la nave que se pasa. La estructura de la regla es `tipoNave(TNave, Nave)`, su objetivo es pasar el primer parámetro como variable para que este sea el valor de retorno, es decir el tipo de la nave, y el segundo valor, el cual corresponde al nombre del avión, es dado por el usuario.

## Asignar Pista
La regla encargada de asignar pistas sigue dos formatos distintos, por un lado se encuentra: `asignarPista(Nave, Dir, Placa)`, la cual recibe el nombre de la nave que va a ocupar la pista, la dirección en la que se acerca, y la placa o matrícula de esta misma; esta primera implementación se ejecuta cuando la solicitud de la pista no recibe una hora de asignación. Por otro lado, se tiene el formato `asignarPista(Nave, HoraAsig, Dir, Placa)`, como se observa la diferencia radica en la presencia de la hora de asignación como parametro adicional, este se ejecuta cuando el usuario sí provee la hora en la que va a ocupar la pista específica.

## LiberarPista
Liberar pista, como regla, se encarga de eliminar del registro una pista que se encuentre como ocupada, reasignando los valores a su valor por defecto. De esta forma una nueva aeronave podrá disponer de ella con libertad. Su estructura es `liberarPista(Nave, HoraAsig, Dir, Placa)`, utilizando los mismos parametros de asignar, con el mismo objetivo. A partir de estos valores accede a la pista que se va a liberar y elimina su registro.

## LiberarTodo
La regla de liberar todo limpia por completo el registro de pistas y reasigna los valores por defecto de todas y cada una de ellas. Esta regla no recibe parámetros como tal pues no los requiere.

## ObtHora
La función de esta regla consiste en consultar la hora actual en la región donde se ubique el usuario, su estructura es `obtHora(H,M)`, donde H corresponde a la hora, y M a los minutos. El propósito de esta regla es que H y M sean variables que serán retornadas para manipularse a conveniencia.

## HoraActual
Hora actual es una regla encargada de tomar los valores que retorna `obtHora(H,M)` y convertirlos a formato militar para que puedan ser manipulados como enteros. Su formato es `horaActual(R)`, donde R corresponde al valor de retorno de la regla correspondiente a la hora transformada al formato militar.

## Validar Hora
Esta regla tiene como objetivo verificar la validez de la hora que devuelve `horaActual(R)` ya que al ser un valor entero puede tomar valores como 1163hrs, cuando debería ser 1203hrs, si ese es el caso de la hora recibida la regla se encarga de transformarla al formato correcto. La estructura corresponde a `validarHora(H, NH)`, donde H es la hora para validar y NH es la hora validada que se va a retornar.