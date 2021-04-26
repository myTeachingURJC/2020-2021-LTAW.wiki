![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L09/Portada/Portada.png)

# Sesión Laboratorio 9: Práctica 3-1

* **Tiempo**: 2h
* **Fecha**: Martes, 27 de Abril de 2021
* **Objetivos de la sesión**: 
  * Enunciado práctica 3
  * Practicar con websockets usando la biblioteca socket.io

## Contenido 

* [Introducción](#introducci%C3%B3n)
* [Práctica 2 (ESPECIFICACIONES)](#pr%C3%A1ctica-2-especifiaciones)  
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


TODO

## Práctica 3 (ESPECIFIACIONES)

Hacer un chat en el que múltiples usuarios puedan hablar entre sí. Primero hay que lanzar el servidor (hecho con node) al que se conectarán los usuarios. Cada vez que un usuario se conecte el servidor le enviará un mensaje de Bienvenida, y anunciará al resto de participantes que se ha conectado alguien nuevo

La conexión al servidor será a través del navegador. Una vez conectado el servidor devuelve la página html y los ficheros javascript y de estilo necesarios

El servidor, además, responderá a estos comandos:

    /help: Mostrará una lista con todos los comandos soportados
    /list: Devolverá el número de usuarios conectados
    /hello: El servidor nos devolverá el saludo
    /date: Nos devolverá la fecha

Cuando el servidor detecta que llega un mensaje que empieza por el carácter '/', lo interpretará como un comando y lo procesará (pero no lo enviará al resto de usuarios del chat). El resto de mensjaes que no sean comandos sí los re-enviará a los participantes del chat

Debes hacer una **documentación técnica** y un **manual de usuario**, ambos en markdown en la wiki de la práctica P2. Si haces mejoras, índicalas explícitamente en la documentación

### Mejoras


## Actividades NO guiadas


## Resumen de tareas a realizar

- [ ] Haz 

## Conclusiones

Tras finalizar la práctica P3-1, deberías saber lo siguiente:

* Comunicar un cliente y un servidor a través de Websockets
* Tener claro el funcionamiento del chat

# Autores

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)
* [Jose María Cañas](https://gsyc.urjc.es/jmplaza/)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)
