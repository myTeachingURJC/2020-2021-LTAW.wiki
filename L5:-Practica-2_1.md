![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L05/Portada/Portada.png)

# Sesión Laboratorio 3: Práctica 1-1

* **Tiempo**: 2h
* **Fecha**: Martes, 16 de Febrero de 2021
* **Objetivos de la sesión**: 
  * Enunciado práctica 2
  * Practicar con JSON
  * Aprender a utilizar los paquetes de Node: NPM

## Contenido 

* [Introducción](#introducci%C3%B3n)
* [Práctica 2 (ESPECIFICACIONES)](#pr%C3%A1ctica-2-especifiaciones)  
  * [Base de datos en fichero JSON](#base-de-datos-en-fichero-json)  
  * [Front-end](#front-end)  
  * [Mejoras](#mejoras)  
  * [Usuarios](#usuarios)  
  * [Login](#login)  
  * [Carrito de la compra](#carrito-de-la-compra)  
  * [Procesamiento de la compra](#procesamiento-de-la-compra)  
  * [Búsqueda con autocompletado](#b%C3%BAsqueda-con-autocompletado)  
  * [Mejoras](#mejoras)  
* [Puesta en marcha de nodejs](#puesta-en-marcha-de-nodejs)  
* [Actividades NO guiadas](#actividades-no-guiadas)  
  * [Ejercicio 1](#ejercicio-1)
  * [Ejercicio 2](#ejercicio-2)
  * [Ejercicio 3](#ejercicio-3)
  * [Ejercicio 4](#ejercicio-4)
* [Resumen de tareas a realizar](#resumen-de-tareas-a-realizar)  
* [Conclusiones](#conclusiones)  
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

En la **práctica 1** hemos aprendido a hacer un **servidor web básico** con node.js, y hemos creado una **tienda con páginas estáticas** para comprobar que funciona correctamente

En la **práctica 2** vamos a añadir **mecanismos** que permitan una **interacción entre el cliente** y **el servidor**. Las páginas que nos devuelva el servidor será dinámicas, y contendrán información obtenida al vuelo

Ampliaremos nuestra tienda para incluir **registro de usuarios**, **carrito de la compra**, **búsqueda con autocompletado** y el **procesamiento de la compra**. Todo ello programado usando node.js

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L05/intro-01.png)

Esta es la captura de la tienda realizada por [Felicidad Abad](https://github.com/felicidadaqm) en el curso 2019-2020

## Práctica 2 (ESPECIFIACIONES)

Ampliar la **tienda on-line** de la práctica 1 para incluir las nuevas características que se indican en los siguientes apartados. Debes hacer una **documentación técnica** y un **manual de usuario**, ambos en markdown en la wiki de la práctica P2

### Base de datos en fichero JSON

La tienda deberá tener una **base de datos** implementada en el fichero **tienda.json**. Debe contener los siguientes **datos**:

* **Usuarios**: Todos los usuarios registrados en la tienda. Debe haber al menos dos: el usuario **root** y un **usuario normal**. Cada usuario tiene un **nombre** (el que se usa para el login), un **nombre real** y una **dirección de correo**

* **Productos**: Todos los productos disponibles en la tienda. Para cada producto, al menos se deberá tener la siguiente información: **nombre**, **descripción**, **precio** y cantidad en **stock**

* **Pedidos**: Registro de los pedidos realizados. Cada pedido contiene la siguiente información: nombre de usuario, dirección de envío, numero de la tarjeta y cada uno de los productos comprados con su cantidad

### Front-end

La tienda deberá tener al menos una **página principal** donde se muestren todos los productos disponibles (Al menos debe haber 3 productos). Cada producto tendrá su **propia página** donde aparecerá toda su información (que se leerá de la base de datos) y un botón para añadir al carrito de la compra

Deberá tener una página para hacer el **login** del usuario, y otra para hacer el **procesamiento del pedido**

### Usuarios

En la tienda debe haber al menos **dos usuarios**: **root** y **otro**, que ya están **previamente registrados** y son los que usaremos para las pruebas. La **primera vez **que te conectas la tienda mostrará su **página principal**, donde estará la opción de acceder a tu cuenta (login). Si no has accedido a tu cuenta no podrás realizar ninguna compra, aunque sí navegador por ella de forma anónima

### Login

El **acceso a tu cuenta** se hará mediante una opción disponible en la página principal. Al acceder a esa opción se pedirá que introduzcas el **nombre del usuario**. Si el usuario es correcto, aparecerá la página principal y se te indicará que estás conectado como el usuario tal (por simplicidad el acceso será sólo con el nombre del usuario. Pedir un password se deja como mejora)

### Carrito de la compra

Se implementará un carrito de la compra donde se irán añadiendo todos los productos. Para simplificar, no habrá opción de quitar del carrito

### Procesamiento de la compra

Una vez que el usuario ya ha metido productos en el carrito, pinchará en una opción para **finalizar la compra**. La tienda mostrará una página con el **contenido actual del carrito** y  un **formulario** para solicituar al usuario los siguientes **datos adicionales**: **dirección de envío** y **número de tarjeta** para realizar el pago. Una vez introducidos, la tienda **confirmará** que el pedido se ha realizado y **almacenará** este pedido en la **base de datos** (fichero tienda.json)

### Búsqueda con autocompletado

La página principal debe ofrecer la opción de buscar un producto mediante una **caja de búsqueda**. Al escribir 3 ó más caracteres, aparecerá un **menú desplegable** con las opciones posibles. Al apretar el botón de buscar se enviará esta inforamción, y el servidor devolverá una página con información sobre el producto (o ir directamente a la página del producto)


### Mejoras

Puedes incluir las **mejoras** que quieras, tanto a nivel de **front-end** como de **back-end**. Deberás indicar explícitamente en la documentación exactamente qué mejoras has hecho

Estas son algunas propuestas de mejoras:

* **Autenticación con usuario y password**. Dentro del fichero tienda.json se deberá incluir un campo nuevo con la clase (por simplicidad pondremos la clave en texto plano). Al pinchan en login nos pedirá el usuario y el password. Sólo podremos acceder si son válidos

* **Listado de pedidos pendientes**: El usuario root tendrá la opción de poder ver los pedidos que hay pendientes

* **Gestor para introducir productos nuevos**. Permitir que el usuario root pueda añadir nuevos productos mediante un formulario. Al crear uno nuevo se guardará en el base de datos

----------------------------------------------------

## Puesta en marcha de Nodejs

**Instala** nodejs en tus sistema operativo favorito. Puedes **descargarlo** desde [la web de nodejs](https://nodejs.org). La **versión** que utilizaremos será la última estable: **14.15.5**

Desde **Ubuntu 20.04** lo puedes instalar con los siguientes comandos:

* Instalar *curl*:

```
sudo apt install curl
```

* Instala *Nodejs*:

```
curl -fsSL https://deb.nodesource.com/setup_14.x | sudo -E bash -
sudo apt-get install -y nodejs
```

Esto se bajará el **script de configuración** y te instalará la **última vesión estable**

Una vez instalado comprueba que tienes la **versión correcta** y que se puede ejecutar bien desde el **terminal de VSCode**. Abre el terminal en la carptea P1 (botón derecho, open in Integrated terminal) y ejecuta este comando:

```
node -v
```

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L03/intro-02.png)

Si te sale la versión es que todo está funcionando correctamente y ¡lo tienes listo para trabajar! 😀️

## Actividades NO guiadas

Ya tienes las especificaiones de la práctica, por lo que la puedes ir desarrollando por tu cuenta. Para practicas y aprender node.js se sugiero que realices los siguientes ejercicios. Si los haces, sitúalos dentro de la **carptea P1/S2**

### Ejercicio 1: Javascript

Prueba todos los programas en javascript descrito en la sesión de teoría: [Recordando javascript](https://github.com/myTeachingURJC/2020-2021-LTAW/wiki/S2:-Node.js#recordando-javascript). Ejecútalos desde el terminal de VSCode, usando node. Estúdialos y asegúrate de que comprendes su funcionamiento

### Ejercicio 2: Temporizadores

Prueba el ejemplo de uso de los temporizadores de la sesión de teoría: [Temporizadores](https://github.com/myTeachingURJC/2020-2021-LTAW/wiki/S2:-Node.js#temporizadores). Asegúrate de que comprendes su funcionamiento

### Ejercicio 3: Servidores web Hola mundo

Prueba los ejemplos de servidores web descrito en la sesión de teoría: [Servidores web Hola mundo](https://github.com/myTeachingURJC/2020-2021-LTAW/wiki/S2:-Node.js#servidores-web-hola-mundo). Empieza por el 1, y sigue consecutivamente hasta llegar al servidor 5. Analiza qué cambios se han hecho al pasar de un servidor a otro, para comprender bien todos los detalles

Cuando llegues al servidor 5, pruébalo también desde el teléfono móvil

### Ejercicio 4: Analiza los mensajes de solicitud y respuesta http

Usa el servidor 5 para analizar los mensajes de solicitud y respuesta con la herramienta Network del navegador

## Resumen de tareas a realizar

- [ ] Instala node 14.5.5
- [ ] Prueba los ejemplos de repaso de javascript
- [ ] Prueba el ejemplo del temporizador
- [ ] Prueba los ejemplos de servidores web, desde el 1 hasta el 5
- [ ] Usa la herramienta Network del navegador

## Conclusiones

Tras finalizar la práctica P1-1, deberías saber lo siguiente:

* Ejecutar programas en nodejs
* Entender el servidor web básico (servidor-5)
* Saber analizar las peticiones y respuestas usando la herramienta network del navegador

# Autores

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)
* [Jose María Cañas](https://gsyc.urjc.es/jmplaza/)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)
