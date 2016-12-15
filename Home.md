#  `CURSO DE LOGICA & ELECTRONICA DIGITAL`

Estos días que estamos trabajando en popularizar el conocimiento de las FPGA para crear nuestros propios chips (similar a como realizamos nuestras propias piezas con las impresoras 3D) necesitamos conocer un poco de la base teórico matemática que sustenta este proyecto.
Vamos a desarrollar aquí una intro sencilla que nos de idea de como funciona el sistema binario y la electrónica asociada... que como sabemos es la base de los sistemas digitales y ordenadores.

Temas:

* Descripción del sistema de simulación basado en Icestudio usando puertas lógicas básicas.
* Sistema binario. Aritmética binaria
* Algebra de Boole.
* ...





***
### ENTORNO ICESTUDIO.  Puerta AND

En el git podeis encontrar el fichero para ICEstudio y el testbech para testear. Aquí os dejo la imagen de la simulación.

Proyecto en IceStudio y simulacion en GTKwave [gitHub](https://github.com/jjviton/CursoLogica/tree/master/AND)

Toda la informacion sobre Icestudio y Apio, la encontrais en los tutoriales: [FPGAwars](http://fpgawars.github.io/)

![](https://github.com/jjviton/CursoLogica/blob/master/Imagenes/and.jpg)
***

### SISTEMA BINARIO (Todo son ceros y unos)
En contraposición a los sistemas analógico en los que una variable puede tomar muchos valores distintos, en los sistemas digitales una variable solo puede tomar los valores 0 o 1. 
Haciendo un poco de historia y de manera reducida, tenemos por un lado el desarrollo de los semiconductores, con su capacidad de integración y reducción, -y en concreto el transistor que nos permite almacenar dos estados abierto/cortado (fuera parte de su capacidad de ampliación)- y por otro lado las matemáticas del sistema binario. Sobre estos dos pilares han evolucionado los sistemas digitales, consiguiendo cada vez mayor capacidad de cálculo y computación... para llevarnos a la situación actual, donde el mundo digital lo domina todo. Todo: las comunicaciones por Internet, por teléfono, los ordenadores y consolas de juegos, los coches autónomos y los robot... todos tienen en su  base de funcionamiento el Sistema Binario. Como conexión al tema que nos ocupa, las FPGAS, decir que también tienen su base de funcionamiento en 0 y 1. Iremos descubriendo en este wiki un poquito de esta 'magia' como convertir ceros y unos en Sistemas inteligentes.
 



***

### ALGEBRA DE BOOLE (Las matemáticas sustentan todo)
Ahora que sabemos que trabajamos con dos niveles lógicos (o de tensión 5volt/0volt ; on/off), necesitábamos herramientas para hacer cálculos y empezar a diseñar sistemas inteligentes. Necesitabamos modelizar el mundo físico y las matemáticas nos ofrecen estas herramientas, [sistema binario](https://es.wikipedia.org/wiki/Sistema_binario), este sistema representa los números como ceros y unos. Nace así el procesamiento digital. Luego tenemos la aritmética binaria que nos define como operar con los números binarios y el [Algebra de Boole](http://www.uhu.es/rafael.lopezahumada/descargas/tema3_fund_0405.pdf) que nos permite trabajar con números y variables, para solucionar problemas[doc](http://diec.unizar.es/~tpollan/libro/Apuntes/dig01.pdf).
Dejémonos de teoría y a probar la FPGA, vamos a comprobar la veracidad de los teoremas del álgebra de Boole.

Las operaciones básicas del Algebra de Boole son tres: suma//OR//unión, producto//AND//intersección y negación.

###  **1.- Suma.OR.Unión**

![](https://github.com/jjviton/CursoLogica/blob/master/Imagenes/or_tabla.png)

_**Proyecto en ICEStudio y simulación gtkwave:**_ [iceStudio](https://github.com/jjviton/CursoLogica/tree/master/OR)

![](https://github.com/jjviton/CursoLogica/blob/master/Imagenes/or_ice.png)
![](https://github.com/jjviton/CursoLogica/blob/master/Imagenes/or.png)



***


###  **2.- Producto.AND.Intersección**

![](https://github.com/jjviton/CursoLogica/blob/master/Imagenes/and_tabla.png)

_**Proyecto en ICEStudio y simulación gtkwave:**_ [iceStudio](https://github.com/jjviton/CursoLogica/tree/master/AND)

![](https://github.com/jjviton/CursoLogica/blob/master/Imagenes/and_ice.png)
![](https://github.com/jjviton/CursoLogica/blob/master/Imagenes/and.jpg)



***

###  **3.- Negación.NOT.**

![](https://github.com/jjviton/CursoLogica/blob/master/Imagenes/not_tabla.png)

_**Proyecto en ICEStudio y simulación gtkwave:**_ [iceStudio](https://github.com/jjviton/CursoLogica/tree/master/NOT)

![](https://github.com/jjviton/CursoLogica/blob/master/Imagenes/not_ice.png)
![](https://github.com/jjviton/CursoLogica/blob/master/Imagenes/not.png)

***





***

### PROPIEDADES DEL ALGEBRA DE BOOLE 
  Vamos a demostrar las propiedades Conmutativa, Distributiva y Asociativa.[slide](http://es.slideshare.net/edgar19121/algebra-de-boole-y-simplificacion-logica)





**1.- ASOCIATIVA DE LA SUMA  ------------------------------------------------------**

![](https://github.com/jjviton/CursoLogica/blob/master/Imagenes/leyes_ice.png)

_**Proyecto en ICEStudio y simulación gtkwave:**_ [iceStudio](https://github.com/jjviton/CursoLogica/tree/master/Leyes)

![](https://github.com/jjviton/CursoLogica/blob/master/Imagenes/leyes.png)





**2.- DISTRIBUTIVA ----------------------------------------------------------------**

![](https://github.com/jjviton/CursoLogica/blob/master/Imagenes/leyes_ice.png)

_**Proyecto en ICEStudio y simulación gtkwave:**_ [iceStudio](https://github.com/jjviton/CursoLogica/tree/master/Leyes)

![](https://github.com/jjviton/CursoLogica/blob/master/Imagenes/leyes.png)






**3.- LEYES DE MORGAN ----------------------------------------------------------------**

Las leyes de Morgan son dos:

**`primera: (A+B)! = A! * B!`**

**`segunda: (A*B)! = A! + B!`**

![](https://github.com/jjviton/CursoLogica/blob/master/Imagenes/leyes_morgan_ice.png)

_**Proyecto en ICEStudio y simulación gtkwave:**_ [iceStudio](https://github.com/jjviton/CursoLogica/tree/master/LeyesMorgan)

![](https://github.com/jjviton/CursoLogica/blob/master/Imagenes/leyes_morgan.png)

**`segunda: (A*B)! = A! + B!`** 
![](https://github.com/jjviton/CursoLogica/blob/master/Imagenes/leyes_morgan2_ice.png)


***

***


### TABLA DE LA VERDAD (...)
Pasando a circuitos un poco más grandes y complejos, vamos a ver la tabla de la verdad. Estas tablas definen el comportamiento de un circuito nos dicen el valor que tomarán las salidas en función de las entradas. 
Podemos hacer el estudio de las tablas en dos sentidos, o bien tenemos un circuito de puertas lógica del que tenemos que encontrar su tabla, o bien de una tabla de funcionamiento encontrar el circuito de puertas.

*1.- Del circuito a las matemáticas*


![](https://github.com/jjviton/CursoLogica/blob/master/Imagenes/tabla01.jpg)

TABLA DE LA VERDAD DEL CIRCUITO

Con esta tabla calculamos el valor de la salida del circuito para todos los posibles valores que tomen las entradas. Por tener orden en las entradas y garantizar que cubrimos todas las posibilidades, codificamos en binario la secuencia de números 1, 2, 3, 4, 5, 6, 7.

Aquí os dejo la tabla y el circuito simulado, también el proyecto para la Icestudio.

| A  B  C  | out(F)
|----------|---
| 0  0  0  |  1
| 0  0  1  |  0
| 0  1  0  |  1
| 0  1  1  |  1
| 1  0  0  |  0
| 1  0  1  |  1
| 1  1  0  |  1
| 1  1  1  |  1



_**Proyecto en ICEStudio y simulación gtkwave:**_
[iceStudio](https://github.com/jjviton/CursoLogica/tree/master/tablaVerdad_I)
![](https://github.com/jjviton/CursoLogica/blob/master/Imagenes/tablaVerdad_I.png)

![](https://github.com/jjviton/CursoLogica/blob/master/Imagenes/verdad_I_simu.png)





*2.- De las especificaciones al circuito*

En otras ocasiones tenemos que hacer el circuito digital que se ajuste a los requisitos de un proyecto, tendremos entonces que identificar entradas y para todos sus estados colocar el valor de la salida... con esta información calcularemos el circuito digital que tendremos que montar.

**Ejemplo: SISTEMA DE VOTACION** 

Sistema de votación automático para consejo de Administración. 
En un consejo de administración de una empresa, los votos de los consejeros son tan valiosos como porcentajes de acciones tiene de la empresa cada consejero. Solo salen aprobadas las propuestas que superan el 50% de los apoyos durante la votación, fabricaremos un sistema con tres pulsadores (uno para cada votante) y una luz que anuncia la aprobación de la propuesta.

![](https://github.com/jjviton/CursoLogica/blob/master/Imagenes/votacion3.png)


La tabla de la verdad del cto de electrónica digital, muestra que la salida solo se pone a valor '1' si la suma de porcentaje de los socios que votan a favor sobrepasa el 50%.

![](https://github.com/jjviton/CursoLogica/blob/master/Imagenes/votaciontabla.png)


Ahora con esta tabla de la verdad y la teoría que hemos aprendido pasamos a calcular los circuitos combinacionales/digitales que representan esa tabla. 
Existen dos versiones del cto hardware basado en puertas lógicas que cumplen con esta tabla de la verdad, que se llaman **formas canónigas**.

1.- Primera forma canóniga. Suma de productos, AKA __minterms__. Tomamos de la tabla las filas que dan salida TRUE (1) y representamos el valor de las señales de entrada para dicha salida. Sumando todas las filas que dan resultado TRUE (1)  tendremos la implementación del circuito. 
Para cada combinación que da resultado positivo, ordenamos todas las entradas multiplicandolas. Invirtiendo las que tiene valor cero y dejando sin invertir las que toman valor uno para conseguir la salida deseada, esto se ve mejor analizando el ejemplo) 

S= s4 + s5 + s6 + s7

S = (A * B! * C!)+(A * B! * C)+(A * B * C!)+(A * B * C)





2.- Segunda forma canóniga. productos de sumas, AKA __maxterms__.Tomamos de la tabla las filas que dan salida FALSE (0) y representamos el valor de las señales de entrada para dicha salida. Multiplicando todas las filas que dan resultado (0)  tendremos la implementación del circuito. 
Para cada combinación que da resultado cero, ordenamos todas las entradas sumandoles. Invirtiendo las que tiene valor uno y dejando sin invertir las que toman valor cero. 


... tomamos de la tabla las filas que dan salida FALSE (0), negamos las variables qeu estan a CERO en la fila y representamos el valor de las señales de entrada para dicha salida. 

Multiplicamos todas las filas que dan resultado FALSE (0)TRUE. Negamos las variables que están a UNO en la fila y tenemos la descripción del cto del circuito.

S= S0 * S1 * S2 * S3

S = (A + B + C)*(A + B + C!)*(A + B! + C)*(A + B! + C!)


Primera forma canóniga en ICESTUDIO [project](https://github.com/jjviton/CursoLogica/tree/master/minterm)
Este ejercicio no lo voy a simular, acabo de recibir mi placa iCE alhambra y lo pruebo en real.

![](https://github.com/jjviton/CursoLogica/blob/master/Imagenes/votacion_ice.png)











***

***

Con esto terminamos esta primera parte del curso de electrónica Digital.
en próximas entregas, analizaremos:


Simplificación de tablas de la verdad por método de Karnau
Implementación de circuitos con solo puertas NAND or puertas NOR
Ctos secuenciales





                                        jjviton 2016
***

***
