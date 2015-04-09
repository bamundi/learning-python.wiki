¿Qué ejercicios he realizado hasta el momento en Python?

Por su puesto y como todo buen curso de programación, lo primero en ser visto fue el famoso **“Hola mundo” **el cual se ve así.

`nombre = raw_input ("Hola bienvenido a nuestra plataforma, escribe tu nombre: ")
print "Que feo tu nombre " + nombre + " jajajaja"`

**Lo que más me ha gustado es la sintaxis de Python**, como pueden ver no es necesario anteponer var al declarar la variable nombre ni tampoco indicar si es un entero, cadena de texto, etc.

Luego de este primer ejercicio el curso ha seguido con algunos programas para identificar un número mayor o menor que otro. Además, de **desarrollar una tabla de multiplicar que va de la siguiente forma:**

`numero = int(raw_input("Dame un numero: "))
for x in xrange(1,10):
print str(x)+ " * " + str(numero) + " = " + str(x * numero)`

El código consiste en realizar la petición al usuario de un número y luego con un ciclo for recorrer un rango definido previamente. Esto nos dará como resultado la impresión de dicho número multiplicado desde el 1 al 10 en este caso.