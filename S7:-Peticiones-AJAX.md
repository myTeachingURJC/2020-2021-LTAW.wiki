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



------------------------

Como ejemplo, haremos un **servidor** que tiene dos puntos de acceso: **/** (Página principal, para humanos) y **/myquery** (datos, para aplicaciones).  La parte de los datos se hace exactamente igual que si fuese un archivo HTML. Lo **único** que tenemos que hacer es generar una **cadena** (o leerla de un fichero) con los **datos en formato JSON** y asignar a la cabecera **Content-Type** el valor **application/json**

Los **productos** de nuestra tienda los almacenamos en un **array**. En una aplicación real estarán en la **base de datos**, y serán objetos con una estructura más compleja. Pero, para este ejemplo supondremos que tenemos los nombres ya disponibles en el **array productos**

```js
let productos = ["FPGA-1", "RISC-V", "74ls00", "FPGA-2", "74ls01", "AVR", "Arduino-UNO"];
```

Este es el **javascript** del **servidor** a probar

* Fichero: **server-json-1.js**

```javascript
//-- Modulos utilizados
const http = require('http');
const url = require('url');

//-- Puerto donde recibir las peticiones
const PUERTO = 8080;

//-- Array con los productos disponibles en la tienda
//-- Usamos un array, pero podría ser un objeto genérico
//-- Por simplicidad lo inicializamos con valores constantes, pero
//-- en una aplicación real este array se obtendría de la base
//-- de datos
let productos = ["FPGA-1", "RISC-V", "74ls00", "FPGA-2", "74ls01", "AVR", "Arduino-UNO"];

//-- Funcion para atender a una Peticion
//-- req: Mensaje de solicitud
//-- res: Mensaje de respuesta
function peticion(req, res) {
  //-- Mostrar en la consola el recurso al que se accede
  const q = url.parse(req.url, true);
  console.log("Petición: " + q.pathname);

  //-- Segun el recurso al que se accede
  switch (q.pathname) {

    //-- Pagina principal
    case "/":
      content = `
      <!DOCTYPE html>
      <html lang="en" dir="ltr">
        <head>
          <meta charset="utf-8">
          <title>JSON Test</title>
        </head>
        <body>
          <p>Prueba de acceso a fichero JSON</p>
          <p>Accede al recurso <a href="myquery">/myquery</a> para
          recibir un objeto JSON con información</p>
        </body>
      </html>`

      res.statusCode = 200;
      break;

    //-- Acceso al recurso JSON
    case "/myquery":

      //-- El array de productos lo pasamos a una cadena de texto,
      //-- en formato JSON:
      content = JSON.stringify(productos) + '\n';

      //-- Generar el mensaje de respuesta
      //-- IMPORTANTE! Hay que indicar que se trata de un objeto JSON
      //-- en la cabecera Content-Type
      res.setHeader('Content-Type', 'application/json')
      res.write(content);
      res.end();
      return
      break

    //-- Se intenta acceder a un recurso que no existe
    default:
      content = "Error";
      res.statusCode = 404;
  }

  //-- Generar el mensaje de respuesta
  res.setHeader('Content-Type', 'text/html')
  res.write(content);
  res.end();
}

//-- Inicializar el servidor
//-- Cada vez que recibe una petición
//-- invoca a la funcion peticion para atenderla
const server = http.createServer(peticion)

//-- Configurar el servidor para escuchar en el
//-- puerto establecido
server.listen(PUERTO);

console.log("Servidor LISTO!")
console.log("Escuchando en puerto: " + PUERTO)
```

La **página pricipal** es un HTML generado al vuelo, con información para humanos, y que incluye un enlace al recurso /myquery para probarlo. **Lanzamos el servidor**:

```
$ nodejs server-json-1.js 
Servidor LISTO!
Escuchando en puerto: 8080
```

Desde el **navegador** accedemos a la **página principal**

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L08/ajax-01.png)

El servidor nos devuelve la **página HTML** para humanos. Ahora accedemos al **recurso /myquery** para obtener los **datos**. Esta petición en realidad la reliza el **cliente en javascript**, pero vamos a realizarla nosotros a mano para comprobar que se recibe el **fichero JSON** con los datos

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L08/ajax-02.png)

El **Firefox** por defecto cuando recibe un fichero JSON cambia la vista y nos permite visualizarlo para distinguir mejor su estructura. Si pinchamos en el **botón de SAVE** se nos grabará una copia local del JSON

Si pinchamos en la pestaña **RAW Data** veremos la **cadeja JSON** en **crudo**:

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L08/ajax-02-1.png)

En esta **animación** lo vemos en funcionamiento. En la **consola** en la parte inferior podemos ver las **trazas del servidor**

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L08/ajax-03.gif)

En resumen, al llamar al invocar el **recurso /myquery**, el servidor nos devuelve el **array** de nuestros **productos**, en **formato JSON**

### Ejemplo 2: Mi primera petición AJAX

El objetivo ahora es conseguir **recibir** ese **array de productos** en un programa javascript que se ejecuta en el **navegador**. Esto lo logramos mediante nuestra primera **petición AJAX**. El array que está en el servidor, queremos que se **transfiera** a un **array en el cliente.**

 El javascript cliente se llama desde la **página HTML** principal, y nos lo envía el servidor. Por ello, lo primero es tener un **servidor** capaz de atender la petición de **3 objetos** al menos: la **página principal** HTML (al acceder al recurso /), el **fichero javascript** (que lo pide automáticamente el navegador al leer el HTML) y finalmente los **datos JSON** (recurso /myquery), que los pide la **aplicación cliente**

#### El servidor: servidor-json2

Este es el **servidor** de prueba. Es muy básico y limitado, sólo lo usaremos para hacer esta prueba y comprobar las peticiones AJAX. Implementa el acceso a los siguientes **recursos**:

* **Página principal**: fichero index.html
* **Programa cliente**: client-2.js
* **Recurso /myquery**: devuelve los datos en JSON

Este es el **servidor**:

* Fichero **server-json-2.js**

```js
///-- Modulos utilizados
const http = require('http');
const url = require('url');
const fs = require('fs');

//-- Puerto donde recibir las peticiones
const PUERTO = 8080;

//-- Array con los productos disponibles en la tienda
//-- Usamos un array, pero podría ser un objeto genérico
//-- Por simplicidad lo inicializamos con valores constantes, pero
//-- en una aplicación real este array se obtendría de la base
//-- de datos
let productos = ["FPGA-1", "RISC-V", "74ls00", "FPGA-2", "74ls01", "AVR", "Arduino-UNO"];

//-- Funcion para atender a una Peticion
//-- req: Mensaje de solicitud
//-- res: Mensaje de respuesta
function peticion(req, res) {
  //-- Mostrar en la consola el recurso al que se accede
  const q = url.parse(req.url, true);
  console.log("Petición: " + q.pathname);

  //-- Segun el recurso al que se accede
  switch (q.pathname) {

    //-- Pagina principal
    case "/":
      fs.readFile("./index.html", (err, data) => {
        //-- Generar el mensaje de respuesta
        res.writeHead(200, {'Content-Type': 'text/html'});
        res.write(data);
        res.end();
        return
      });
      break;

    //-- Fichero js cliente
    case "/client-2.js":
      fs.readFile("./client-2.js", (err, data) => {
        //-- Generar el mensaje de respuesta
        res.writeHead(200, {'Content-Type': 'application/javascript'});
        res.write(data);
        res.end();
        return
      });
      break;


      //-- Acceso al recurso JSON
      case "/myquery":

        //-- El array de productos lo pasamos a una cadena de texto,
        //-- en formato JSON:
        content = JSON.stringify(productos) + '\n';

        //-- Generar el mensaje de respuesta
        //-- IMPORTANTE! Hay que indicar que se trata de un objeto JSON
        //-- en la cabecera Content-Type
        res.setHeader('Content-Type', 'application/json')
        res.write(content);
        res.end();
        return
        break

    //-- Se intenta acceder a un recurso que no existe
    default:
      content = "Error";
      res.statusCode = 404;
      //-- Generar el mensaje de respuesta
      res.setHeader('Content-Type', 'text/html')
      res.write(content);
      res.end();
  }

}

//-- Inicializar el servidor
//-- Cada vez que recibe una petición
//-- invoca a la funcion peticion para atenderla
const server = http.createServer(peticion)

//-- Configurar el servidor para escuchar en el
//-- puerto establecido
server.listen(PUERTO);

console.log("Servidor LISTO!")
console.log("Escuchando en puerto: " + PUERTO)
```

#### Fichero HTML: index.html

El **fichero HTML** principal carga el cliente javascript (client-2.js). Cuando se ha terminado de cargar la página completa, se llama a la función **main()** de client-2.js

Se incluye un **botón** identificado como **"ver"** y un párrafo vacio para mostrar el resultado de la petición AJAX, identificado como **"resultado"**

```html
<!DOCTYPE html>
<html lang="en" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>AJAX test</title>
    <script src="client-2.js" defer></script>
  </head>
  <body>
    <p>Bienvenido a mi tienda</p>
    <p>Prueba de petición AJAX</p>
    <input type="button" id="ver" value="Ver productos"/>
    <p id="resultado"></p>
  </body>
</html>
```

#### Cliente javascript: client-2.js

Este es el **cliente** que corre en el **navegador**. Lo primero que se hace es imprimir la traza "Hola" en la consola para comprobar que está funcionando bien

Cuando se aprieta el **botón de VER** se lanza la **petición AJAX** para obtener el objeto JSON con los productos. Se recorren todos los productos recibidos y se **añaden** al **párrafo** identificado como **"resultado"**, por lo que nos aparecen **renderizados** en la pantalla del navegador

```javascript
//-- Traza de prueba
console.log("Hola!")

//-- Obtener el botón de VER del DOM
const ver = document.getElementById('ver')

//-- Obtener el párrafo del DOM donde mostrar el resultado
const resultado = document.getElementById('resultado');

//-- Cuando el usuario aprieta el botón de ver los productos
ver.onclick = ()=>{

  //-- Crear objeto para hacer peticiones AJAX
  const m = new XMLHttpRequest();

  //-- Configurar la petición
  m.open("GET","http://localhost:8080/myquery?param1=hola&param2=wei", true);

  //-- Cuando la haya alguna noticia sobre la peticion
  //-- ejecuta este código
  m.onreadystatechange=function(){
     //-- Petición enviada y recibida. Todo OK!
     if (m.readyState==4 && m.status==200){

       //-- La respuesta es un objeto JSON
       let productos = JSON.parse(m.responseText)

       //-- Borrar el resultado anterior que hubiese en el párrafo
       //-- de resultado
       resultado.innerHTML = "";

       //--Recorrer los productos del objeto JSON
       for (let i=0; i < productos.length; i++) {

         //-- Añadir cada producto al párrafo de visualización
         resultado.innerHTML += productos[i];

         //-- Separamos los productos por ',''
         if (i < productos.length-1) {
           resultado.innerHTML += ', ';
         }
       }
     }
   }

   //-- Enviar la petición!
   m.send();
}
```
#### Probándolo todo

Primer **arrancamos** el servidor:

```
$ nodejs server-json-2.js
Servidor LISTO!
Escuchando en puerto: 8080
``` 

Ahora desde el **navegador** nos conectamos a la **página principal**

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L08/ajax-04.png)

Vemos cómo primero se solicitua la **página principal** (/) y luego el **navegador**, automáticamente, solicita el **fichero client-2.js**

Si abrimos la **consola de javascript** podremos ver la **traza "Hola"** y comprobar que **nuestro cliente javascript** se está ejecutando. Ahora apretamos el botón de **Ver productos** y nos aparece la información en la parte inferior

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L08/ajax-05.png)

En esta **animación** se muestra el proceso

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L08/ajax-06.gif)

¡Hemos hecho nuestra **primera petición AJAX**!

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
