![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S03/Portada/Portada.png)

# Sesión 3: Node.js. Módulos

* **Tiempo**: 2h (50 + 50min)
* **Fecha**: Lunes, 1-Marzo-2021 
* **Objetivos de la sesión**:
  * TODO

## Contenido

* [Módulo http](#m%C3%B3dulo-http)  
  * [Mensajes de solicitud](#mensajes-de-solicitud)  
    * [Ejemplo 1: Servidor que muestra el mensaje de solicitud](#ejemplo-1-servidor-que-muestra-el-mensaje-de-solicitud)
* TODO
* [Autor](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)


## Introducción

TODO

## Módulo http

El [módulo http](https://nodejs.org/docs/latest-v14.x/api/http.html#http_http) de nodejs nos permite implementar **clientes** y **servidores**. Contiene dos **clases** muy importantes para gestionar los **mensajes de solicitud** y de **respusta**

* [http.IncomingMessage](https://nodejs.org/docs/latest-v14.x/api/http.html#http_class_http_incomingmessage): Para trabajar con los **mensajes de solicitud** del prototoclo **http**
* [http.ServerResponse](http.ServerResponse): Para trabajar con los **mensajes de respuesta** del protocolo **http**

Para **acceder** a todos los elementos del módulo http, utilizamos esta línea al comienzo de nuestro programas en node.js:

```node
const http = require('http');
```

### Mensajes de solicitud

Los **mensajes de solicitud** son **objetos** que pertenecen a la **clase** [http.IncomingMessage](https://nodejs.org/docs/latest-v14.x/api/http.html#http_class_http_incomingmessage). Al recibir un **mensaje de solicitud**, el **módulo http** nos da **acceso al objeto** que contiene el mensaje. Tìpicamente este objeto los llamamos **req**

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S03/http-req-01.svg)

El **acceso** a cada parte del mensaje se realiza mediante estos **métodos**:

* **req.method**: El tipo de solicitud: "GET, POST, HEAD..."
* **req.url**: El nombre del recurso solicitudad. El símbolo "/" significa el recurso raiz
* **req.httpVersion**: Versión del protocolo HTTP usado por el cliente
* **req.headers**: Objeto que contiene todas las cabeceras. Se accede al valor de las cabeceras usando su nombre:
  * `req.headers[Nombre];`

Los datos del cuerpo llegan a través de un [stream de entrada](https://nodejs.org/docs/latest-v14.x/api/stream.html#stream_stream). Los streams son objetos de node.js que nos permite enviar y recibir datos.

El **evento 'data'** se activa cuando hay datos pendientes de leer del cuerpo. Cuando ya se han leido dodos los datos del cuerpo, o bien se trata de un cuerpo sin datos, se activa el evento **'end'**

Utilizaremos la funciones de retrollamadas que se ejecutarán, si es necesario, cuando ocurran esos eventos:

* `req.on('data', callback1)`: Se llama a la función de retrollamada cuando hay datos disponibles en el cuerpo para ser leidos
* `req.on('end', callback2)`: Se llama a la función de retrollamada cuando se ha terminado de leer el mensaje de solicitud completo: no hay más datos en el cuerpo

#### Ejemplo 1: Servidor que muestra el mensaje de solicitud

TODO

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Documentación de Node.js. Muchos ejemplos](https://nodejs.dev/learn)
* [Lenguaje de marcado](https://es.wikipedia.org/wiki/Lenguaje_de_marcado). Wikipedia
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)
