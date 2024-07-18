Explicar qué hace async y await por nosotros es un poco como explicar por qué son necesarios los semáforos, me ha venido la  primera analogía a la cabeza. Imaginémonos que no existen los semáforos en cualquier ciudad que tenga un cruce, no sé si lo vemos, pero sería extremadamente peligroso, habría que buscar soluciones para pasar los cruces sin estrellarte con nadie, algunos, pararían, se asomarían con precaución e intentaría buscar el momento, otros se lanzarían a la aventura, bueno lo podemos ver, caos, desorganización, accidentes, errores, atajos, métodos inventados en definitiva algo insostenible que debe cambiar, pues bien. 

También me viene al pelo, un ejemplo que hemos visto antes que voy a recuperar después de la analogía a los semáforos que tenemos en mente y no debemos dejar escapar, nos hemos quedado en el caos total. Vemos el ejemplo y terminamos la imagen mental.

```javascript
let conexionApiOld = new Promise((resolve, reject) => {
    setTimeout(() => {
        resolve('Resolviendo Old...')
    }, 2000);

    setTimeout(() => {
        reject(Error('Error return...'))
    }, 2000);
});

let conexionApiNueva = new Promise((resolve, reject) => {
    //resolve('Resolviendo...');
    reject('En duda...');
});

conexionApiOld
    .then(data => {
        console.log(data);
    })
    .catch( err => {
        console.error(err);
    });

conexionApiNueva
    .then(data => {
        console.log(data);
    })
    .catch( err => {
        console.error(err);
    });
```

Este ejemplo que lo hemos visto hace muy poquito y está incrustado en la sección de promise visualiza el propio semáforo, recordemos que JavaScript su naturaleza es asíncrona, claro ejemplo arriba, llamamos primero a la apiOld, pero responde primero la Apinueva, la primera que acaba se muestra sin orden ni sincronismo con otros procesos, independiente. Vale el ejemplo de los semáforos y el cruce, el primero que llega pasa, claro, pero, el primero que llega a que parte del cruce, todos son los primeros en llegar, cada uno es independiente, no visualiza al que llega por su derecha o por su izquierda, incluso al que llega de frente, lo dicho caos otra vez.

Vale nos dejamos de analogías y vamos al ejemplo, nos planteamos este ejemplo de procesos en un posible caso futuro, nos contratan para realizar la pasarela de pago de un comercio web muy importante, tenemos que presentar un proyecto novedoso, seguro, fiable, con tecnología actual, y demás condicionamiento, vale el hecho que presentamos el proyecto y llega el momento de realizar la primera compra.

Repasamos un poco el proceso de compra de un comercio web aproximadamente, las fases que nos puedan venir a la cabeza, registro de usuario, registro de datos de usuario, registro de productos vendidos, registro de datos de pago, contacto con servidor de pago, aprobación de la venta, orden de envío. Más o menos, hay un par de fases peliagudas, contacto con el servidor de pago y aprobación de la venta son las que nos debemos fijar.

Os imagináis que debido a la naturaleza de JavaScript y demás que ya conocemos, no hemos organizado bien, ya que JavaScript no tenía forma de crear esta organización antes de que aparecieran las promise que son el paso previo para los procesos async y await, antes decía se realizaban montones de atajos, script raros difíciles de leer para organizar quien pasaba antes el cruce, o que venía primero que la conexión al banco nos devolviera un true y después aprobáramos la venta, o que el proceso de aprobar la venta, suceda antes de la conexión al banco, podríamos estar enviando productos sin cobrarlos, algo que nuestro cliente no creo que le parezca nada bien.

Pues bien, a mí sí que me parece muy bien lo que hace async y await por nosotros async nos permite crear una función asincrónica, pero await nos permite dar orden lógico a las operaciones o comportamientos que introduzcamos dentro de async. Hay bastantes más ejemplo que el uso de async con await facilitan el flujo de los datos, en las intersecciones que llamo yo, no es lo mismo estar entregando contenido en un sitio web constantemente a un usuario, que este usuario este consultando varias plataformas y descargándose contenido de varios sitios a la vez, las intersecciones los procesos de registro, los procesos de verificación, los procesos de consultas, son procesos que deben estar organizados, son contexto al que debemos prestarles mucha atención y utilizar las herramientas que más fiabilidad y confianza nos propongan, a mi await y async me han convencido. Vamos a seguir que tenemos algunos detalles más, de momento jugamos, y creamos una pasarela de pago ficticia.

```javascript
limit = 0;

let conexionbanco = new Promise((resolve, reject) => {
    if( limit ){
        setTimeout(() => {
            resolve('Autorizado pago..')
        }, 2000);
    } else{
        setTimeout(() => {
            reject(Error('Denegado pago..'))
        }, 2000);
    }
});

let aprobarventa = new Promise((resolve, reject) => {
    setTimeout(() => {
        resolve('Aprobada venta, enviar articulos...');
    }, 1999);
    setTimeout(() => {
        reject('Denegada venta, hablar cliente...');
    }, 1999);
});

conexionbanco
    .then(data => {
        console.log(data);
    })
    .catch( err => {
        console.error(err);
    });

aprobarventa
    .then(data => {
        console.log(data);
    })
    .catch( err => {
        console.error(err);
    });
```

Es evidente que esto no debería de pasar, podríamos ingeniárnoslas como hasta el momento otros desarrolladores lo han hecho, pero tenemos herramientas disponibles para evitarlo y afianzarlo, dando fiabilidad a nuestro código. Lo vemos.

```javascript
const conexionbanco = () => {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      resolve('Autorizado pago...');
    }, 2000);
  });
}

const autorizadaventa = () => {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      resolve('Aprobada venta enviar articulos...');
    }, 2000);
  });
}

async function pasareladepago() {
  const returnedconexionbano = await conexionbanco();
  console.log(returnedconexionbano);

  const returnedautorizadaventa = await autorizadaventa();
  console.log(returnedautorizadaventa);
}

pasareladepago();
```

Si nos fijamos, creamos la función async que gestionara la llamada y el retorno de las funciones que estén dentro de ella, organizando el comportamiento y terminando los procesos en un orden lógico que necesite nuestra aplicación.

Hasta aquí, creo que está todo nítido, refrescamos si queremos async y await son dos herramientas que conjuntamente nos permiten dirigir el comportamiento de nuestros procesos asincrónicos, estableciendo un orden lógico dentro de nuestra aplicación, tareas que antes eran propicias a errores, problemas de cierres y demás calvarios incluso hay documentación y un nombre en el sector que reconoce este problema, problema del infierno de devolución de llamadas o callback hell. 

Seguimos, vamos a seguir combinando async y await ahora con los cierres de procesos, vamos a garantizarnos que no se nos escapa ninguno.

**Recuerda que un cierre es simplemente una función, pero es una función que se puede encapsular dentro de una variable y luego se puede pasar a otras funciones**

Seguimos con el ejemplo y algo que nos permite comprobar que los procesos quedan cerrados y async y await, si le decimos a un proceso que  no comience hasta que el anterior quede cerrado, se realizara en ese orden lógico no en otro, si un proceso no puede empezar hasta que termine el anterior, una vez iniciado, nos queda claro que los procesos se irán realizando y cerrando a nuestro antojo, y no saltara ningún paso. Para decirle que queremos unificar esos procesos y que la respuesta final es la que queremos tener, no los procesos individuales, buscamos el resultado conjunto, una vez terminen todos los procesos que te voy a especificar retornas lo que correspondas. Vale vemos el ejemplo.

```javascript
const conexionbanco = () => {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      resolve('Autorizado pago...');
    }, 4000);
  });
}

const autorizadaventa = () => {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      resolve('Aprobada venta enviar articulos...');
    }, 2000);
  });
}

async function pasareladepago(conexionbanco, autorizadaventa) {
  const returnedconexionbano = await conexionbanco;
  console.log(returnedconexionbano);

  const returnedautorizadaventa = await autorizadaventa;
  console.log(returnedautorizadaventa);
}

pasareladepago(conexionbanco(), autorizadaventa());
```

Nos fijamos en la duración del script 4.1 y el delay que le hemos puesto a autorizadaventa de 2.0 y vemos que nos ha funcionado correctamente, no ha terminado con el proceso numero dos autorizadaventa, hasta que después de 4.0 segundos que tiene como delay la conexionbanco, no comienza ningún proceso sin que antes acabe el anterior. Organización y dirigir el flujo, creo que es suficientemente importante para que entre en nuestras cabezas, estamos llegando a los últimos dos puntos que tenemos que ver, uso de async y await y el manejo de errores, estoy impaciente, quiero probar en profundidad mi api local que tengo ya preparada. Disfrutamos un poco moviendo datos. Seguimos

promise, async y await son fundamentales para mantener con extrema salud nuestras conexiones externas, organizando, esperando cuando toca, tengamos algo presente, si tenemos una serie de conexiones con un servidor al cual hay que registrarse y nuestro funcionamiento depende de una primera promise cumplida de registro, es fundamental que todo sea secuencial, se cumple la primera promesa, pasamos a la siguiente, a la siguiente, y así si podemos fiarnos de nuestro código, lo dicho como preparamos ese coctel con promise, async y await

```javascript
async function queryApis() {
  const apilocalpostsPromise = fetch('http://localhost:3000/posts');
  const posts = await apilocalpostsPromise.then(res => res.json());
  //console.log(posts);
  posts.forEach(element => {
    console.log(element.tittle);
  });
  

  const apilocallavelPromise = fetch('http://localhost:3000/lavel');
  const lavel = await apilocallavelPromise.then(res => res.json());
  lavel.forEach(element => {
    console.log(element);
    console.log('Iteramos sobre este objeto tiene id: ' + element.id + ' ' + element.laveltext);
  });
}


//queryApis();
```

Las prestaciones en lo que a conexión y manejo de datos externos son visibles, en tres líneas, conectas, traes en un formato utilizable  y puedes trabajar con los datos, es sorprendente, pero no nos olvidemos de las distintas etapas, promise no hace nada para nosotros, solo conecta y trae muchos caracteres, luego,  debemos de configurar un orden lógico para la conexión que sea correcta, que las promesas se cumplan que async y await hagan su función y se comporten correctamente hasta que tengamos el objeto json a nuestra disposición, y a partir de ahí imaginación, imaginación, practicar y práctica, y claro esta y es la despedida, como somos humanos una característica es que cometemos errores, si los sabemos manejar, los errores son menos incluso, los podemos diluir hasta hacerlos desaparecer. Pues a ello como manejamos los seguros errores que tendremos.

```javascript
async function queryApis() {
  try {
    const apilocalpostsPromise = fetch('https://localhost:3000/posts');
    const posts = await apilocalpostsPromise.then(res => res.json());
    console.log(posts);
  } catch(err) {
    //console.log(err);
    console.log('Fallo conexion server posts');
  }

  try {
    const apilocallavelPromise = fetch('http://localhost:3000/lavel');
    const lavel = await apilocallavelPromise.then(res => res.json());
    console.log(lavel);
  } catch(err) {
    //console.log(err);
    console.log('Fallo conexion server lavel');
  }
}

queryApis();
```

Hemos utilizado catch anteriormente para capturar el error, hay dos formas de manejar los errores en cuanto a conexiones externas tal como hemos discutido, si las conexiones siguientes a la primera depende de una verificación, registro, etc., conviene agrupar las promise y evitar que ninguna progrese sin la anterior. Pero en algunas ocasiones querremos que si falla una, no detenga todos los procesos y por supuesto tener referencia de la que fallo es obligatorio. 

Vemos que utilizamos un bloque try traducido sería intentar y dentro todo nuestro código anterior, el fecth, los console.log todo, que el resultado es ok, try no incómoda, se ejecuta y ya esta, pero si el resultado es error, el bloque catch lo recoge y opera con él, es lo que debemos decidir cuando estemos desarrollando, si nos son necesarios una ejecución conjunta para obtener el resultado o una ejecución separada sin detener el resto de procesos ante un fallo.

JavaScript es asíncrona, por lo tanto, toda esta gestión de entrada de datos y mostrarlos al usuario, accesos y demás fundamentan que nuestras aplicaciones sean fiables, que ejecuten sus procesos con confianza y que los errores esté bien procesados. Espero que todo este contenido nos haga ver la importancia que tiene llegar hasta aquí con los conceptos claros. Y como sé que este es un gran esfuerzo felicitar por lo conseguido y animaros a seguir, seguir, seguir.