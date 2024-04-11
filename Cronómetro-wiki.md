# Stopwatch

#### Proyecto en desarrollo
## Proyecto
[![Code](https://img.shields.io/badge/Code-%234caf50.svg?style=flat&logo=javascript&logoColor=white)](https://github.com/LuisF3-JS/javascript-projects/blob/main/project/stopwatch/main.js "código completo - main.js")
[![Project](https://img.shields.io/badge/Project-%234caf50.svg?logo=github&logoColor=white)](https://codesandbox.io/p/sandbox/dazzling-robinson-gw94kg "CodeSandbox - stopwatch")

**`setInterval()`** es un método que se utiliza para llamar a una función o ejecutar un fragmento de código de forma repetida con un retardo de tiempo fijo entre cada llamada.

En resumen, **`setInterval()`** es útil cuando necesitas ejecutar una función repetidamente con un intervalo de tiempo específico. ¡Es como un reloj interno para tu código! 🕰️

### Función
Una función function que se ejecuta cada cierto tiempo. El tiempo lo determina **`delay`**, estando éste en milisegundos. La primera ejecución ocurre tras el tiempo determinado por delay.

### Delay 
El tiempo en milisegundos (milésimas de segundo) que el temporizador debe retrasar cada ejecución de la función o código especificado. Si no se especifica ninguno, por defecto es 0.

### Garantizar que la duración de la ejecución sea inferior a la frecuecia del intervalo
Si existe la posibilidad de que su lógica pueda tardar más en ejecutarse que el tiempo de intervalo, se recomienda llamar recursivamente a una función nombrada utilizando setTimeout(). Por ejemplo, si utiliza setInterval() para sondear un servidor remoto cada cinco segundos, la latencia de la red, un servidor que no responde y una serie de otros problemas podrían impedir que la solicitud se complete en el tiempo asignado. Debido a esto, es posible que se encuentre con peticiones XHR en cola que no necesariamente retornarán en orden.

En estos casos, es preferible un patrón recursivo setTimeout :

```JavaScript
    (function loop() {
        setTimeout(function () {
            // Escriba su lógica aquí

            loop();
        }, delay);
    })();
```

En el fragmento de código que hay sobre estas líneas, se declara una función con nombre loop() y se ejecuta inmediatamente. loop es llamada recursivamente dentro de setTimeout después de que la lógica haya sido completamente ejecutada. Aunque este patrón no garantiza la ejecución en un intervalo fijo, si garantiza que el intervalo anterior se haya ejecutado por completo antes de recursar.

### Notas sobre su uso

La función **`setInterval()`** se utiliza comúnmente para establecer un retardo en funciones que son ejecutadas una y otra vez, como por ejemplo las animaciones. Puede cancelar el intervalo utilizando **`clearInterval()`**.


## setInterval/Sintaxis

```javascript
    var intervalID = setInterval(myCallback, 500, "parámetro 1", "parámetro 2");

    function myCallback(a, b) {
        // Tu código debe ir aquí
        // Los parámetros son totalmente opcionales
        console.log(a);
        console.log(b);
    }
```


MDN - Mozilla

[setInterval()](https://developer.mozilla.org/es/docs/Web/API/setInterval "Mozilla - setInterval")

[clearInterval()](https://developer.mozilla.org/es/docs/Web/API/clearInterval "Mozilla - clearInterval")

[Recursividad](https://developer.mozilla.org/es/docs/Web/JavaScript/Event_loop "Mozilla - Recursividad")

---

## Problema:
Desarrolla un cronómetro con funciones avanzadas y estilo personalizable.

### Resumen del proyecto: 
Destaca sus funcionalidades como cálculo de tiempo en horas, minutos, segundos y milisegundos, botones de control, cambio de color de interfaz y más.

### Análisis

Calcular los componentes de tiempo (horas, minutos, segundos y milisegundos).

**Objetivo:** Un segundo tiene que ser igual a 1000 milisegundos.

1. Problema.

* Crear una variable que inicialize en 0 para el temporizador.

```
    let timeKeeper = 0;
```        

* Desarrallar 3 funciones para calcular los milisegundos.

    * **`startStopwatch()`**: Inicia un intervalo que llama a la función **`updateStopwatch()`**, el tiempo lo determina **`delay`**.

    * **`updateStopwatch()`**: Se llama repetidamente mientras runIt sea verdadero e incrementa **`timeKeeper`** en 1.

    * **`updateStopwatchDisplay()`**: Calcula las horas, minutos, segundos y milisegundos a partir de **`timeKeeper`**.


2. Solución del problema.

    * Función startStopwatch(): Si determinamos 10 como **`delay`**, iniciará un intervalo que llama a la función **`updateStopwatch()`** cada 10 milisegundos. 

    * Función updateStopwatch(): **`timeKeeper`** aumenta en 1 cada 10 milisegundos. 1 / 10 = 10 / 1000

    * updateStopwatch(): Calcula los milisegundos tomando el resto de la división de **`timeKeeper`** entre 100. ¿Por qué 100?


¿Cuánto aumenta **`timeKeeper`** en 1000 milisegundos?

* milisegundos = 1000
* delay = 10

```
    1000 / 10 = 100
```

Resultado, **`timeKeeper`** realiza lo siguiente: 

* Aumenta en 1 de 0 a 99 en 1000 milisegundos.  
* Realiza un seguimiento del tiempo total transcurrido.


```JavaScript
    milliseconds = timeKeeper % 100;
```

La línea de código anterior calcula los milisegundos tomando el resto de la división de **`timeKeeper`** entre 100.

Ejemplo: Si timeKeeper aumento a 124.

```
    124 / 100 = 1 resto 24
    milliseconds = 24
```

Formatear los milisegundos

Crear una función para agregar ceros a los valores de tiempo (horas, minutos, segundos o milisegundos) para que siempre tengan dos dígitos.

Ver funcione [pad()](https://github.com/LuisF3-JS/javascript-projects/wiki/Stopwatch-wiki#:~:text=%3B%0A%20%20%20%20%7D%3B-,pad,-%3A%20Esta%20funci%C3%B3n%20se "funcion pad()")

Calcular los segundos

* Crear una variable que inicialize en 0 para un nuevo temporizador.

```JavaScript
    let timer = 0;
```

* Para calcular los segundos, **`timer`** debe aumentar en 1 cada que **`timeKeeper`** aumente 100, es decir, cada 1000 milisegundos. 

```JavaScript
    timer = Math.floor((timeKeeper - milliseconds) / 100);
```

La línea de código anterior calcula los segundos transcurridos a partir del valor total de milisegundos **`timeKeeper`** y los milisegundos actuales **`milliseconds`**.

Ejemplo, continuemos con nuestro ejemplo anterior:

```
    timeKepper = 124
    milliseconds = 24

    124 - 24 = 100 
    100 / 100 = 1

    timer = 1
```

El temporizador **`timer`** es un valor derivado (tiempo total en décimas de segundo).

Las horas, minutos, y segundos se calculan aplicando la lógica anterior.

```JavaScript
    seconds = timer % 60;
```

La línea de código anterior calcula los segundos tomando el resto de la división de timer entre 60.

Ver función [updateStopwatchDisplay()](https://github.com/LuisF3-JS/javascript-projects/wiki/Stopwatch-wiki#:~:text=%7D%0A%20%20%20%20%7D%3B-,updateStopwatchDisplay,-%3A%20Calcula%20las%20horas "función updateStopwatchDisplay()")

En nuestro programa, **un segundo es igual a 1000 milisegundos.**

- [Matemáticas Básicas](https://developer.mozilla.org/es/docs/Learn/JavaScript/First_steps/Math "Matemáticas básicas - MDN")
- [Math](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Math "Mozilla - Math")
- [math.floor()](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Math/floor "Mozilla - math.floor()")

---

## Diseño

### 1. Descripción del algoritmo.

#### Función **`StartStopwatch`**

```JavaScript
    const startStopwatch = () => {
        runIt = true; 
        dynamicUI(colors.orange,* messages.message5); 
        intervalId = setInterval(updateStopwatch, 10); 
    };
```

* Se activa cuando se hace clic en el botón **`“Start”`**.
* Establece la variable **`runIt`** en true, indicando que el cronómetro está en funcionamiento.
* Llama a la función **`dynamicUI`** con el color naranja y el mensaje **`message5`**.
* Inicia un intervalo que llama a la función **`updateStopwatch()`** cada 10 milisegundos.


#### Función **`updateStopwatch`**

```JavaScript
    const updateStopwatch = () => {
        if (runIt) {
            timeKeeper += 1;
            updateStopwatchDisplay();
        }
    };
```

* Se llama repetidamente mientras **`runIt`** sea verdadero.
* Incrementa **`timeKeeper`** en 1.
* Actualiza la visualización del cronómetro llamando a **`updateStopwatchDisplay()`**.

#### Incremento de tiempo:
* La línea **`timeKeeper`** += 1; suma 1 al valor actual de **`timeKeeper`**. Esto representa un incremento de 1 milisegundos.
* El valor de **`timeKeeper`** se actualiza cada vez que se llama a la función **`updateStopwatch()`**.
* Si **`runIt`** es falso, la función no hará nada y el temporizador no se actualizará.


#### Duración del cronómetro:
Si mantienes **`runIt`** como verdadero y ejecutas la función regularmente, el cronómetro se detendrá después de aproximadamente 48 horas y 0 minutos. 🕰️

Esto se determina en la funcion **`setColor()`**.

```JavaScript
    else if (hours === 48) stopStopwatch();
```


#### Función **`updateStopwatchDisplay`** 

```JavaScript
    const updateStopwatchDisplay = () => {
        milliseconds = timeKeeper % 100;
        timer = Math.floor((timeKeeper - milliseconds) / 100);
        seconds = timer % 60;
        minutes = Math.floor((timer / 60) % 60);
        hours = Math.floor(timer / 60 / 60);
        fillStopwatch();
    };
```

La función **`updateStopwatchDisplay()`**  realiza las siguientes tareas:

* Calcula los milisegundos tomando el resto de la división de **`timeKeeper`** entre 100.
* Calcula el temporizador restando los milisegundos de **`timeKeeper`** y dividiendo el resultado entre 100 (redondeado hacia abajo).
* Calcula los segundos tomando el resto de la división de **`timer`** entre 60.
* Calcula los minutos dividiendo **`timer`** entre 60 y tomando la parte entera del resultado (módulo 60).
* Calcula las horas dividiendo **`timer`** entre 3600 (60 segundos * 60 minutos) y tomando la parte entera.
* Llama a la función **`fillStopwatch()`** (que no está definida en el fragmento de código proporcionado).

En resumen, esta función forma parte de una implementación de cronómetro o temporizador, donde calcula los componentes de tiempo (horas, minutos, segundos y milisegundos) basándose en un valor de **`timeKeeper`**. 🕰️

MDN - Mozilla

- [Matemáticas Básicas](https://developer.mozilla.org/es/docs/Learn/JavaScript/First_steps/Math "Matemáticas básicas - MDN")
- [Math](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Math "Mozilla - Math")
- [math.floor()](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Math/floor "Mozilla - math.floor()")

### 2. Consideraciones iniciales.

Inicialización de constantes relacionadas con la interface de usuario:

#### Obtención de Referencias a Elementos HTML:

Las siguientes líneas de código obtienen referencias a elementos HTML utilizando sus IDs:

**`startBtn`**, **`stopBtn`** y **`resetBtn`** son botones utilizados para controlar el cronómetro.

```JavaScript
    const startBtn = document.getElementById("startBtn");
    const stopBtn = document.getElementById("stopBtn");
    const resetBtn = document.getElementById("resetBtn");
```

**`textMessage`**, **`stopwatch`**, **`title`** y **`textFooter`** son elementos donde se mostrará contenido dinámico.

```JavaScript
    const textMessage = document.getElementById("textMessage");
    const stopwatch = document.getElementById("stopwatch");
    const title = document.getElementById("title");
    const textFooter = document.getElementById("textFooter");
```

#### Definición de Mensajes y Colores:

**`messages`** es un objeto que contiene varios mensajes relacionados con JavaScript y el programa.

```JavaScript
    const messages = {
        message1: "<span>JavaScript</span> es un lenguaje de programación versátil.",
        message2: "Cuando una página web hace algo más que mostrar información estática, <span>JavaScript</span> entra en juego.",
        message3: "<span>JavaScript</span> permite actualizaciones de contenido oportunas, mapas interactivos, animaciones gráficas 2D/3D y mucho más.",
        message4: "Fin del programa. Estoy cansado! 😩",
        message5: "¡Sigue mis redes sociales! <br> ►  #LuisF3_JS 👽",
        stop: "Parar",
        reset: "Reiniciar"
    };
```

**`colors`** es un objeto que define códigos de color (valores hexadecimales) para diferentes elementos de la interfaz de usuario (UI).

```JavaScript
    const colors = {
        orange: "#f97316",
        purple: "#a855f7",
        green: "#22c55e",
        pink: "#ec4899",
        blue: "#06b6d4",
        red: "#ef4444",
        yellow: "#eab308"
    };
```

#### Inicialización de Variables Relacionadas con el Tiempo:

**`milliseconds`**, **`seconds`**, **`minutes`** y **`hours`** representan las componentes del tiempo del cronómetro.

**`timer`** es un valor derivado (tiempo total en décimas de segundo).

```JavaScript
    let milliseconds = 0;
    let seconds = 0;
    let minutes = 0;
    let hours = 0;
    let timer = 0;
```

**`runIt`** es una bandera booleana que indica si el cronómetro está en funcionamiento.

**`timeKeeper`** lleva un registro del tiempo total transcurrido.

**`intervalId`** almacena el ID del intervalo utilizado para actualizar el cronómetro.

```JavaScript
    let runIt = false;
    let timeKeeper = 0;
    let intervalId = null;
```

En resumen, este código inicializa elementos de la interfaz de usuario, mensajes, colores y variables relacionadas con el tiempo para una aplicación de cronómetro. Los elementos de la interfaz se utilizan para mostrar información y controlar el cronómetro, mientras que los mensajes proporcionan contenido dinámico para la interfaz y los colores definen los estilos visuales.

---

## Código

1. **`initializeApp`**: Esta función se encarga de inicializar la aplicación. Asocia los eventos de clic a los botones `startBtn`, `stopBtn` y `resetBtn` con las funciones correspondientes. Por ejemplo, cuando se hace clic en el botón **`"Start"`**, se ejecutará la función `startStopwatch`.

```JavaScript
    const initializeApp = () => {
        startBtn.addEventListener("click", startStopwatch);
        stopBtn.addEventListener("click", stopStopwatch);
        resetBtn.addEventListener("click", resetStopwatch);
    };
```

2. **`startStopwatch`**: Esta función se activa cuando se hace clic en el botón **`"Start"`**. Realiza las siguientes acciones:
   - Establece la variable `runIt` en true, lo que indica que el cronómetro está en funcionamiento.
   - Llama a la función `dynamicUI` con el color naranja y el mensaje `message5`.
   - Inicia un intervalo que llama a la función `updateStopwatch` cada 10 milisegundos.

```JavaScript
    const startStopwatch = () => {
        runIt = true; 
        dynamicUI(colors.orange, messages.message5); 
        intervalId = setInterval(updateStopwatch, 10); 
    };
```

3. **`stopStopwatch`**: Esta función se ejecuta cuando se hace clic en el botón **`"Stop"`**. Realiza lo siguiente:
   - Establece la variable `runIt` en false, deteniendo el cronómetro.
   - Limpia el intervalo utilizando `clearInterval(intervalId)`.
   - Llama a `dynamicUI` con el color rojo y el mensaje `stop`.

```JavaScript
    const stopStopwatch = () => {
        runIt = false; 
        clearInterval(intervalId); 
        dynamicUI(colors.red, messages.stop); 
    };
```
4. **`resetStopwatch`**: Esta función se activa cuando se hace clic en el botón **`"Reset"`**. Hace lo siguiente:
   - Restablece la variable `timeKeeper` a 0.
   - Actualiza la visualización del cronómetro llamando a `updateStopwatchDisplay()`.
   - Llama a `dynamicUI` con el color azul y el mensaje `reset`.

```JavaScript
    const resetStopwatch = () => {
        timeKeeper = 0; 
        updateStopwatchDisplay();
        dynamicUI(colors.blue, messages.reset);
    };
```

5. **`updateStopwatch`**: Esta función se llama repetidamente mientras `runIt` sea verdadero. Incrementa `timeKeeper` en 1 y actualiza la visualización del cronómetro llamando a `updateStopwatchDisplay()`.

```JavaScript
    const updateStopwatch = () => {
        if (runIt) {
            timeKeeper += 1;
            updateStopwatchDisplay();
        }
    };
```

6. **`updateStopwatchDisplay`**: Calcula las horas, minutos, segundos y milisegundos a partir de `timeKeeper`. Luego, llama a `fillStopwatch()` para actualizar la visualización del cronómetro.

```JavaScript
    const updateStopwatchDisplay = () => {
        milliseconds = timeKeeper % 100;
        timer = Math.floor((timeKeeper - milliseconds) / 100);
        seconds = timer % 60;
        minutes = Math.floor((timer / 60) % 60);
        hours = Math.floor(timer / 60 / 60);
        fillStopwatch();
    };
```

7. **`fillStopwatch`**: Crea una cadena de tiempo formateada y la muestra en el elemento HTML con el id `stopwatch`. También llama a `setColor()` para establecer el color según el valor de los segundos.

```JavaScript
    const fillStopwatch = () => {
        const displayTime = `${pad(hours)} : ${pad(minutes)} : ${pad(seconds)} : ${pad(milliseconds, true)}`;
        stopwatch.innerText = displayTime;
        setColor();
    };
```

8. **`pad`**: Esta función se utiliza para agregar ceros a los valores de tiempo (horas, minutos, segundos o milisegundos) para que siempre tengan dos dígitos. Si `isMilliseconds` es verdadero, también formatea los milisegundos. Responde a **`fillStopwatch()`** function. 

```JavaScript
    const pad = (value, isMilliseconds = false) => {
        if (isMilliseconds) {
            return value < 100 ? (value < 10 ? `0${value}` : `${value}`) : value;
        }
        return value < 10 ? `0${value}` : value;
    };
```

9. **`setColor`**: Basado en el valor de los segundos, cambia el color de la interfaz llamando a `dynamicUI` con diferentes colores y mensajes. Por ejemplo, cuando los segundos son 0, se muestra un mensaje en color naranja.

```JavaScript
    const setColor = () => {
        if (seconds == 0) dynamicUI(colors.orange, messages.message5);
        else if (seconds == 1) dynamicUI(colors.yellow, messages.message1);
        else if (seconds == 15) dynamicUI(colors.purple, messages.message2);
        else if (seconds == 30) dynamicUI(colors.green, messages.message3);
        else if (seconds == 45) dynamicUI(colors.pink, messages.message5);
        else if (hours === 48) stopStopwatch();
    };
```
10. **`dynamicUI:`** Esta función se encarga de actualizar dinámicamente los elementos de la interfaz de usuario (UI).
    - Toma dos argumentos: **`color`** y **`msg`**.
    - Realiza las siguientes acciones:
        - Actualiza el color de varios elementos de la UI, como **`title`**, **`stopwatch`**, **`textFooter`**, **`textMessage`**, **`startBtn`**, **`stopBtn`** y **`resetBtn`**.
        - Llama a la función **`fillMessage`** para actualizar el mensaje que se muestra.

```JavaScript
    const dynamicUI = (color, msg) => {
        title.style.color = color;
        stopwatch.style.color = color;
        textFooter.style.color = color;
        textMessage.style.color = color;
        startBtn.style.backgroundColor = color;
        stopBtn.style.backgroundColor = color;
        resetBtn.style.backgroundColor = color;
        fillMessage(msg);
    };
```

11. **`fillMessage:`** Esta función se utiliza para llenar el contenido del mensaje.
    - Toma un argumento: **`msg`**.
    - Establece el contenido HTML del elemento **`textMessage`** con el mensaje proporcionado.

```JavaScript
    const fillMessage = (msg) => {
        textMessage.innerHTML = `${msg}`;
    };
```

Estas funciones trabajan juntas para cambiar los colores de los elementos de la interfaz y actualizar el mensaje en la UI según los valores proporcionados. La función **`dynamicUI`** se encarga de la parte de color, mientras que **`fillMessage`** se ocupa del contenido del mensaje.

12. **`initializeApp:`** La línea de código

```JavaScript
    window.addEventListener('load', initializeApp, false);
```

agrega un escuchador de eventos al objeto global **`window`**. Aquí está lo que hace en detalle:

* **Evento:** El evento que estamos escuchando es el evento **`load`**, que se dispara cuando se completa la carga de todos los recursos de una página web (como imágenes, hojas de estilo, scripts, etc.).

* **Función a Ejecutar:** Cuando se produce el evento **`load`**, se ejecutará la función **`initializeApp`**. Esta función generalmente se utiliza para realizar tareas de inicialización o configuración cuando la página web ha terminado de cargarse por completo.

* **Fase de Captura/Burbujeo:** El tercer argumento **`(false)`** especifica la fase de captura o burbujeo en la que se debe manejar el evento. En este caso, se ha establecido en **`false`**, lo que significa que el evento se manejará durante la fase de burbujeo (después de que se haya propagado desde el elemento objetivo hacia arriba en el árbol **`DOM`**).

```JavaScript
    window.addEventListener(`load`, initializeApp, false);
```

Esta línea de código espera a que se cargue completamente la página web y luego llama a la función **`initializeApp`**. Esto es útil para asegurarse de que todos los elementos de la página estén listos antes de ejecutar cualquier código relacionado con la aplicación.

En resumen, este código implementa un cronómetro con funciones para iniciar, detener, reiniciar y actualizar la visualización del tiempo. Además, cambia el color de la interfaz y muestra un mensaje según el tiempo transcurrido.

## Proyecto
[![Code](https://img.shields.io/badge/Code-%234caf50.svg?style=flat&logo=javascript&logoColor=white)](https://github.com/LuisF3-JS/javascript-projects/blob/main/project/stopwatch/main.js "código completo - main.js")
[![Project](https://img.shields.io/badge/Project-%234caf50.svg?logo=github&logoColor=white)](https://codesandbox.io/p/sandbox/dazzling-robinson-gw94kg "CodeSandbox - stopwatch")

## Gestión de memoria
El código no muestra signos directos de una fuga de memoria. Sin embargo, hay algunas cosas a considerar para evitar posibles problemas de rendimiento o fugas de memoria en el futuro:

* Eliminación de **`EventListeners`**: Es importante eliminar los **`EventListeners`** cuando ya no son necesarios para evitar fugas de memoria. En tu código, los **`EventListeners`** se agregan a los botones en **`initializeApp()`**, pero nunca se eliminan. Podrías considerar eliminar estos **`EventListeners`** cuando se detiene el cronómetro o se reinicia la aplicación.

* Limpieza de Intervalos: Aunque se está utilizando **`clearInterval()`** cuando se detiene el cronómetro, siempre es una buena práctica asegurarse de que todos los intervalos estén limpios y no se estén ejecutando cuando ya no son necesarios.

* Optimización del Uso de Memoria: Evita crear nuevas instancias innecesarias de objetos o variables dentro de bucles o funciones que se ejecutan con frecuencia, ya que esto podría consumir más memoria con el tiempo.

* **`Garbage Collection`**: **`JavaScript`** tiene un recolector de basura que se encarga de liberar la memoria de los objetos que ya no están siendo utilizados. Sin embargo, es posible que algunos objetos no se recojan de inmediato. Puedes utilizar herramientas de diagnóstico de navegador o **`Node.js`** para monitorear la utilización de la memoria y detectar posibles fugas.

* Uso de **`let`** y **`const`**: En tu código, estás utilizando **`let`** para las variables que no cambian su valor después de la inicialización. Es recomendable usar **`const`** en su lugar siempre que sea posible, ya que puede ayudar a prevenir la reasignación accidental de variables y mejorar la legibilidad del código.

En resumen, aunque el código actual no muestra signos directos de una fuga de memoria, siempre es una **buena práctica** seguir las pautas mencionadas anteriormente y **realizar pruebas de rendimiento para asegurarse de que el código funcione de manera eficiente y sin problemas de memoria.**

MDN - Mozilla

[Gestión de memoria](https://developer.mozilla.org/es/docs/Web/JavaScript/Memory_Management "MDN - Gestión de memoria")

[Recolección (garbage collection)](https://javascript.info/garbage-collection "MDN - Garbage collection")


## Desafío

¿El cronómetro se detiene en 48 horas y 0 minutos?

¿El programa es correcto? 

#### Es correcto

- Modifica el código para que timeKeeper aumente en 1 de 0 a 999 en 1000 milisegundos y que los milisegundos se visualizen en 3 digítos en el elemento HTML o mejora la función [updateStopwatchDisplay()](https://github.com/LuisF3-JS/javascript-projects/wiki/Stopwatch-wiki#:~:text=%7D%0A%20%20%20%20%7D%3B-,updateStopwatchDisplay,-%3A%20Calcula%20las%20horas "función updateStopwatchDisplay()"). 

- **Buena práctica:** Seguir las pautas mencionadas anteriormente para evitar fuga de memoria y **realizar pruebas de rendimiento para asegurarse de que el código funcione de manera eficiente y sin problemas de memoria.**

#### No es correcto

- ¿Por qué?
- Modifica el código para ti.
- Comparte tu trabajo.