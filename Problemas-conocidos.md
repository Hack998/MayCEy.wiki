## Posible "caídas"
A pesar de que se espera que el programa no se "caiga", si se cumplen algunas condiciones se puede "caer", estas serian:
* Al momento en que el usuario tiene que escribir alguna oración, si el escribe `.` hará que el `read(X)` genere error
* En algunos `read(X)` específicos si se ingresa informa errónea, hará que la conversación se "caiga", lo cual genera que se reinicie la conversación sin "matar" el programa.