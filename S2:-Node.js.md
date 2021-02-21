![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S02/Portada/Portada.png)

# Sesión 2: Node.js

* **Tiempo**: 2h (50 + 50min)
* **Fecha**: Lunes, 22-Febrero-2021 
* **Objetivos de la sesión**:
  * TODO

## Contenido

* [Servidor Web](#servidor-web)
* [¡Node.js al rescate!](#nodejs-al-rescate)  
* [Ejercicios](#ejercicios)
  * [Ejercicio 1](#ejercicio-1)
  * [Ejercicio 2](#ejercicio-2)  
  * [Ejercicio 3](#ejercicio-3)  
  * [Ejercicio 4](#ejercicio-4)  
  * [Ejercicio 5](#ejercicio-5)  
* [Autor](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)


## Servidor Web

Un **servidor web** es una aplicación que procesa **peticiones HTTP** y genera sus correspondientes **respuestas**. Es decir, que los clientes le piden "cosas" al servidor, y este se las da (si las tiene). En caso de no poder atender a la solicitud se devuelve un código de error

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S02/webserver-01.png)

Hay **3 operaciones** que realiza el servidor:

* **Procesar la petición HTTP** (¿Qué me piden?). Debe **analizar** el mensaje de solicitud recibido, y obtener el **nombre del recurso** que le están pidiendo
* **Obtener el recurso**. A partir del **nombre del recurso** el servidor debe obtenerlo. Este recurso puede ser una **página web** contenida en un **fichero**, una **imagen**, un **vídeo**, etc. Típicamente los recursos se encontrarán almacenados en el **disco duro**. El servidor tendrá que acceder al **sistema de ficheros** de la máquina para obtenerlo
* **Generar el mensaje de respuesta** y **enviarlo de vuelta** al cliente. Este mensaje se debe construir según la especificación indicada en HTTP. Habrá que incluir las **cabeceras necesarias**, el estado de la petición (ok, error, etc...) y la información pedida en el cuerpo del mensaje

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S02/webserver-02.png)

Aunque para entender el funcionamiento estamos utilizando **1 cliente**, en realidad un **servidor real** debe atender **miles o decenas de miles de peticiones** de clientes. Y esto es lo que hace que implementar un servidor sea complicado

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S02/webserver-03.png)

Los clientes con.... **¡¡Un enjambre!!** 😱️ 😱️

## ¡Node.js al rescate!

Para lograr que la **programación de los servidores web** sea más sencilla y sobre todo, **escalable**, nació [Node.js](https://nodejs.org/es/). No sólo sirve para servidores web, sino para **programas de red**, que puedan ser **altamente escalables**. Actualmente lo están usando en producción empresas como **Amazon**, **Netflix** o **Paypal**

**Características**:

* **Software libre**
* **Multiplataforma**
* Las aplicaciones se programan en **Javascript**
* Paradigma de **programación asíncrona**: Permite tener una mejor respuesta en las aplicaciones y reduce el tiempo de espera del cliente
* Arquitectura orientada a **eventos**: La programación asíncrona se implementa mediante **funciones de callback()**
* [Motor V8](https://es.wikipedia.org/wiki/V8_(Ingenieria_JavaScript)) de Google: Es el mismo motor javascript usado en Chrome. Permite que usemos el **mismo código javascript** tanto en el **cliente** como en el **servidor**


TODO

(Apartado:protoclo http: Resumen)

(Node.js: nos da la infraestrucgtura para poder construir un servidor web y realizar el procesado fácilmente)

Node.js es un entorno en tiempo de ejecución multiplataforma, de código abierto, para la capa del servidor (pero no limitándose a ello) basado en el lenguaje de programación JavaScript, asíncrono, con E/S de datos en una arquitectura orientada a eventos y basado en el motor V8 de Google. Fue creado con el enfoque de ser útil en la creación de programas de red altamente escalables, como por ejemplo, servidores web.4​ Fue creado por Ryan Dahl en 2009 y su evolución está apadrinada por la empresa Joyent, que además tiene contratado a Dahl en plantilla.5​ 

## Funcionamiento node.js

* Asíncrono: lanzamiento de tareas en paralelo
* Funciones de callback

## Servidor web

* Código de un server inicial....
* Demo de su funcionamiento
* Demo desde el tlf. móvil...

## Módulos de node.js

Sistema de ficheros, http....

## Paquetes: npm



## Ejercicios

TODO

### Ejercicio 1


### Ejercicio 2

### Ejercicio 3

### Ejercicio 4

### Ejercicio 5


# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Lenguaje de marcado](https://es.wikipedia.org/wiki/Lenguaje_de_marcado). Wikipedia
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)
