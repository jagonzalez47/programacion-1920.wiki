## Operadores lógicos

Estos son los distintos tipos de operadores con los que puede trabajar con valores booleanos, los llamados operadores lógicos o condicionales:

### Operador and

El operador and evalúa si el valor del lado izquierdo y el lado derecho se cumple.

>>> True and False
False

### Operador or

El operador or evalúa si el valor de lado izquierdo o el lado derecho se cumple.

>>> True or False
True

### Operador not

El operador not devuelve el valor opuesto la valor booleano.

>>> not True
False

Si la expresión es True el valor devuelto es False, de lo contrario si la expresión es False el valor devuelto es True.

>>> not False
True

### Ejemplos:

### Definir variables usadas en los siguientes ejemplos:

a, b = 10, 20

### Operador and

if (a and b):
   print "Las variables 'a' y 'b' son VERDADERO."
else:
   print "O bien la variable 'a' no es VERDADERO " + \
   "o la variable 'b' no es VERDADERO."

### Operador or

if (a or b):
   print "O bien la variable 'a' es VERDADERA " + \
   "o la variable 'b' es VERDADERA " + \
   "o ambas variables son VERDADERAS."
else:
   print "Ni la variable 'a' es VERDADERA ni " + \
   "la variable 'b' es VERDADERA."

### Operador not

if not(a and b):
   print "Ni la variable 'a' NO es VERDADERA " + \
   "o la variable 'b' NO es VERDADERA."
else:
   print "Las variables 'a' y 'b' son VERDADERAS."

## Operadores aritméticos

### Operador suma

El operador + suma los valores de tipo de datos numéricos.

>>> 3 + 2
5

### Operador resta

El operador - asigna un valor negativo a un tipo de datos numéricos.

>>> 4 - 7
-3

### Operador negación

El operador - asigna un valor negativo a un tipo de datos numéricos.

>>> -7
-7

### Operador multiplicación

El operador * multiplica los valores de tipo de datos numéricos.

>>> 2 * 6
12

### Operador exponente

El operador ** calcula el exponente entre valores de tipo de datos numéricos.

>>> 2 ** 6
64

### Operador división

El operador división el resultado que se devuelve es un número real.

>>> 3.5 / 2
1.75

### Operación división entera

El operador división entera el resultado que se devuelve es solo la parte entera.

>>> 3.5 // 22
1.0

Si quisiéramos obtener los decimales necesitaríamos que al menos uno de los operandos fuera un número real, bien indicando los decimales


r = 3.0 / 2

O bien utilizando la función float() para convertir a entero coma flotante o real:

r = float(3) / 2

### Operador modulo

El operador módulo no hace otra cosa que devolver el resto de la división entre los dos operandos. En el ejemplo, 7 / 2 sería 3, con 1 de resto, luego el módulo es 1.

>>> 7 % 2
1

### Operador precedencia

El orden de precedencia de ejecución de los operadores aritméticos es:

Exponente: **

Negación: -

Multiplicación, División, División entera, Módulo: *, /, //, %

Suma, Resta: +, -

Eso quiere decir que se debe usar así:

>>> 2**1/12
0.16666666666666666
>>>

Más igualmente usted puede omitir este orden de precedencia de ejecución de los operadores aritméticos usando paréntesis () anidados entre cada nivel calculo, por ejemplo

>>> 2**(1/12)
1.0594630943592953
>>>

### Ejemplos:

### Ejemplo de definir variables numéricas

a, b, c, d = 26, 11.3, 5, 3.5

### Ejemplo de operador aritmético Suma, Añade valores a cada lado del operador.

print a + b

### Ejemplo de operador aritmético Resta, Resta el operando de la derecha del operador del lado izquierdo.

print c - a

### Ejemplo de operador aritmético Multiplicación, Multiplica los valores de ambos lados del operador.

print d * c

### Ejemplo de operador aritmético Exponente, Realiza el cálculo exponencial (potencia) de los operadores.

print c ** 2

### Ejemplo de operador aritmético División.

print float(c) / a

### Ejemplo de operador aritmético División entera.

print 7 / 3

### Ejemplo de operador aritmético Cociente de una división, la división de operandos que el resultado es el cociente en el cual se eliminan los dígitos después del punto decimal.

print a // c

### Ejemplo de operador aritmético Módulo, el cual divide el operando de la izquierda por el operador del lado derecho y devuelve el resto.

print 7 % 3

## Operadores relacionales

Los valores booleanos son además el resultado de expresiones que utilizan operadores relacionales (comparaciones entre valores):

### Operador ==

El operador == evalua que los valores sean iguales para varios tipos de datos.

>>> 5 == 3
False
>>> 5 == 5
True
>>> "Plone" == 5
False
>>> "Plone" == "Plone"
True
>>> type("Plone") == str
True

### Operador !=

El operador != evalua si los valores son distintos.

>>> 5 != 3
True
>>> "Plone" != 5
True
>>> "Plone" != False
True

### Operador <

El operador < evalua si el valor del lado izquierdo es menor que el valor del lado derecho.

>>> 5 < 3
False

### Operador >

El operador > evalua si el valor del lado izquierdo es mayor que el valor del lado derecho.

>>> 5 > 3
True

### Operador <=

El operador <= evalua si el valor del lado izquierdo es menor o igual que el valor del lado derecho.

>>> 5 <= 3
False

### Operador >=

El operador >= evalua si el valor del lado izquierdo es mayor o igual que el valor del lado derecho.

>>> 5 >= 3
True

### Ejemplos:

### Ejemplo de definir variables numéricas

a, b, a1, b1, c1 = 5, 5, 7, 3, 3
cadena1, cadena2 = 'Hola', 'Adiós'
lista1, lista2 = [1, 'Lista Python', 23], [11, 'Lista Python', 23]

### Ejemplo de operador relacional Igual

c = a == b
print c

cadenas = cadena1 == cadena2
print cadenas

listas = lista1 == lista2
print listas

### Ejemplo de operador relacional Diferente

d = a1 != b
print d

cadena0 = cadena1 != cadena2
print cadena0

### Ejemplo de operador relacional Menor que

f = b1 < a1
print f

### Ejemplo de operador relacional Mayor que

e = a1 > b1
print e

### Ejemplo de operador relacional Menor o igual que

h = b1 <= c1
print h

### Ejemplo de operador relacional Mayor o igual que

g = b1 >= c1
print g



## Bibliografia:

https://n9.cl/c7goo

https://n9.cl/3106

https://n9.cl/5uxk










