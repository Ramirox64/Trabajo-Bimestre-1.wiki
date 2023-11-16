Descripción:
Uno de los métodos de integración numérica se denomina como Simpson 1/3. Ese
método estable lo siguiente:

![image](https://github.com/Ramirox64/Trabajo-Bimestre-1/assets/50385725/e5d7c420-060d-42a7-9b3c-46673f0bca65)

En donde:

![image](https://github.com/Ramirox64/Trabajo-Bimestre-1/assets/50385725/aaa95ffa-8963-452d-ae9b-09960afb33ca)

Un ejemplo de aproximación es el siguiente:

![image](https://github.com/Ramirox64/Trabajo-Bimestre-1/assets/50385725/a21cce62-93f1-45ef-930a-dd6ac2f5907f)

Utilizando los conceptos expuestos anteriormente debe:

**1. Crear una función con nombre (integración) que use el método de Simpson para**
**calcular el valor aproximado de cualquier función f(x).**


def integrar(f:Double => Double, a:Double, b:Double):Double = {

    val x = (a+b)/2

    (b - a)*(f(a) + (4 * f(x) ) + f(b) )/6
}

**1. El tipo de dato que devolverá la función integración**

La función devolverá una función de tipo Double que devuelve un Double

**2. ¿Cuáles son los parámetros que recibe la función?**

Recibe 3 parámetros:

-Una función f que toma un valor x y devolverá la función que quiera integrar.

-Un valor "a" que representa el limite inferior de la integral.

-Un valor "b" que representan el limite superior de la integral.

**2. Aproxima el valor de las siguientes integrales definidas usando la función**
**integracion creada en el paso 1.**

![image](https://github.com/Ramirox64/Trabajo-Bimestre-1/assets/50385725/456856ed-7328-46d2-8d6a-ba68b61dc48d)

val funcion1 = (x : Double) => (-x * x)+(8 * x)-12


val funcion2 = (x : Double) => 3 * (x * x)


val funcion3 = (x : Double) => x + (2 * x*(math.pow(x,2)))  - (math.pow(x,3)) + 5 * (math.pow(x,4))


val funcion4 = (x : Double) => ((2 * x) + 1) / (math.pow(x,2) + x)


val funcion5 = (x : Double) => math.exp(x)


val funcion6 = (x: Double) => 1 / math.sqrt(x-1)


val funcion7 = (x : Double) => 1 / (1 + math.pow(x,2))



Calcula el error que se presenta en cada aproximación. El error es igual al valor
absoluto de la resta entre el valor esperado y el valor obtenido, así:

![image](https://github.com/Ramirox64/Trabajo-Bimestre-1/assets/50385725/a68b20c3-9029-4993-9484-851044f36881)


val valorAbsoluto = (valorEsperado : Double, valorObtenido : Double) => valorEsperado - math.abs(valorObtenido)


Para calcular el error, debes elaborar una función que haga el cálculo respectivo.

//1

integrar(funcion1,5,3)

valorAbsoluto(7.33,integrar(funcion1,5,3))

//2

integrar(funcion2,2,0)

valorAbsoluto(8,integrar(funcion2,2,0))

//3

integrar(funcion3,1,-1)

valorAbsoluto(3.333,integrar(funcion3,1,-1))

//4

integrar(funcion4,2,1)

valorAbsoluto(1.09861,integrar(funcion4,2,1))

//5

integrar(funcion5,1,0)

valorAbsoluto(1.71828,integrar(funcion5,1,0))

//6

integrar(funcion6,3,2)

valorAbsoluto(0.8228427,integrar(funcion6,3,2))

//7

integrar(funcion7,1,0)

valorAbsoluto(0.785398,integrar(funcion7,1,0))

Resultado


![image](https://github.com/Ramirox64/Trabajo-Bimestre-1/assets/50385725/0135c929-add6-480f-9260-7fe8e989baab)






