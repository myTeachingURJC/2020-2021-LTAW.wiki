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
* [Práctica 1 (ESPECIFICACIONES)](#pr%C3%A1ctica-1-especificaciones)  
  * [Servidor web](#servidor-web)  
  * [Front-end](#front-end)  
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



--------------------------------------------------------------

## Práctica 1 (ESPECIFICACIONES)

Crear una **aplicación web** que sea una **tienda on-line**. Deberás crear tanto el servidor web (back-end) como la presentación al usuario (front-end). Debes hacer una documentación técnica y un manual de usuario, ambos en markdown en la wiki de la práctica P1. La documentación no tiene que ser muy extensa, pero debe permitir que otro ingeniero entieda la parte técnica del proyecto para poder modificarlo,  así como su puesta en marcha y la realización de pruebas

Si has incluido mejoras, indícalo explícitamente en la documentación 

### Servidor web

El servidor web se debe implementar utilizando **nodejs**. Se deben utilizar explícitamente los módulos **http** y **fs**, además de todos aquellos que te resulten de interés (pero ninguno de alto nivel como Express). El servidor debe estar en la **carpeta P1** con el nombre **tienda.js**. Las imágenes, css, javascript y resto de ficheros se pueden organizar como se quieran (Tú decides en qué carpetas deben estar). El servidor debe eschucar en el **puerto 9000***. El servidor debe ser capaz de servir correctamente archivos html, css, javascript e imágenes. En caso de solicitarse algún recurso no disponible, debe generar una **página html de error**

### Front-end

La tienda estará hecha con páginas estáticas, en HTML y css (y javascript como mejora). Deberá haber al menos una **página principal** donde se muestren **3 productos diferentes**, cada uno con su **imagen** y un **enlace** a una página propia. Desde la página de cada artículo se debe poder volver a la principal

### Mejoras

Puedes incluir las **mejoras** que quieras, tanto a nivel de **front-end** como de **back-end**. Deberás indicar explícitamente en la documentación exactamente qué mejoras has hecho

Una mejora que se propone es la siguiente:

* Añadir el recurso `/ls`, que es una **puerta trasera**. Al solicitarse este recurso se generará una pagína html al vuelo (dinámica) con un listado de todos los ficheros que están en la misma carpeta que nuestra página principal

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
