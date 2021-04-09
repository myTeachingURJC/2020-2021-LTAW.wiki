![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S07/Portada/Portada.png)

# Sesión 7: Peticiones AJAX
* **Tiempo**: 2h (50 + 50min)
* **Fecha**: Lunes, 12-Abril-2021 
* **Objetivos de la sesión**:
  * Aprender a hacer peticiones ligeras con AJAX usando JSON
  * TODO

## Contenido

* [Introducción](#introducci%C3%B3n)  
* [Peticiones AJAX](#peticiones-ajax)  
* [Servidor de datos JSON](#servidor-de-datos-json)  
  * [Ejemplo 1: Servidor JSON de productos](#ejemplo-1-servidor-json-de-productos)  
  * [Ejemplo 2: Servidor JSON con carga de ficheros JS](#ejemplo-2-servidor-json-con-carga-de-ficheros-js)  
* [Cliente AJAX](#cliente-ajax)  
  * [XMLHttpRequest](#xmlhttprequest)  
  * [Pasos para realizar la petición AJAX](#pasos-para-realizar-la-petici%C3%B3n-ajax)  
  * [Ejemplo 3: Mi primera petición AJAX](#ejemplo-3-mi-primera-petici%C3%B3n-ajax)  
    * [El servidor: Ej-03.js](#el-servidor-ej-03js)  
    * [Páginas estáticas principal y de error](#p%C3%A1ginas-est%C3%A1ticas-principal-y-de-error)  
    * [Cliente Javascript: cliente-2.js](#cliente-javascript-client-2js)  
    * [Probándolo todo](#prob%C3%A1ndolo-todo)  
  * [Ejemplo 4: Petición AJAX con paso de parámetros](https://github.com/myTeachingURJC/2020-2021-LTAW/wiki/S7:-Peticiones-AJAX#ejemplo-4-petici%C3%B3n-ajax-con-paso-de-par%C3%A1metros)  
* TODO
* [Autor](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)


## Introducción

Para lograr que las páginas web sean **más interactivas** se pueden añadir **programas en javascript** que **intercambian** pequeños **trozos de datos** con el **servidor**, en **segundo plano**, mientras el usuario navega normalmente por la página. Un **ejemplo** de esto son las **sugerencias** que nos muestran los buscadores mientras escribimos nuestro elemento a buscar 

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S07/Images/intro-01.png)

En este ejemplo se está buscando a **Chuck Norris** en Google. Antes de terminar de escribirlo, el navegador nos ofrece **sugerencias de posibles búsquedas**. ¿De dónde han salido si todavía no le hemos dado al botón de buscar? El javascript que se ha ejecutado al entrar en la página del buscador es el que realiza estas peticiones al servidor, según vamos escribiendo

## Peticiones AJAX

Estas peticiones reciben el nombre de **peticiones AJAX** (AJAX = Asynchronous JavaScript And XML). Son **peticiones de datos** al servidor, que originalmente se hacían en XML, pero que actualmente se implementan mayormente en JSON

Así, el **servidor web** deberá atender a **dos tipos** de peticiones:
* Las **peticiones del usuario**, que serán páginas html, imágenes, etc.
* Las **peticiones de la aplicación**: serán datos (JSON)

El **protocolo** usado en ambos casos es **HTTP**

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S07/Images/ajax-01.svg)

Los datos se devuelven con **estructura**, y se usan formatos como **XML** o **JSON**. Originalmente AJAX estaba diseñado para trabajar con XML, sin embargo, actualmente se maneja con JSON. Es lo que haremos nosotros

La única diferencia entre las peticiones de usuario y de datos es que en las segundas se devuelve un **fichero JSON**, mientras que en las primeras será un **HTML** (que a su vez generarán peticiones de CSS, imágenes o javascript)

Para **implementar páginas con AJAX** hay que trabajar en ambos lados:

* **Servidor**: Hay que implementar puntos de entrada al servidor que provean de los servicios necesarios  
* **Cliente**: Hay que implementar un cliente js que se ejecute en el navegador y que realice las peticiones a estos servicios

## Servidor de datos JSON

En el **lado del servidor** debe haber unos recursos que permitan acceder a la **lectura de los datos** que requiera la aplicación. Para hacerlo más práctico vamos a trabajar con un ejemplo concreto: La lectura de los productos disponibles en mi tienda

El servidor de datos debe devolver en el **cuerpo** los datos en formato JSON, y asegurarse que la **cabecera** `Content-Type` es del tipo `application/json`

### Ejemplo 1: Servidor JSON de productos

Este servidor tiene el punto de acceso de datos **/productos** para devolver un Array con los **nombres** de **los productos disponibles** en la tienda. Cualquier otro punto de acceso hace que se devuelva una **página principal html**, para humanos

El fichero con lo datos es muy básico, para que el ejemplo sea sencillo. Lo nombramos **Ej-01.json**:

```json
[
    "FPGA-1", "RISC-V", "74LS00",
    "FPGA-2", "74ls01", "AVR",
    "Arduino-UNO"
]
```
Es un **Array** con los nombres de 7 productos de la tienda. En la aplicación real de la tiendas estos nombres estarán en la **base de datos**, que se leerá y se procesará para obtener el array con los nombres de los productos

El fichero HTML es **Ej-01.html**, y sólo está formado por un encabezado y dos párrafos. Contiene un enlace al recurso de datos (/productos)

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ejemplo 1</title>
</head>
<body>
    <h2>Servidor JSON</h2>
    <p>Prueba de acceso a fichero JSON</p>
    <p>Accede al recurso <a href="/productos">/productos</a> para recibir 
    un objeto JSON con información sobre todos los productos disponibles
    en la tienda </p>
</body>
</html>
```

Este es el **javascript** del **servidor**

* Fichero: **Ej-01.js**

```js
//-- Servidor JSON

const http = require('http');
const fs = require('fs');
const PUERTO = 8080;

//-- Cargar pagina web principal
const MAIN = fs.readFileSync('Ej-01.html','utf-8');

//-- Leer fichero JSON con los productos
const PRODUCTOS_JSON = fs.readFileSync('Ej-01.json');

//-- SERVIDOR: Bucle principal de atención a clientes
const server = http.createServer((req, res) => {

    //-- Construir el objeto url con la url de la solicitud
    const myURL = new URL(req.url, 'http://' + req.headers['host']);  
  
    //-- Por defecto entregar página web principal
    let content_type = "text/html";
    let content = MAIN;
  
    if (myURL.pathname == '/productos') {
        content_type = "application/json";
        content = PRODUCTOS_JSON;
    }
  
    //-- Generar respuesta
    res.setHeader('Content-Type', content_type);
    res.write(content);
    res.end()
  
  });
  
  server.listen(PUERTO);
  console.log("Escuchando en puerto: " + PUERTO);
```

Lo probamos primero desde el navegador, conectándonos a su página principal `localhost:8080`

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S07/Images/servidor-json-01.png)

Ahora pinchamos en el **enlace** y vemos los **datos JSON**:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S07/Images/servidor-json-02.png)

¡Ya tenemos la parte del servidor lista! Desde cualquier cliente ya tenemos acceso a los productos de la tienda

También lo podemos probar desde **curl**:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S07/Images/servidor-json-03.png)

### Ejemplo 2: Servidor JSON con carga de ficheros JS

En este siguiente ejemplos vamos a asegurarnos que el servidor es capaz de entregar el cliente javascript pedido: **cliente-1.js** y que se ejecuta correctamente en el cliente

Este es el código del servidor:

```js
//-- Servidor JSON

const http = require('http');
const fs = require('fs');
const PUERTO = 8080;

//-- Cargar pagina web principal
const MAIN = fs.readFileSync('Ej-02.html','utf-8');

//-- Leer fichero JSON con los productos
const PRODUCTOS_JSON = fs.readFileSync('Ej-01.json');

//-- SERVIDOR: Bucle principal de atención a clientes
const server = http.createServer((req, res) => {

    //-- Construir el objeto url con la url de la solicitud
    const myURL = new URL(req.url, 'http://' + req.headers['host']);  
  
    //-- Por defecto entregar página web principal
    let content_type = "text/html";
    let content = MAIN;
  
    //-- Leer recurso y eliminar la / inicial
    let recurso = myURL.pathname;
    recurso = recurso.substr(1); 

    switch (recurso) {
        case 'productos':
            content_type = "application/json";
            content = PRODUCTOS_JSON;
            break;

        case 'cliente-1.js':
            //-- Leer fichero javascript
            console.log("recurso: " + recurso);
            fs.readFile(recurso, 'utf-8', (err,data) => {
                if (err) {
                    console.log("Error: " + err)
                    return;
                } else {
                  res.setHeader('Content-Type', 'application/javascript');
                  res.write(data);
                  res.end();
                }
            });
            
            return;
            break;
    }
  
    //-- Generar respuesta
    res.setHeader('Content-Type', content_type);
    res.write(content);
    res.end()
  
  });
  
  server.listen(PUERTO);
  console.log("Escuchando en puerto: " + PUERTO);
```
 
En el fichero html **Ej-02.html** añadimos un botón para usarlo desde Javascript, y que se añada el texto "Hola desde JS!" en el párrafo identificado como **display**. Se carga el fichero **cliente-1.js**

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <script src="cliente-1.js" defer></script>
    <title>Ejemplo 2</title>
</head>
<body>
    <h2>Servidor JSON</h2>
    <p>Prueba de acceso a fichero JSON</p>
    <p>Accede al recurso <a href="/productos">/productos</a> para recibir 
    un objeto JSON con información sobre todos los productos disponibles
    en la tienda </p>
    <p>Botón de prueba: <button id="boton_test">Test JS</button></p>
    <h2>Mensaje desde Javascript:</h2>
    <p id="display"></p>
</body>
</html>
```

Este es el fichero **cliente-1.js** que se ejecuta en el navegador cliente:

```js
console.log("Ejecutando Javascript...");

const display = document.getElementById("display");
const boton_test = document.getElementById("boton_test");

boton_test.onclick = ()=> {
    display.innerHTML+="<p>Hola desde JS!</p>";
}
```

En esta **animación** se muestra su funcionamiento:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S07/Images/Ej-01-anim-1.gif)

Repasemos **todo lo que ha ocurrido** cuando desde el navegador accedemos a nuestro servidor:

1. En el servidor se ejecuta el fichero **Ej-2.js**
2. El navegador hace una petición GET para obtener la página principal: **Ej-2.html**
3. El navegador hace otra petición get para obtener el fichero javascript **cliente-1.js**
4. El navegador ejecuta el fichero Javascript. Si el usuario pulsa el botón, el Javascript toma el control e imprime en el párrafo el mensaje "Hola desde JS!"
5. Si el usuario pulsa en **/productos** se hace una petición GET y se obtiene el fichero JSON con la lista de productos

## Cliente AJAX

Nuestros programas javascript que se ejecutan en el navegador del cliente realizan peticiones de datos al servidor utilizando la **API XMLHttpRequest**

### XMLHttpRequest

Esta API está disponible en los navegadores a través del **método XMLHttpRequest** del objeto **window**. Alguno de los métodos de interés son:

* **Métodos**:
  * **open(método, url, asíncrono)**: Configurar la petición
  * **send()**: Enviar la petición
* **Propiedades**:
  * **onreadystatechange**: Evento que se emite cuando hay algún cambio en el estado de la petición, una vez lanzada
  * **readyState**: Estado de la petición:
    * **0**: **Sin inicializar**. Objeto creado pero no inicializado (no se ha llamado a open())
    * **1**: **Loading**: Objeto creado e inicializado, pero no se ha enviado la petición todavía (no se ha llamado a send())
    * **2**: **Loaded**: Se ha llamado al método send, pero todavía no están disponibles los datos
    * **3**: **Interactive**: Se ha recibido parte de los datos, pero no todos todavía
    * **4**: Completed: Todos los datos recibidos. La información está disponible en la propiedad **ResponseText**
  * **responseText**: El cuerpo del mensaje HTTP con la respuesta
  * **status**: Código de respuesta del mensaje HTTP
  * **statusText**: Mensaje textual asociado al código de respuesta del mensaje HTTP

### Pasos para realizar la petición AJAX

1. **Crear un objeto XMLHttpRequest** 

```js
const m = new XMLHttpRequest();
```

2. **Establecer la función de retrollamada** asociada al evento de cambio de estado. Tendrá esta forma:

```js
m.onreadystatechange = () => {

  //-- Hay un cambio de estado en la peticion
  //-- Típicamente sólo estremos interesados en lo que ha ocurrido
  //-- cuando se complete
  if (m.readyState==4) {
    //-- Peticion completada
    //...procesar la respuesta
  }
}
```
3. **Enviar la petición al servidor**. Se hace en dos paso. Primero llamando a open() y luego a send()

```js
//-- Configurar la petición
m.open("GET", "/recurso", true);

//-- Enviar la peticion
m.send();
```

El último parámetro de open() indica si la petición es **asíncrona** (true) o **síncrona** (false). Típicamente se usará la asíncrona. Si se usa la síncrona el navegador se queda **bloqueado** hasta que se reciba la respuesta del servidor

4. **Procesar la respuesta**, si es correcta. Dentro de la función de retrollamada se hace el procesamiento. Antes de analizar la respuesta hay que verificar si el servidor ha respondido con un OK:

```js
//-- Funcion de retrollamada de la peticion
m.onreadystatechange = () => {

  //-- Peticion completa
  if (m.readyState==4) {

    //-- El mensaje recibido es ok
    if (m.status == 200) {
      //-- Procesar la respuesta
      //-- que se encuentra en m.responseText
      //-- ....
     }
  }
}
```

### Ejemplo 3: Mi primera petición AJAX

El objetivo ahora es conseguir **recibir** ese **array de productos** en un programa javascript que se ejecuta en el **navegador**. Esto lo logramos mediante nuestra primera **petición AJAX**. El array que está en el servidor, queremos que se **transfiera** a un **array en el cliente.**

 El javascript cliente se llama desde la **página HTML** principal, y nos lo envía el servidor. Por ello, lo primero es tener un **servidor** capaz de atender la petición de **3 objetos** al menos: la **página principal** HTML (al acceder al recurso /), el **fichero javascript** (que lo pide automáticamente el navegador al leer el HTML) y finalmente los **datos JSON** (recurso /pedidos), que los pide la **aplicación cliente**

#### El servidor: Ej-03.js

Este es el **servidor** de prueba. Es muy básico y limitado, sólo lo usaremos para hacer esta prueba y comprobar las peticiones AJAX. Sólo tiene implementado el acceso a estos tres recursos: 

* **recurso** `/`: Página principal. Se lee inicialmente del fichero **Ej-03.html** 
* **/cliente-2.js**: Programa cliente en javascript que se ejecuta en el navegador. Es el que implementa la petición AJAX al servidor
* **/pedidos** : devuelve un fichero JSON con el listado de todos los productos de mi base de datos (Se lee del fichero Ej-01.json)

Si se le solicita un recurso que no es ninguno de los anteriores, devuelve una **página de error**, que se carga inicialmente desde el fichero **error_page.html**

* Fichero **Ej-03.js**:

```js
//-- Servidor JSON

const http = require('http');
const fs = require('fs');
const PUERTO = 8080;

//-- Cargar la Página de error
const ERROR = fs.readFileSync('error_page.html');

//-- Cargar pagina web principal
const MAIN = fs.readFileSync('Ej-03.html','utf-8');

//-- Leer fichero JSON con los productos
const PRODUCTOS_JSON = fs.readFileSync('Ej-01.json');

//-- SERVIDOR: Bucle principal de atención a clientes
const server = http.createServer((req, res) => {

    //-- Construir el objeto url con la url de la solicitud
    const myURL = new URL(req.url, 'http://' + req.headers['host']);  
  
    //-- Variables para el mensaje de respuesta
    let content_type = "text/html";
    let content = "";
  
    //-- Leer recurso y eliminar la / inicial
    let recurso = myURL.pathname;
    recurso = recurso.substr(1); 

    switch (recurso) {
        case '':
            console.log("Main page");
            content = MAIN;
            break;

        case 'productos':
            console.log("Peticion de Productos!")
            content_type = "application/json";
            content = PRODUCTOS_JSON;
            break;

        case 'cliente-2.js':
            //-- Leer fichero javascript
            console.log("recurso: " + recurso);
            fs.readFile(recurso, 'utf-8', (err,data) => {
                if (err) {
                    console.log("Error: " + err)
                    return;
                } else {
                  res.setHeader('Content-Type', 'application/javascript');
                  res.write(data);
                  res.end();
                }
            });
            
            return;
            break;

            //-- Si no es ninguna de las anteriores devolver mensaje de error
        default:
            res.setHeader('Content-Type','text/html');
            res.statusCode = 404;
            res.write(ERROR);
            res.end();
            return;
    }
  
    //-- Generar respuesta
    res.setHeader('Content-Type', content_type);
    res.write(content);
    res.end()
  
  });
  
  server.listen(PUERTO);
  console.log("Escuchando en puerto: " + PUERTO);
```

#### Páginas estáticas: Principal y de error

* Fichero: **error_page.html**

Aquí está implementada la página de error, que se carga al arrancar el servidor

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Error</title>
</head>
<body>
    <h1>ERROR 404: Página no encontrada</h1>
</body>
</html>
```

* Fichero: **Ej-03.html**

Esta es la **página principal**. En ella se especifica que se cargue el fichero javascript en el cliente (cliente-2.js). Al finalizar la carga de la página se comienza a ejecutar el fichero **cliente-2.js**

Además del botón **Test-JS** del ejemplo anterior, se ha añadido uno nuevo: **Ver productos** que es el que lanza la petición AJAX e imprime los resultados en un contenedor `<div>`

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <script src="cliente-2.js" defer></script>
    <title>Ejemplo 3</title>
</head>
<body>
    <h2>Ej 3: Servidor JSON</h2>
    <p>Prueba de acceso a ficheros JSON</p>
    <p>Accede al recurso manualmente <a href="/productos">/productos</a> para recibir 
    un objeto JSON con información sobre todos los productos disponibles
    en la tienda </p>
    <p>Botón de prueba: <button id="boton_test">Test JS</button></p>
    <h2>Mensaje desde Javascript:</h2>
    <p id="display1"> -> </p>
    <p>Botón para realizar peticion Ajax: <button id="boton_ajax">Ver productos</button></p>
    <div id="display2"></div>
</body>
</html>
```

#### Cliente javascript: client-2.js

Este es el **cliente** que corre en el **navegador**. Atiende a **dos botones**. Uno que simplemente es para hacer una prueba (igual que el ejemplo 2) y otro que es el que realiza la **petición AJAX** para obtener el **listado de productos** del servidor 

Si la petición AJAX falla, se saca un **mensaje de error**. El error en la petición puede ocurrir porque el servidor esté caido o porque tengamos una errata en el nombre del recurso a pedir en la petición

Si todo ha ido bien, se lee el contenido en JSON y se crea el objeto **productos** que es un array con todos los productos. Lo recorremos utilizando un **bucle for** para imprmir sus nombres en el display html

```js
console.log("Ejecutando Javascript...");

//-- Elementos HTML para mostrar informacion
const display1 = document.getElementById("display1");
const display2 = document.getElementById("display2");

//-- Botones
const boton_test = document.getElementById("boton_test");
const boton_ajax = document.getElementById("boton_ajax");

//-- Retrollamada del boton de Test-JS
boton_test.onclick = ()=> {
    display1.innerHTML+="<p>Hola desde JS!</p>";
}

//-- Retrollamda del boton de Ver productos
boton_ajax.onclick = () => {
    
    display2.innerHTML+="<p>Haciendo petición...</p>\n";

    //-- Crear objeto para hacer peticiones AJAX
    const m = new XMLHttpRequest();

    //-- Función de callback que se invoca cuando
    //-- hay cambios de estado en la petición
    m.onreadystatechange = () => {

        //-- Petición enviada y recibida. Todo OK!
        if (m.readyState==4) {

            console.log("Peticion completada");
            console.log("status: " + m.status);

            //-- Solo la procesamos si la respuesta es correcta
            if (m.status==200) {

                //-- La respuesta es un objeto JSON
                let productos = JSON.parse(m.responseText)

                //-- Meter el resultado en un párrafo html
                display2.innerHTML += "<p>";

                //--Recorrer los productos del objeto JSON
                for (let i=0; i < productos.length; i++) {

                    //-- Añadir cada producto al párrafo de visualización
                    display2.innerHTML += productos[i];

                    //-- Separamos los productos por ',''
                    if (i < productos.length-1) {
                    display2.innerHTML += ', ';
                    }
                }

                //-- Cerrar el párrafo
                display2.innerHTML += "</p>"

            } else {
                //-- Hay un error en la petición
                //-- Lo notificamos en la consola y en la propia web
                console.log("Error en la petición: " + m.status + " " + m.statusText);
                display2.innerHTML += '<p>ERROR</p>'
            }
        }
    }

    //-- Configurar la petición
    m.open("GET","/productos", true);

    //-- Enviar la petición!
    m.send();
}
```
#### Probándolo todo

Primero **arrancamos** el servidor:

```
$ node Ej-03.js
Escuchando en puerto: 8080
```

Ahora desde el **navegador** nos conectamos a la **página principal**

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S07/Images/test-ajax-01.png)

En la consola vemos la petición de la página principal (main page) y luego la del **cliente-2.js**. Este javascript se ha ejecutado, y en la consola vemos el mensaje: `Ejecutando Javascript`. El mensaje de error rojo que se ve en la consola es debido a la solicitud del favicon.ico. Lo ignoramos

Al apretar el botón **Test JS** vemos el mensaje `Hola Desde JS!`

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S07/Images/test-ajax-02.png)

Ahora pinchamos en el botón de **Ver productos**.  En la consola vemos que el servidor ha recibido la petición. Y en la consola del navegador vemos el cliente que ha recibido todo correctamente. En la página web aparece la lista de los productos

![](https://github.com/myTeachingURJC/2020-2021-LTAW/blob/main/S07/Images/test-ajax-03.png)

Si volvemos a apretar en el botón de **Ver productos** se realiza otra petición

![](https://github.com/myTeachingURJC/2020-2021-LTAW/blob/main/S07/Images/test-ajax-04.png)

En esta animación se muestra el funcionamiento. Al final se cierra el servidor y la petición falla

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S07/Images/test-ajax-05.gif)

### Ejemplo 4: Petición AJAX con paso de parámetros

-------------------

### Ejemplo 3: Petición AJAX con parámetros

Por último nos queda por aprender cómo hacer una **petición AJAX** pasando **parámetros**. Es muy fácil. En el **cliente** sólo hay que añadir los parámetros en la URL de la petición. Por ejemplo:

```javascript
//-- Configurar la petición
    m.open("GET","http://localhost:8080/myquery?param1=hola&param2=wei", true);
```

**Los parámetros** se añaden como **parte del recurso**. Al final se añade el **símbolo ?**, que separa el nombre de los parámetros. Cada parámetros es una cadena de la forma **nombre=valor**. Los parámetros se separan mediante el **símbolo &**

En este ejemplo estamos pasando los parámetros **param1** y **param2**, con los valores **hola** y **wei** respectivamente

En el servidor, al atender al **recurso /myquery** podemos obtener los parámetros así:

```javascript
  //-- Acceso al recurso JSON
    case "/myquery":

      //-- Leer los parámetros recibidos en la peticion
      const params = q.query;

      //-- No hacemos nada con ellos, simplemente los mostramos en
      //-- la consola
      console.log("Parametros: " +params.param1 + ' y ' + params.param2);
```

En este servidor NO hacemos nada con los parámetros, simplemente los **mostramos en la consola**

Al **probar** el nuevo servidor obtendremos esto:

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L08/ajax-07.png)

En la **consola** nos aparecerá:

```
Petición: /myquery
Parametros: hola y wei
```

## Búsqueda de productos con autocompletado

Ya tenemos todo listo para **implementar** la última parte de la práctica 3: **Búsquedas con autocompletado**. Igual que hemos hecho con las otras partes, la idea es **aprender los mecanismos** usando **ejemplos muy simplificados** (a.k.a cutres)

En esta **animación** se muestra la idea de lo que se quiere implementar. En la tienda debe haber una **página para hacer las búsquedas**. En ella habrá una **caja de texto** donde escribir la cadena de búsqueda. Según se vayan escribiendo caracteres, en la parte inferior nos saldrán **los productos** que empiezan por las letras que hemos **introducido**

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L08/ajax-08.gif)

Según se **pulsan teclas**, se realizan **peticiones AJAX** al sevidor y se van **obteniendo los nombres** de los productos que empiezan por la **cadena tecleadas**

Con la información que tienes ya puedes **implementarlo en tu tienda**, sin embargo, tienes que **pensar cómo hacerlo** y **buscar qué métodos** hay disponibles tanto para trabajar con **cadenas** como con los **arrays de javascript**

Aquí tienes algunas indicaciones:

* En el **servidor** deberás implementar una **petición AJAX** que acepte como argumento la **cadena de búsqueda**
* El **servidor** leerá esta cadena de búsqueda y generará un **array nuevo** con los **resultados de esta búsqueda**. Para ello recorre el array de productos y añade los productos que cumplan esa condición, en el nuevo array. Deberás buscar qué métodos hay disponibles para **insertar** en los arrays y encontrar **subcadenas dentro de cadenas**
* El **servidor** devolverá este nuevo array en **formato JSON** al cliente (claro, es una petición AJAX)
* El **cliente** deberá incorporar una **caja de texto** (elemento de tipo input) y configurar el **evento** correspondiente para que se ejecute una **función de retrollamada** cada vez que se **introduce un carácter** en esta caja de texto (deberás leer documentación y buscarlo)
* Desde esta **función de retrollamada** se obtiene **la subcadena de búsqueda** y se hace la **petición AJAX** al servidor
* El **array recibido** del servidor se muestra en un **párrafo** debajo de la caja de texto



# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Créditos

* Imagen de la llave: By Fleshgrinder - Own work, Public Domain, https://commons.wikimedia.org/w/index.php?curid=36442019

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Using XMLHttpRequest](https://developer.mozilla.org/es/docs/Web/API/XMLHttpRequest/Using_XMLHttpRequest) (MDN Wed Boc))  
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)
