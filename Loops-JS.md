# ¿Qué tipo de bucles hay en JS?

Hola, seguimos y resistimos y volvemos a seguir, persistimos, sin desistir. Tal cual funciona un bucle, sigue, sigue, sigue, y vuelve a seguir hasta finalizar su trabajo, piensa poco la verdad, pero se vuelve a ejecutar sin protestar, claro esta que sepamos de los que hablamos, le digamos lo que tiene que hacer y hasta donde tiene que hacerlo, por eso lo de piensa poco.

Bueno despues de esta pequeña presentación, aunque nos vemos con imagen nueva, este articulo lo vamos a preparar en otro medio de comunicación, nos pasamos a la wiki de github, la verdad que las primeras impresiones son espectaculares, vamos a disfrutar mucho me da en la nariz. Vale no me enrollo más pero quiero advertir a todos que cambiamos de campo no de jugadores, podemos cambiar de imagen de tecnologia, pero la base de este trabajo es el mismo, presentar una imagen personal de este lenguaje, Javascript. En este caso vamos a hablar de Loops o Bucles. Pieza fundamental de cualquier lenguaje de programación.

Nos ponemos un poco en situación y como siempre, por eso digo que no cambiamos de jugadores, busco el concepto que me pregunta, que debo conocer, el que debo interiorizar y por supuesto si este concepto me lleva a otro, a por el tambien.

Los bucles en definitiva, son mecanismos de repetición, valoremos cualquier articulo de nuestra vida cotidiana, un tenedor por ejemplo, el tenedor que tenemos para batir los huevos, lo ponemos en vertical, le ponemos un motorcito para que repita automaticamente algo que nosotros podiamos hacer manualmente, y lo convertimos en una maquina, una batidora. Repetir una acción lo convierte en una máquina, yo diria que si, esta máquina es fundamental que este en cualquier lenguaje, si ella habria acciones que no serian posibles, si podemos abrir uno, dos, tres, cuatro, cinco, .... archivos, y buscar en su interior, pero y si tenemos 35.656.842 archivos a abrir y revisar, ¿toda una vida?, si no tubieramos los bucles, nuestra vida seria claramente peor.

Espero que haya quedado clara la idea, nuestros loops, sean del tipo que sean, su objetivo es repetirse, y nosotros aprovechamos este funcionamiento para realizar tareas, claro esta, repetitivas. Sin más comencemos con los tipos de bucle que existen en javascript, hay que tener en cuenta que dentro del funcionamiento general siempre hay particularidades, y por supuesto cada lenguaje aprovecha sus loops de forma distinta, en el caso de javascript, tenemos una amplia variedad de estas piezas, estos motorcitos que siempre estan a punto para repetir. Un ejemplo muy visual.

```javascript
%%script Node

for( i=0 ; i<3 ; i++ ) {
    console.log( 'Hola, soy tú loop' );
}

// Hola, soy tú loop
// Hola, soy tú loop
// Hola, soy tú loop
```

Rápidamente, for es un loop básico desde hace muchos años, lo hemos declarado, dandole un contador i es igual a 0, le hemos dado una condición ha cumplir, ser menor al número 3, y le hemos dado vida, en cada iteración del bucle o loop, sumamos 1 a i.

Leemos toda la frase completa, i es igual a 0, mientras i no sea mayor a 3, cada iteración sumas 1 y en cada iteración entramos en el bloque de código y realiza lo que le hemos expresado, una salida por consola, unas operaciones, un trabajo especifico sobre un string, lo que le pidamos.

Anteriormente comente, no piensan mucho los bucles, no para nada, su faena es realizar iteraciones, toda la lógica de esa iteración recae sobre el desarrollador, y es en eso en lo que vamos a trabajar, los distintos tipos de bucles se deben a situaciones particulares de mejor uso, redución de la sintaxis, adaptación del loop al entorno donde opera, según sean nuestras necesidades podemos utilizar un motor u otro.

El trabajar con loop implica que tengamos algo claro mentalmente de que queremos hacer con nuestro bucle, que objetivo tiene, que es lo que esperamos, o al reves que es lo que no esperamos. Si esto esta algo nitido en nuestra cabeza podemos darle forma a la expresión inicial. En el ejemplo yo tenia claro que solo queria tener tres repeticiones, por lo tanto tenia que limitar las iteraciones desde 0 hasta 3, como hacerlo, pues tal como veis, inicializando una variable i en 0 y condicionando esa variable a que no supere el número tres, ya tengo mis tres repeticiones.

Por eso de tener un objetivo medianamente claro. Tengo que recalcar esta situación ya que un bucle igual que tiene su gran utilidad, tiene un gran peligro, los bucles infinitos son un error de desarrollo directamente nuestro, si fallas en un bucle y no se ejecuta correctamente, incluso puedes llegar a bloquear una computadora, y la responsabilidad seria totalmente tuya, por eso insistir en que no piensan, incluso te diria que for es el amigo inteligente de otro tipo como es while que lo veremos a continuación que ese si que lo tienes que parar o parar, ese si que no tiene limites. Sin querer asustar a nadie, solo advertir que los bucles mal confeccionados son un gran peligro, ahora los bucles bien estructurados y confeccionados son incluso bonitos de ver.

Hagamos una similitud de nuestra vida diaria, si a un motor lo pasas de vueltas lo puedes gripar, ¿no?, pues engrasemos bien esos motorcitos.

