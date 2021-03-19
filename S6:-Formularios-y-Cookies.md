![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S06/Portada/Portada.png)

# Sesión 6: Formularios y Cookies
* **Tiempo**: 2h (50 + 50min)
* **Fecha**: Lunes, 22-Marzo-2021 
* **Objetivos de la sesión**:
  * TODO

## Contenido

* [Introducción](#introducci%C3%B3n)  
* [Intercambio de datos entre cliente y servidor](#intercambio-de-datos-entre-cliente-y-servidor)  
* [Formularios Web](#formularios-web)  
  * [URLs asociadas a los formularios](#urls-asociadas-a-los-formularios)  
  * [Formulario Hola mundo](#formulario-hola-mundo)  
* TODO
* [Autor](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)


## Introducción

Estudiaremos **dos mecanismos** de **intercambio de información** entre el cliente y el servidor: **formularios** y **cookies**. Con los **formularios** el cliente envía información al servidor a través de los **parámetros de la URL** o bien en el **cuerpo** del mensaje. Con las **Cookies** el intercambio de información se hace en las **cabeceras**

## Intercambio de datos entre cliente y servidor

Repasemos los **mecanismos de interecambio de datos** entre el cliente y servidor. Lo realizan a través de los **mensajes del protocolo HTTP**. Recordemos que hay dos: **mensajes de respuesta** y **mensajes de solicitud**. Ambos mensajes tiene una **línea de comienzo**, **cabeceras** y **cuerpo**

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S06/Images/intro-01.svg)

Los datos del **cliente al servidor** se envían de **tres formas** diferentes:

* **Método GET**: A través de los parámetros de la URL. Ej. http://localhost:8080/recurso?campo1=valor&campo2=valor
* **Método POST**: A través del cuerpo (además de poder enviar también información extra por los parámetros de la URL)
* **Cabeceras**: A través de las cabeceras

Los datos del **servidor al cliente** se reciben de dos formas:

* A través del cuerpo
* A través de las cabeceras

Mediante los **formularios web**, el cliente envía información al servidor mediante los métodos GET o POST. Y por tanto, los datos van bien en los **parámetros de la URL** o bien en el **cuerpo**

Mediante las **Cookies**, cliente y servidor intercambian información en ambos sentidos, a través de las **cabeceras**

## Formularios web

Los **formularios Web** son **elementos HTML** que permiten organizar la **entrada de datos** para el usuario y definir cómo se enviarán estos datos al servidor: qué método usar (Get o Post), a qué recurso del servidor acceder, qué nombres dar a los datos enviados...

### URLs asociadas a los formularios

Con los formularios hay **dos URLs** implicadas:

* **La URL del formulario**: Es donde se encuentra el fichero html con el formulario
* **La URL de procesamiento de datos**: Es la URL a la que **enviar** los datos al servidor

En este dibujo se muestra un ejemplo de funcionamiento. Supongamos que un usuario está en la página de una tienda. En un momento determinado ve un prodcuto que quiere comprar. Pincha en el botón de comprar. Esto es un **enlace a la URL del formulario**: una página web donde está el formulario para que introduzca los datos para formalizar la compra

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S06/Images/form-01.svg)

El usuario introduce los datos en las casillas del formulario que aparecen en la página y aprieta el **botón de enviar**. El navegador realiza una petición al servidor en la **URL de procesamiento de datos**. El servidor recibe los datos, los procesa y genera una **página web de respuesta** con el resultado

### Formulario hola mundo

Para practicar usaremos un **formulario muy simple**, que sólo tiene dos **campo de texto** y un **botón de envío**. El **fichero HTML** lo almacenamos en el fichero **form1.html**. Es el siguiente:

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Formulario</title>
</head>
<body>
    <form action="/procesar" method="get">
        Nombre:
        <input type="text" name="nombre"/>
        <p></p>
        Apellidos:
        <input type="text" name="apellidos" />
        <p></p>
          <input type="submit" value="Enviar"/>
    </form>
</body>
</html>
```

Si vemos la página desde el **navegador** nos saldrá esto:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S06/Images/form-02.png)

Las entradas se crean mediante la etiqueta **\<input\>**. Con el **atributo type** se define el tipo de entrada. En este caso estamos colocando tres entradas. Dos son de **tipo texto** (text), el **Nombre** y los **Apellidos**, y la otra es el **botón de envíar** (submit). Con el **atributo name** establecemos el nombre de la entrada, y será lo que el formulario enviará. En este formulario las dos entradas de texto se llaman **nombre** y **apellidos**

En el caso del **botón de enviar**, el **atributo value** determina el **texto** que aparecerá sobre el botón. Cuando se pulse este botón, el navegador generará una petición de tipo **GET** en el recurso **/procesar** del servidor. Esto se ha especificado en los atributios **method** y **action** del formulario

---------------------------------------

### Ejemplo 2: Recibiendo datos en el servidor

Usaremos el **formulario Hola mundo** para enviar una **cadena de texto** al **servidor**. El servidor leerá el texto recibido y generará un **mensaje de respuesta** con la cadena recibida (sin procesar). Simplemente para ver cómo los datos han viajado del cliente al servidor, y de vuelta al cliente

En vez de leer el formulario del fichero .html, lo incluimos directamente en una variable en node (por simplicidad del ejemplo). El ejemplo en node.js es este:

```js
//-- Puerto donde recibir las peticiones
const PUERTO = 8080;

//-- Modulos a usar
const http = require('http');
const url = require('url');


//-- Funcion para atender a una Peticion
//-- req: Mensaje de solicitud
//-- res: Mensaje de respuesta
function peticion(req, res) {

  //-- Mostrar en la consola el recurso al que se accede
  const q = url.parse(req.url, true);
  console.log("Petición: " + q.pathname)

  //-- Segun el recurso al que se accede
  switch (q.pathname) {

    //-- Pagina principal
    case "/":
      content = `
        <!DOCTYPE html>
        <html lang="es">
          <head>
            <meta charset="utf-8">
            <title>FORM 1</title>
          </head>
          <body>
            <form action="/myform" method="post">
              Nombre:
              <input type="text" name="Nombre"/> <br />
              <input type="submit" value="Enviar"/>
            </form>
          </body>
        </html>
      `
      res.statusCode = 200;
      break;

      //-- Pagina de acceso
      case "/myform":

        if (req.method === 'POST') {
          // Handle post info...

          var content = `
          <!DOCTYPE html>
          <html lang="es">
            <head>
              <meta charset="utf-8">
              <title>FORM 1</title>
            </head>
            <body>
              <p>Recibido: `

          req.on('data', chunk => {
              //-- Leer los datos (convertir el buffer a cadena)
              data = chunk.toString();

              //-- Añadir los datos a la respuesta
              content += data;

              //-- Fin del mensaje. Enlace al formulario
              content += `
                  </p>
                  <a href="/">[Formulario]</a>
                </body>
              </html>
              `
              //-- Mostrar los datos en la consola del servidor
              console.log("Datos recibidos: " + data)
              res.statusCode = 200;
           });

           req.on('end', ()=> {
             //-- Generar el mensaje de respuesta
             res.setHeader('Content-Type', 'text/html')
             res.write(content);
             res.end();
           })
           return
        }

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

**Arrancamos** el servidor y lanzamos la **petición** de la página principal. En la **consola** nos aparecerá lo siguiente:

```
$ node form-1.js 
Servidor LISTO!
Escuchando en puerto: 8080
Petición: /
Petición: /favicon.ico
```

Y en el **navegador** veremos la página del formulario:

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L07/form-01.png)

Introducimos un valor (por ejemplo Testing...) y pinchamos en el **botón de Enviar**. El navegador cambiará a URL **http://localhost:8080/myform**. En la consola veremos este mensaje:

```
$ node form-1.js 
Servidor LISTO!
Escuchando en puerto: 8080
Petición: /
Petición: /favicon.ico
Petición: /myform
Datos recibidos: Nombre=Testing...
Petición: /favicon.ico
```

La cadena que se ha recibido del servidor es **Nombre=Testing**, donde **Nombre** es el texto que hemos puesto en el **atributo name** de la entrada de texto, y **Testing...** es el texto que hemos introducido

En el navegador vemos la **página HTML** con la respuesta, donde también aparece la **cadena recibida**: Nombre=Testing. Es responsabilidad del servidor **analizar la cadena** recibida (parsing) y **separarla** en sus campos. En este ejemplo NO se ha hecho

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L07/form-02.png)

En esta **animación** se muestra su funcionamiento

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L07-Practica-3/form-04.gif)

**Analicemos** el código. Cuando se realiza la petició de la página principal (/) se genera una página html al vuelo, con el formulario "hola mundo"

Cuando el usuario ha rellenado la entrada de texto y pulsado en el botón de envío, se invoca el recurso **/myform**. En el código se comprueba primero que se ha recibido una **solicitud** de tipo **POST**:

```javascript
    case "/myform":

      if (req.method === 'POST') {
        // ...
```
En la **variable content** se sitúa la primera parte del HTML de respuesta a enviar. Para leer la información recibida en el **cuerpo**, se usa este código:

```javascript
    req.on('data', chunk => {
        //-- Leer los datos (convertir el buffer a cadena)
        data = chunk.toString();

        //-- Añadir los datos a la respuesta
        content += data;

        //-- Fin del mensaje. Enlace al formulario
        content += `
            </p>
              <a href="/">[Formulario]</a>
              </body>
          </html>
            `
        //-- Mostrar los datos en la consola del servidor
        console.log("Datos recibidos: " + data)
        res.statusCode = 200;
     });
```

Javascript es un lenguaje **orientado a eventos**. Con la instrucción **req.on()** se está estableciendo la **función de retrollamada** para el evento de llegada de datos en el cuerpo, y se le pasa como parámetro el buffer con los datos. Estos datos se convierten a **tipo cadena** y se insertan en la variable con el HTML

Mediante **req.on('end', ...)** generamos el mensaje de respuesta, una vez que se ha terminado de procesar el mensaje de solicitud

## Actividades NO guiadas

Con los **ejemplos** que hemos visto en **esta sesión** ya puedes hacer las dos primeras partes de la práctica: El **carrito de la compra** y el **formulario de compra**

* Comienza haciendo un **sistema de registro**: El usuario debe pinchar en un enlace para acceder. Esto se podría hacer también con formularios (enviando el login y password). Sin embargo lo haremos como en el ejemplo 1: Simplemente generando una cookie con nombre conocido, para simplificar

* Implementa el **carrito de la compra**. Cada vez que se pulse el botón de añadir un producto al carrito, se generará una cookie en la que se añade el producto

* Implementa el **formulario de compra**. Al acceder a la página, el servidor sabrá los productos que se quieren comprar porque tiene acceso al carrito. Al enviar los datos del formulario el servidor generará una página indicando todo lo que se ha comprado y confirando los datos recibidos


# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces


* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)
