![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S09/Portada/Portada.png)

# Sesión 9: Websockets
* **Tiempo**: 2h (50 + 50min)
* **Fecha**: Lunes, 26-Abril-2021 
* **Objetivos de la sesión**:
  * TODO

## Contenido

* [Introducción](#introducci%C3%B3n)  
* [Aplicaciones web en tiempo real](#aplicaciones-web-en-tiempo-real)  
  * [Arquitectura](#arquitectura)  
* [Intercambio de datos entre cliente JS y servidor](#intercambio-de-datos-entre-cliente-js-y-servidor)  
  * [Limitaciones de HTTP](#limitaciones-de-http)  
  * [Implementando las aplicaciones WEB en tiempo real con HTTP](#implementando-las-aplicaciones-web-en-tiempo-real-con-http)  
    * [Sondeo con Ajax (AJAX polling)](#sondeo-con-ajax-ajax-polling)  
    * [Sondeo Asíncrono](#sondeo-as%C3%ADncrono)  
    * [Eventos enviados por el servidor (SSE: Server Sent Events)](#eventos-enviados-por-el-servidor-sse-server-sent-events)  
    * [Conexión directa por TCP](#conexi%C3%B3n-directa-por-tcp)  
* [Websockets](#websockets)  
  * [Protocolo](#protocolo)  
  * [Ejemplos de tramas WebSockets](#ejemplos-de-tramas-websockets)  
  * [URI para WebSockets](#uri-para-websockets)  
  * [API Javascript](#api-javascript)   
  * [Pruebas desde la línea de comandos](#pruebas-desde-la-linea-de-comandos)  
    * [Utilidad wscat](#utilidad-wscat)  
    * [Ejemplo 1: Conexión al Websokect ws://echo.websocket.org](#ejemplo-1-conexi%C3%B3n-al-websocket-wsechowebsocketorg)  
    * [Ejemplo 2: Cliente y servidor websocket con wscat](#ejemplo-2-cliente-y-servidor-websocket-con-wscat)  
* TODO
* [Autor](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)


## Introducción

TODO

## Aplicaciones Web en tiempo real

¿Cómo podemos hacer **aplicaciones Web interactivas** en **tiempo real**? Ejemplos de estas aplicaciones serían:

* **Sistemas de monitorización**: Un servidor nos envía datos sobre el estado de lo que estamos monitorizando: alarmas, sensores, pacientes, máquinas, la bolsa...

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S09/Images/intro-01-monitorizacion.jpg)
(Fuente: [collectdViewer](http://bergmans.com/WebSocket/collectdViewer.html))

* **Chat Web**: Múltiples usuarios enviándose mensajes entre ellos, desde sus navegadores

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S09/Images/intro-02-chat.png)  

(Fuente: [Socket.io](https://socket.io/demos/chat/))  

* **Juegos multijugador**: Todos los juegadores ven en tiempo real lo que hacen los demás

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S09/Images/intro-03-juego.png)

(Fuente: [Dinahmoe-Plink](http://labs.dinahmoe.com/plink/))  

* **Pizarra interactiva multiusuario**: Todos los usuarios pueden pintar en la pizarra, y ven lo que el resto está dibujando

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S09/Images/intro-04-pizarra.png)  
(Fuente: [Socket.io](https://socket.io/demos/whiteboard/))  

### Arquitectura

**Todas** estas aplicaciones tienen una **arquitectura Cliente-servidor**. Hay un **servidor web** al que se conectan todos los clientes. Este servidor envía la **interfaz web** (html, css, imágenes, javascript...) a todos los clientes, mediante **HTTP**. Además, recopila la información que le envían los clientes y se la re-envía al resto de clientes

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S09/Images/intro-05-client-server-1.svg)

Es decir, este servidor contiene las **páginas** para los navegadores (humanos) y ofrece **datos** a las aplicaciones **javascript** que se ejecutan en los clientes. En cada cliente al menos habrá **dos agentes** intercambiando información con el servidor: El **navegador** y la **aplicación Javascript** (que se ejecuta dentro del navegador a su vez)

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S09/Images/intro-06-client-server-2.svg)

La clave está en el **intercambio de datos** entre la **aplicación JS** y el **servidor**

## Intercambio de datos entre Cliente JS y servidor

Con lo que conocemos hasta ahora, ¿Cómo podemos implementar este intercambio de datos entre la aplicación JS y el servidor?. Vamos a analizar las difernetes posibilidades. Como **ejemplo de aplicación** pensaremos en un **sistema web de Monitorización**. Queremos conocer periódicamente los datos de un sistema (temperatura, alarma, estado...)

Las **aplicaciones WEB** funcionan con el **protocolo HTTP**, que ya conocemos. Por debajo se usan **conexiones TCP**, y se usan los **puertos** estándares **80** y **443** (TLS)

### Limitaciones de HTTP

El **protocolo HTTP** estaba inicialmente pensado para solicitar **páginas web**. Si lo queremos utilizar para aplicaciones en tiempo real, como las indicadas anteriormente (monitorización, juegos multijugador...), presenta una serie de **limitaciones**:

* **Ciclos de Respuesta/Solicitud**.  Es un protocolo basado en Respuesta/Solicitud. **El servidor no hace nada activamente**. Espera a recibir peticiones y devolver respuestas. Si el servidor dispone de nueva información, **No se la puede entregar al cliente** hasta que éste no le haga **una petición**

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S09/Images/intro-07-client-server-3.svg)

* **HTTP es Half-dúplex**. El tráfico sólo fluye en una dirección cada vez. Bien del cliente al servidor (petición) o del servidor al cliente (respuesta). Pero **NO hay comunicación bidireccional simultánea** (Full-Duplex)

* **HTTP es un protocolo sin estado**: Cada petición es una **transacción independiente**, que no tiene relación con las anteriores. NO se **recuerda** nada de lo que ocurrió en el pasado. Por ello, se envía muchísima información redundante en cada respusta y solicitud (Por ejemplo: las cookies). Se envían todo el rato del cliente al servidor para indicar información de estado (quién soy, qué he comprado, cuándo me conecté por última vez...)

* **Alta sobrecarga**: En las **cabeceras de HTTP** va mucha información. Mucha más que los **datos útiles**. Ejemplo: Recepción de un dato para lectura de la temperatura (4 bytes): Las cabeceras puedes ocupar unos 800 bytes. Y típicamente con las cookies pueden llegar a los 2Kbytes. ¡¡Para recibir la temperatura (4 bytes) en total se intercambian más de 800 bytes!!

### Implementando las aplicaciones web en tiempo real con HTTP

OK. HTTP tiene muchas limitaciones. Aún así, ¿Qué opciones tenemos para implementar las aplicaciones web en tiempo real? ¿Lo podemos hacer?  
Sí, aunque no es ni mucho menos lo óptimo  

#### Sondeo con AJAX (Ajax polling)

Ya conocemos una manera en la que nuestros programas Javascript puede realizar **peticiones HTTP** de manera paralela a las que hace el navegador, utilizando **AJAX**. La técnica del **sondeo periódico** consiste en enviar peticiones HTTP regularmente del cliente al servidor

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S09/Images/http-01.svg)

Con esto se consigue "casi tiempo real"... pero a costa de **incrementar mucho** el **ancho de banda** usado

#### Sondeo Asíncrono

El **cliente** envía una **petición AJAX** al servidor, y se mantiene **abierta** hasta que **haya datos disponibles**. El **servidor** envía la **respuesta** al cliente. El cliente envía otra petición **inmeditamente**

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S09/Images/http-02.svg)

Se gasta menos ancho de banda ya que el servidor **sólo envía respuestas** cuando hay nuevos **datos disponibles**. La velocidad está **limitada** por el ciclo respuesta-petición-respuesta

### Eventos enviados por el servidor (SSE: Server Sent Events)

El estándar [Server-Sent Events](https://en.wikipedia.org/wiki/Server-sent_events) describe cómo los **servidores** pueden **enviar datos directamente al cliente**, una vez que se ha establecido la **conexión inicial**. El cliente envía un mensaje para establecer la conexión y a partir de ahí el servidor envía respuestas cada vez que tiene datos disponibles. Esta conexión permancece abierta. 

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S09/Images/http-03.svg)

Se utiliza para hacer *streaming*. El inconveniente es que la comunicación es **unidireccional**: del Servidor al Cliente. Nos servidría para **aplicaciones de monitorización**, donde el servidor envía constantemente el estado del objeto a monitorizar, pero **NO** para **aplicaciones interactivas** como *chats* o *juegos multijugador*, donde los clientes deben enviar información al servidor

### Conexión directa por TCP

**TCP** crea **canales de datos** entre dos **aplicaciones** situadas en **máquinas diferente**s en internet. Estos canales son **Full-duplex**. Una posibilidad es que los clientes se conecten al servidor por estos canales para el intercambio de datos. Habría que programarlo todo desde cero, pero es viable

¿Cuál es el inconveniente? Si bien esta solución funcionaría bien si estamos en nuestra propia red privada, no funcionaría en internet, ya que estas conexiones TCP se harían por **puertos NO estandarizados**. La web funciona con los **puertos 80** y **443** y por ello están siempre abiertos, sin embargo el resto de puertos, por razones de seguridad, están cerrados en los **proxies** y **firewalls**

## Websockets  

Todos los problemas anteriores se solucionan utilizando [WebSockets](https://es.wikipedia.org/wiki/WebSocket). Nos proporcionan un **canal de comunicación bidireccional** y **full-duplex** entre cliente y servidor 

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S09/Images/http-04.svg)

PERO sobre un **único Socket TCP**, que se **comparte** con el usado para el **contenido HTTP**. Por ello, **atraviesa** sin problemas los **Firewalls** y **proxies** 

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S09/Images/web-sockets-01.svg)

WebSockets ES UN **PROTOCOLO INDEPENDIENTE**, que utiliza el **mismo puerto HTTP** ya existente. El **servidor web** es el que diferencia entre **HTTP** o **websockets**, atendiendo los mensajes acorde al tipo. Pero para el resto de elementos (proxies, firewalls) son accesos Web normales

### Protocolo

**WebSockets** es un **protocolo independiente** que está **encima de TCP**. La **negociación inicial** (HandShake) se hace a través de **HTTP**. El **cliente** envía un **mensaje de Solicitud** en el que incorpora las cabeceras definidas en la negociación de WebSockets:

```
GET /mychat HTTP/1.1
Host: server.example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: x3JJHMbDL1EzLkh9GBhXDw==
Sec-WebSocket-Protocol: chat
Sec-WebSocket-Version: 13
Origin: http://example.com
```

Si el **servidor** soporta WebSockets, devolverá un **mensaje de respuesta** como el siguiente:

```
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: HSmrc0sMlYUkAGmm5OPpG2HaGWk=
Sec-WebSocket-Protocol: chat
```

El código de respuesta es **101**, que indica que se ha **actualizado** el protocolo a **Websockets**. Es decir, que a partir de ese momento se pueden ya se pueden **intercambiar datos** a través de **Websockets**. En este dibujo se muestra el funcionamiento

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S09/Images/web-sockets-02.svg)

Las **tramas del protocolo** WebSockets tienen esta estructura. ¡Sólo tienen una cabecera obligatoria de 2 bytes!

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S09/Images/web-sockets-03.svg)

La **longitud máxima** de datos a enviar es de **64GBytes**

### Ejemplos de tramas Websockets

En esta figura vemos algunos **ejemplos de tramas** en las que se envían mensajes de texto con los datos "Hello" (Ejemplos sacados del [RFC6455](https://tools.ietf.org/html/rfc6455)). La **primera trama** representa un **mensaje de texto** enviado del **Servidor** al **cliente**. El tamaño es de 5 bytes y como no está fragmentando el bit FIN está a '1' (es el último trozo)

La **segunda trama** es el mismo mensaje pero enviado desde el cliente al servidor. En esa dirección hay que aplicar una máscara de 32 bits (operador XOR) a los datos. Por eso los 5 bytes de los datos son diferentes a los de la trama anterior. Pero si se aplica la máscara se obtieene el mensaje "Hello"

La **última trama** es el mismo mensaje del ejemplo 1 pero fragmentado en dos tramas. En el primer fragmento se envía "Hel" y en el segundo "lo". Como va del servidor al cliente no hay máscara

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S09/Images/web-sockets-04.svg)

Con estos ejemplos nos damos cuenta de lo **cortas** que pueden ser las tramas. Esto mismo con el protocolo HTTP implicaría enviar muchísimos más bytes. Websockets es un protocolo **muy eficiente**

Aquí vemos más ejemplos. Las **tramas 4** y **5** se corresponden con tramas de tipo **Ping** y **Pong** respectivamente. La primera del servidor al cliente y la segunda es la respuesta del cliente al servidor, por lo que se usa la máscara

Las tramas **6** y **7** son mensajes Binarios de envío de datos desde el servidor al Cliente. En la primera se envían 256 bytes. El campo de longitud vale **0x7E** (126) lo que indica que la longitud se debe leer de los 2 siguientes bytes. La la segunda se envían 64KiB. Para ello hay que poner **0x7F** en el campo de la longitud y en los **8** siguientes bytes el **tamaño de los datos**

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S09/Images/web-sockets-05.svg)

### URI para Websockets

Para **denominar** los Websockets se utilizan dos protocolos nuevos: **ws://** y **wss://** (TSL). Esto nos permite nombrar los recursos para establecer las conexiones con Websockets. Por ejemplo:

```
ws://subdomain.examnple.com/some-endpoint
```

### API Javascript

La API de WebSocket está siendo normalizada por el W3C. 
https://developer.mozilla.org/es/docs/Web/API/WebSockets_API
https://developer.mozilla.org/en-US/docs/Web/API/WebSocket

### Pruebas desde la linea de comandos

Antes de empezar a hacer **programas** con los **websockets** vamos a realizar pruebas desde la **línea de comandos**. Esto nos servirá más adelante para **probar** nuestros **servidores de WebSockets** fácilmente

#### Utilidad wscat

El comando que utilizaremos para las pruebas es [wscat](https://www.npmjs.com/package/wscat), que nos permite enviar datos usando Websockets, así como recibirlos. Es un **paquete de node** que se puede instalar a través de **npm**:

```
npm install -g wscat
```

Hay que instalarlo con el flag `-g` para que se instale **globalmente** y poder usarlo como cualquier otro comando


#### Ejemplo 1: Conexión al websocket ws://echo.websocket.org 

Para probar que funciona correctamente el comando `wscat` vamos a conectarnos a este Websocket: `ws://echo.websocket.org`. Es un **servidor de Eco** alojado en la página [WebSocket.org](websocket.org). Todos los datos que reciba los enviará de vuelta. Este tipo de servidores son muy útiles para hacer pruebas

Nos **conectamos** con el siguiente **comando**:

```
wscat --slash -P -c ws://echo.websocket.org
```

Hemos usado los siguientes parámetros:

* `-P` : Imprimir una notificación cuando se recibe un mensaje **Ping** o **Pong**
* `--slash`: Permite enviar tramas de control de Websocket con `/ping`, `/pong` y `/close`
* `-c`: Configurar como cliente

Al ejecutarlo se **conecta al Websocket** y nos permite **enviar** los **mensajes de texto** que escribamos. Las notificaciones y mensajes recibidos se muestran en azul. En este **pantallazo** vemos un ejemplo de uso:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S09/Images/Ejemplos-01.png)

#### Ejemplo 2: Cliente y servidor Websocket con wscat

Desde un terminal lazamos un servidor de Websocket, llamando a `wscat` con el parámetro -l y el número de puerto:

```
wscat -l 8000
```

Desde otro terminal lanzamos el cliente:

```
wscat --slash -P -c localhost:8000
```

Al lanzaro se conecta al servidor y nos lo notifica. Ahora todo lo que escribamos en el cliente aparecerá en el servidor, y vice-versa. En esta animación lo vemos en funcionamiento:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S09/Images/Ejemplos-02.gif)

En este **pantallazo** se muestra toda la sesión de pruebas:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S09/Images/Ejemplos-03.png)


TODO

### Ejemplo 1: W3C API



TODO


* Esquema general de comunicación con websockets
* Websocket en cliente
* Websockets en servidor
* Ejemplos básicos
* Conexion
* Desconexión
* Incremento de contador en servidor

TODO

    allows for a persistent, full-duplex communication between a client and remote host.
HTML5
    defines a JavaScript API for the WebSocket protocol within the browser, allowing bi-directional communication between the browser and server.

* Comunicación de las webapps con el servidor en tiempo real
* HTTP se basa en solicitud-respuesta. ¿Cómo recibir datos en tiempo real? Monitorización
* Se puede hacer con polling (en AJAX)
* Válido para leer datos ocasionalmente
* No vale si:
  * Cliente tiene que enviar datos con mucha frecuencia
  * El servidor tiene que enviar datos sin esperar a una solicitud

* Otra forma: Long-polling: Sondeo largo
* Client sends AJAX request to server, server keeps request open until response available
* Client immediately sends another long-poll request after receiving response
* 
Works when:

    client needs to request one or a few pieces of data at a time
    server needs to send one or a few pieces of data occastionally


Falls short when:

    client needs to send data often
    client needs initiate and send data when available
    server needs to send data often

* Server Sents events:
* Client opens connection with server

Server sends data to client as it becomes available

* 
Works when:

    server needs to send data often
    browser support for WebSockets can't be relied upon

* 
Falls short when:

    client needs to send any data

* 

Client opens connection with server

Client and server send data to each other as data becomes available on either side

* 
Works when:

    server and/or client need to send data often
    browser support for WebSockets can be relied upon or fallbacks can be used

* Componentes websockets:
- 
    Initial handshake via HTTP
    → upgrade to WebSocket connection
* Request:

```
GET /mychat HTTP/1.1
Host: server.example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: x3JJHMbDL1EzLkh9GBhXDw==
Sec-WebSocket-Protocol: chat
Sec-WebSocket-Version: 13
Origin: http://example.com
```
* Response:

```
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: HSmrc0sMlYUkAGmm5OPpG2HaGWk=
Sec-WebSocket-Protocol: chat
```


* Full-duplex over TCP

Allows bi-directional communication over standard HTTP ports

(great for existing servers, proxies, and firewalls, which open 80 & 443)



URI structure

Defines new protocols, ws:// and wss:// for standard and secure WebSocket connections

Rest of WebSockets URI follows standard URI scheme

var connection = new WebSocket('ws://subdomain.examnple.com/some-endpoint')


* 
WebSocket events

connection.onopen = function(e) {
  console.log("Connected");
};

connection.onmessage = function(e) {
  console.log( "Received: " + e.data);
};

connection.onclose = function(e) {
  console.log("Connection closed");
};


* Socket.IO is awesome

Server and client-side implementation (for Node on server side)

Abstracts WebSocket communications to automatically fall back to flash streaming or long-polling when necessary (on either server or client)

Adds features like heartbeats, timeouts, and disconnection support not provided in WebSocket API 


Example real-world uses

    real-time chat application
    multi-player HTML5 game
    event-based in-page analytics
    more things

https://html5boilerplate.com/

Demo websockets:
https://github.com/JangoSteve/websockets-demo

https://en.wikipedia.org/wiki/WebSocket#WebSocket_protocol_handshake
https://os.alfajango.com/websockets-slides/#/12
https://socket.io/


Resources

    The WebSocket Protocol IETF draft
    About WebSockets via websocket.org
    WebSocket via Wikipedia
    Hypertext Transfer Protocol (HTTP) via Wikipedia
    Transmission Control Protocol (TCP) via Wikipedia
    Introduction to WebSockets: Bringing Sockets to the Web via html5rocks.com
    WebSocket Per-frame DEFLATE Extension via ietf.org
    WebSocket Multiplexing Extension via ietf.org
    Stream Updates with Server-Sent Events via html5rocks.com
    Comet via Wikipedia
    Differences between long-polling, WebSockets, Server-Sent events, and Comet via stackoverflow.com
    WebSocket Protocol Registries
    Socket.IO
    More demos via websocket.org
    SEM.js WebSockets event (this event)
    WebSockets Demo (for this presentation)



# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Créditos


# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Websocket.org](http://websocket.org/)
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)
