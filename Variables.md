# ¿Cuáles son las diferencias entre const, let y var?

Los diferentes tipos de declaración de variables en JS, vale comencemos por recordar que es y que hace una variable, cuál es su posible utilidad para un desarrollador, pensemos como desarrolladores, ¿qué podría hacer con variables en JavaScript?, de los tipos de variables que vemos, ¿cuál es la diferencia entre ellos?

Creo que lo mejor que podemos hacer con esta pregunta es recordar casi lo básico de JavaScript, como de cualquier lenguaje, teniendo claro que tanto const, let y var son tipos de declaración de variables que podemos utilizar en JavaScript, lo primero sería recordar que es una variable y para qué sirve, si partimos de esta premisa lo mejor es lo dicho lo básico.

JavaScript es un lenguaje, enfocado a la programación orientada a objetos, es un lenguaje case-sensitive, lo que nos dice que distingue entre mayúsculas y minúsculas y que utiliza el conjunto de caracteres Unicode. Algún dato más importante sería conocer los tipos de datos que maneja JavaScript, pero no hace mucho ya lo tocamos me imagino que lo tenemos presentes, number, string, object, null, undefined, creo que están todos, aunque ahí alguno nuevo como symbols, que está en la parrilla de ser devorado por mi agenda formativa, un apunte, para toda evolución, considero muy importante a título personal llevar una agenda, memoria de el antes y el después, ver tu evolución genera endorfinas o por lo menos a mí. Bueno que me voy, tenemos recordados todos estos conceptos. Vale uno más y nos posicionamos, las instrucciones en JavaScript se denominan declaraciones.

Buen repaso, ¿no?, entonces por situarnos, vamos a realizar un test de las opciones y funcionamiento que cada uno de estos tres tipos de declaración de variable nos proporciona, realizando declaraciones de las mismas y analizando su uso y sobre todo el entorno en el que funcionan, recalco el entorno por ser una de sus mayores diferencias y a su vez uno de los mayores mareos a la hora de profundizar en ellas. Empezamos por const si os parece.

#### Const variable

Entonces, por aclararnos, hay tres tipos de declaraciones de variables, o sea tres tipos de variables, pero solo dos formas de declarar las variables, según su ámbito o contexto de acción, como os comente, su entorno de funcionamiento es clave a la hora de ver las diferencias. Por lo tanto, const, según definición del siguiente enlace:

- <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Grammar_and_types>

> Las variables constantes presentan un ámbito de bloque (block scope) tal y como lo hacen las variables definidas usando la instrucción let, con la particularidad de que el valor de una constante no puede cambiarse a través de la reasignación. Las constantes no se pueden redeclarar.

```javascript
const numbertest = 7;
console.log(numbertest);
```

