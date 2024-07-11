# ¿Qué tipo de bucles hay en JS?

Hola, seguimos y resistimos y volvemos a seguir, persistimos, sin desistir. Tal cual funciona un bucle, sigue, sigue, sigue, y vuelve a seguir hasta finalizar su trabajo, piensa poco la verdad, pero se vuelve a ejecutar sin protestar, claro está que sepamos de los que hablamos, le digamos lo que tiene que hacer y hasta donde tiene que hacerlo, por eso lo de que piensa poco.

Bueno después de esta pequeña presentación, aunque nos vemos con imagen nueva, este artículo lo vamos a preparar en otro medio de comunicación, nos pasamos a la wiki de GitHub, la verdad que las primeras impresiones son espectaculares, vamos a disfrutar mucho me da en la nariz. Vale, no me enrollo más, pero quiero advertir a todos que cambiamos de campo, no de jugadores, podemos cambiar de imagen de tecnología, pero la base de este trabajo es el mismo, presentar una imagen personal de este lenguaje, JavaScript. En este caso vamos a hablar de Loops o Bucles. Pieza fundamental de cualquier lenguaje de programación.

Nos ponemos un poco en situación y como siempre, por eso digo que no cambiamos de jugadores, busco el concepto que me pregunta, que debo conocer, el que debo interiorizar y por supuesto si este concepto me lleva a otro, a por él también.

Los bucles en definitiva, son mecanismos de repetición, valoremos cualquier artículo de nuestra vida cotidiana, un tenedor por ejemplo, el tenedor que tenemos para batir los huevos, lo ponemos en vertical, le ponemos un motor para que repita automáticamente algo que nosotros podíamos hacer manualmente, y lo convertimos en una máquina, una batidora. Repetir una acción lo convierte en una máquina, yo diría que sí, esta máquina es fundamental que esté en cualquier lenguaje, si ella habría acciones que no serían posibles, si podemos abrir uno, dos, tres, cuatro, cinco, ... Archivos, y buscar en su interior, pero y si tenemos 35.656.842 archivos a abrir y revisar, ¿toda una vida?, si no tuviéramos los bucles, nuestra vida sería claramente peor.

Espero que haya quedado clara la idea, nuestros loops, sean del tipo que sean, su objetivo es repetirse, y nosotros aprovechamos este funcionamiento para realizar tareas, claro está, repetitivas. Sin más comencemos con los tipos de bucle que existen en JavaScript, hay que tener en cuenta que dentro del funcionamiento general siempre hay particularidades, y por supuesto cada lenguaje aprovecha sus loops de forma distinta, en el caso de JavaScript, tenemos una amplia variedad de estas piezas, estos motores que siempre están a punto para repetir. Un ejemplo muy visual.

```javascript

for( i=0 ; i<3 ; i++ ) {
    console.log( 'Hola, soy tú loop' );
}

// Hola, soy tú loop
// Hola, soy tú loop
// Hola, soy tú loop
```

Rápidamente, for es un loop básico desde hace muchos años, lo hemos declarado, dándole un contador i es igual a 0, le hemos dado una condición a cumplir, ser menor al número 3, y le hemos dado vida, en cada iteración del bucle o loop, sumamos 1 a i.

Leemos toda la frase completa, i es igual a 0, mientras i no sea mayor a 3, cada iteración sumas 1 y en cada iteración entramos en el bloque de código y realiza lo que le hemos expresado, una salida por consola, unas operaciones, un trabajo específico sobre un string, lo que le pidamos.

Anteriormente, comente, no piensan mucho los bucles, no para nada, su faena es realizar iteraciones, toda la lógica de esa iteración recae sobre el desarrollador, y es en eso en lo que vamos a trabajar, los distintos tipos de bucles se deben a situaciones particulares de mejor uso, reducción de la sintaxis, adaptación del loop al entorno donde opera, según sean nuestras necesidades podemos utilizar un motor u otro.

El trabajar con loop implica que tengamos algo claro mentalmente de que queremos hacer con nuestro bucle, qué objetivo tiene, que es lo que esperamos, o al revés que es lo que no esperamos. Si esto está algo nítido en nuestra cabeza, podemos darle forma a la expresión inicial. En el ejemplo yo tenía claro que solo quería tener tres repeticiones, por lo tanto, tenía que limitar las iteraciones desde 0 hasta 3, como hacerlo, pues tal como veis, inicializando una variable i en 0 y condicionando esa variable a que no supere el número tres, ya tengo mis tres repeticiones.

Por eso de tener un objetivo medianamente claro. Tengo que recalcar esta situación, ya que un bucle igual que tiene su gran utilidad, tiene un gran peligro, los bucles infinitos son un error de desarrollo directamente nuestro, si fallas en un bucle y no se ejecuta correctamente, incluso puedes llegar a bloquear una computadora, y la responsabilidad sería totalmente tuya, por eso insistir en que no piensan, incluso te diría que for es el amigo inteligente de otro tipo como es while que lo veremos a continuación que ese sí que lo tienes que parar o parar, ese sí que no tiene límites. Sin querer asustar a nadie, solo advertir que los bucles mal confeccionados son un gran peligro, ahora los bucles bien estructurados y confeccionados son incluso bonitos de ver.

Hagamos una similitud de nuestra vida diaria, si a un motor lo pasas de vueltas lo puede gripa, ¿no?, pues engrasemos bien esos motores.

### Bucles for, for...in, for...of, forEach()

La familia de bucles for, desde hace mucho tiempo for proporciona la funcionalidad de repetir, automatizar tareas en programación ya no solo en JavaScript, lo puedes encontrar en más lenguajes, su uso es parecido, claro esta diferentes sintaxis, pero su funcionamiento es siempre igual, es un motor de repetición, una ametralladora de código, lo cargas y repite, repite, de verdad, no te aburrirás con ellos.

#### Loops for

Como hemos empezado con ellos y son los más utilizados, vamos a discutir sobre las variedades que tiene for, la traducción sería "para", algo así como, "para", cuando la condición deje de cumplirse. Este tipo de bucles funciona de esa manera, como vemos en el ejemplo anterior, la condición era no ser mayor de 3, una vez cumplida esa condición el bucle o loop, se detiene y sale automáticamente a la siguiente línea de código.

Esto es así porque es un bucle muy honesto, realizara iteraciones siempre que el resultado de la condición sea verdadero, si es resultado es verdadero entra en el bloque de código y realiza lo que le hayamos expresado, en cuanto la condición resulta falsa, sale a la línea siguiente al bucle. 

Por lo tanto, volvamos un poco al comienzo. Vemos la sintaxis, palabra clave for seguida de paréntesis, seguida de llaves, cierre de la expresión del loop. Dentro de los paréntesis tenemos nuestro panel de control, dentro de las llaves tenemos nuestro equipamiento, otros bucles, otras condicionales, otras variables, no sé, cada uno monta el coche que le interesa en cada momento.

**Estudiemos un poco más el panel de control, la expresión inicial, la expresión condicional y  la expresión de actualización**. 

Cuando tras poner el primer paréntesis de apertura nos enfrentamos a la expresión inicial, entonces teniendo clara la expresión inicial, me haría una pregunta, ¿es necesaria, o es opcional, funcionaria un bucle sin expresión inicial, o lo sustituye por algún valor preestablecido?, veámoslo.

```javascript
let i = 0;

for( ; i<3 ; i++ ) {
    console.log( 'Hola, soy tú loop' );
}
```
