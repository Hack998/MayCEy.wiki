# Hechos 
Los hechos en este proyecto fueron implementados como tablas, las cuales siguen un formato específico según la necesidad de su uso, estas se exponen una a una a continuación.

## Tabla Aeronaves
El formato escogido para el manejo de las aeronaves fue el siguiente: aeronave(tipo, naves). En este caso el tipo hace referencia a la clasficiación de la nave según su envergadura, ya sea pequeña, mediana o grande, mientras que naves corresponde a una lista que contiene todas las naves de la envergadura respectiva. Se escogió implementar la tabla de esta manera a causa del incremento en eficiencia que represantaba, ya que con este método se evitaba tener que definir una a una la aeronave con su respectivo tipo.

## Tabla Pistas
En el caso de las pistas, la tabla sigue el formato que se muestra: pista(numero, largo, tipoNaves, direcciones, disponibilidad, horaAsig, Placa), donde numero hace referencia al numero de pista correspondiente, largo indica la longitud de la pista en kilometros, tipoNave es una lista con las envergaduras permitidas en la pista, direccion contiene una lista con las direcciones de aterrizaje o despegue aceptadas en la pista, disponibilidad indica si la pista esta disponible o si se encuentra ocupada por una nave especifica, horaAsig corresponde a la hora en la que se asigno la pista en caso de estar ocupada y la placa contiene el número de matrícula de la Nave que la ocupa en caso de ser así.

Se utilizaron listas tanto para el tipo de Naves como para las direcciones, debido a que algunas pistas podían recibir naves de distintas envergaduras y distintas direcciones, y resultaba más eficiente que definirlas una por una.

## Tabla Emergencias
La tabla de emergencias fue definida junto con su atención respectiva de la siguiente forma: respuestaE(emergencia, respuesta). Se realizó de esta forma con el propósito de reducir la cantidad de código y hacer el programa más eficiente. De esta forma, para una emergencia dada, se obtendrá de inmediato la respuesta necesaria.

## Tabla Condiciones de Vuelo
Por último, la tabla para las condiciones de vuelo posee la siguiente estructura: condicion(cond, valor), donde cond corresponde a la condición de vuelo, ya sea viento, velocidad, peso o distancia, mientras que el valor, como su nombre lo indica hace referencia al valor respectivo de cada condición.

# Reglas
En cuanto reglas se estableció lo siguiente:

## Miembro
Esta regla se encarga de verificar si un elemento dado se encuentra dentro de una lista, de igual manera, dada. La regla posee la estructura miembro(elemento, lista). Retorna un valor de true si lo encuentra y false en caso contrario.

## TipoNave


## Asignar Pista

## LiberarPista

## LiberarTodo

## ObtHora

## HoraActual

## Validar Hora