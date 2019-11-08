## Tratamiento de cortes en la interfaz
Cuando se combino la interfaz con el DCG, apareció una duda la cual seria:
* ¿Que pasa cuando lo que escribió el usuario no es una oración?

Lo normal seria que tirar false pero si hace esto comenzaría a hacer false las demás reglas, lo cual llevaría a que el programa se "caiga". Entonces se opto por tirar un `"-1"` en caso de fallo esto se pasara a una verificación de existencia y después le sigue un corte `!`, entonces en el momento que la verificación falle por corte va tirar a la siguiente regla que pueda cumplir lo pedido.