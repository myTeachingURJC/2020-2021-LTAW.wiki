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



# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces


* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)
