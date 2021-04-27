![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L09/Portada/Portada.png)

# Sesión Laboratorio 9: Práctica 3-1

* **Tiempo**: 2h
* **Fecha**: Martes, 27 de Abril de 2021
* **Objetivos de la sesión**: 
  * Enunciado práctica 3
  * Practicar con websockets usando la biblioteca socket.io

## Contenido 

* [Introducción](#introducci%C3%B3n)
* [Práctica 3 (ESPECIFICACIONES)](#pr%C3%A1ctica-3-especifiaciones)  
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

En esta práctica vamos a programar una **aplicación Web de Chat**, utilizando **websockets** a través de la biblioteca **Socket.io**

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L09/Images/Chat-01.png)

Este es el chat que realizó [Maria Guadaño](https://github.com/mariagn95/2019-2020-LTAW-Practicas/tree/master/P4) en el curso 2019-2020

## Práctica 3 (ESPECIFIACIONES)

Hacer una aplicación Web de Chat, en el que múltiples usuarios puedan hablar entre sí a través del **Navegador**. La aplicación consiste en un programa servidor hecho en node.js, al que se conectan los clientes desde los navegadores. Cada vez que un usuario se conecte al servidor se le enviará un **mensaje de bienvenida**, que sólo él verá, y aunciará al resto de participantes que se ha conectado alguien nuevo

Para el **intercambio de datos** entre los clientes y el servidor se utilizará la biblioteca **socket.io**. Además, la aplicación web se desarrollará utilizando el paquete **express** de Node

Cada mensaje enviado por uno de los participantes será visible para el resto. El servidor se encargará de esta tarea. Además, el servidor responderá a estos comandos especiales. La respuesta sólo la verá el cliente que haya enviado el comando (El resto NO lo verán)

* **/help**: Mostrará una lista con todos los comandos soportados
* **/list**: Devolverá el número de usuarios conectados
* **/hello**: El servidor nos devolverá el saludo
* **/date**: Nos devolverá la fecha

Cuando el servidor detecta que llega un mensaje que empieza por el carácter '/', lo interpretará como un comando y lo procesará (pero no lo enviará al resto de usuarios del chat). El resto de mensjaes que no sean comandos sí los re-enviará a los participantes del chat

Debes hacer una **documentación técnica** y un **manual de usuario**, ambos en markdown en la wiki de la práctica P3. Si haces mejoras, índicalas explícitamente en la documentación

### Mejoras

Puedes incluir las mejoras que consideres (¡Imaginación al poder!). No olvides indicarlas en la documentación. Algunas propuestas de mejoras:

* Incluir sonidos cuando se reciben mensajes
* Permitir que los usuarios tengan nicknames
* Añadir la funcionalidad de "El usuario x está escribiendo..."
* Mostrar los usuarios que están conectados
* Mensajes directos entre usuarios

## Actividades NO guiadas

Para desarrollar esta práctica se proponen los siguientes ejercicios:

### Ejercicio 1
 
  Haz los ejemplos del 1 al 6 de Websockets, que se mostrarón en la [Sesión 9 de teoría](https://github.com/myTeachingURJC/2020-2021-LTAW/wiki/S9:-Websockets). Súbelos al repo de la práctica P3, en la carpeta S9. con estos ejemplos te familiarizadas con los Websockets en general

### Ejercicio 2

  Haz los ejemplos del 7 al 9 de la [Sesión 9 de teoría](https://github.com/myTeachingURJC/2020-2021-LTAW/wiki/S9:-Websockets). Con ellos aprenderás a poner en marcha y utilizar la biblioteca Socket.io. Y además tendrás listo un pequeño Mini-chat. Súbelos a la carpeta P3/S9

### Ejercicio 3

  Piensa sobre cómo implementar el resto de funcionalidad pedida

## Resumen de tareas a realizar

- [ ] Ejercicios 1-6 de la [Sesión 9 de teoría](https://github.com/myTeachingURJC/2020-2021-LTAW/wiki/S9:-Websockets). Súbdelos a la carpeta P3/S9
- [ ] Ejercicios 7-9 de la [Sesión 9 de teoría](https://github.com/myTeachingURJC/2020-2021-LTAW/wiki/S9:-Websockets). Súbdelos a la carpeta P3/S9
- [ ] Piensa sobre tu práctica. Implementa lo que falta

## Conclusiones

Tras finalizar la práctica P3-1, deberías saber lo siguiente:

* Comunicar un cliente y un servidor a través de Websockets
* Tener claro el funcionamiento del chat
* Saber poner en marcha y manejar la bilioteca Socket.io tanto en el cliente como en el servidor

# Autores

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)
* [Jose María Cañas](https://gsyc.urjc.es/jmplaza/)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)
