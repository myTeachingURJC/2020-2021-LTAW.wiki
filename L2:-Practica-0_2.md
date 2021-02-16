![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L02/Portada/Portada.png)

# Sesión Laboratorio 2: Práctica 0-2

* **Tiempo**: 2h
* **Fecha**: Martes, 16 de Febrero de 2021
* **Objetivos de la sesión**: 
  * Puesta en marcha de la wiki del repo de prácticas
  * Practicar con Markdown
  * Hacer la página de la wiki de la práctica 0
  * Seguir practicando con VSCode y Github

## Contenido 

* [Introducción](#introducci%C3%B3n)
  * [Documentación de las prácticas de LTAW](#documentaci%C3%B3n-de-las-pr%C3%A1cticas-de-ltaw)  
* [Enunciado práctica 0 (ESPECIFICACIONES)](#enunciado-pr%C3%A1ctica-0-especificaciones)
* [Elementos de un repositorio](#elementos-de-un-repositorio)  
* [Creando la wiki](#creando-la-wiki)  
* [Editando una página de la wiki](#editando-una-p%C3%A1gina-de-la-wiki)  
* [Historial de la wiki](#historial-de-la-wiki)  
* [Colocando una imagen de prueba](#colocando-una-imagen-de-prueba)  
* [Creando la plantilla de la barra lateral](#creando-la-plantilla-de-la-barra-lateral)  
* [Creando la plantilla para la práctica P0](#creando-la-plantilla-para-la-pr%C3%A1ctica-p0)  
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

Cualquier proyecto realizado en ingeniería tiene una parte muy importante: la **documentación**. La mayoría de las veces, la realizacion de una **buena documentación** requiere más tiempo que el propio proyecto

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L02/doc-01.jpg)

En un **primer nivel** diferenciamos **dos tipos** de documentación:

* **Documentación técnica** (Memoria del proyecto). Es información técnica, escrita por Ingenieros para Ingenieros. Se deben incluir todos los detalles técnicos necesarios para que otro ingeniero pueda entender nuestro trabajo y continuarlo

* **Manual de usuario**. Cómo se usa lo que hemos generado en el proyecto. Aquí por usuario nos referimos a la que **persona** que va a **usar nuestro diseño**. No para modificarlo, entenderlo o ampliarlo, sino sólo para usarlo. Este usuario puede a su ver ser otro ingeniero o persona que requiera de conocimientos técnicos. Por ejemplo, en el manual de usuario de un servidor web indicaremos cómo se hace para arrancarlo, paralo, configurarlo, etc.

En un **segundo nivel** está la documentación que amplía lo anterior con la idea de **formación**. Esta es una documentación más extensa y más elaborada para que otros aprendan: Tutoriales, vídeos, demostraciones, ejemplos de uso... ¡La documentación es infinita! 

### Documentación de las prácticas de LTAW

Cada **práctica de LTAW** es un **mini-proyecto**. Para poder realizarlo primero tendremos que aprender cosas, practicarlas, asimilarlas y después implementar el proyecto pedido. Y por supuesto, como todo proyecto, tendremos que **documentarlo**

La **documentación** la realizaremos en la **wiki de github** asociada a nuestro repositorio de prácticas (2020-2021-LTAW-Practicas), y la escribiremos usando **Markdown**

En esta **práctica 0-2** crearemos el **esqueleto de nuestra wiki** donde documentaremos cada una de las prácticas del curso. Sólo mirando esta wiki, cualquier ingeniero deberá entender vuestras prácticas, y ponerlas en marcha

## Enunciado Práctica 0 (ESPECIFICACIONES)

Crear la **wiki** asociada a tu repositorio **2020-2021-LTAW-Practicas**. La **página principal** de esta wiki deberá contener la siguiente información, divida en **apartados independientes**:

* **Portada** o cabecera general (para saber en qué lugar de la wiki estamos)
* **Índice de contenido**: Enlaces a las diferentes secciones de la página principal
* **Breve CV** sobre ti (no pongas datos personales), pero sí puedes poner enlaces a tus redes sociales u otras páginas personales
* **Descripción técnica** del equipo que estás usando para la realización de las prácticas: Hardware, S.O, periféricos...
* **Panel lateral índice**, desde el que se irán poniendo los enlaces a las documentaciones de las prácticas
* **Enlaces**: Recopilación de enlaces externos que consideres imporatntes, relacionados con la información contenida en esta página principal
* **Licencia**: Para indicar las condiciones de uso del material incluido en la documentación. (Ej. yo en mis documentaciones utilizo la licencia libre CC-By-SA)

La wiki se hará usando **Markdown**. La página principal deberá incluir los siguientes **elementos de Markdown**:

* Listas de items
* Encabezados al menos a 2 niveles
* Imágenes
* Enlaces
* Texto en negrita y en cursiva
* Al menos una tabla

Las **imágenes** usadas en la documentación de cada prácticas se situarán en la **carpeta wiki** que se creará dentro de cada práctica. Así, las imágenes a utilizar en la página principal de la wiki (que estamos creando en la práctica 0), estarán alojadas en la **carpeta P0/wiki**. Las de la práctica 1 estarán en **P1/wiki**, las de la 2 en **P2/wiki**, etc...

**TODAS las imágenes** usadas deben estar **alojadas en tu repositorio**

## Elementos de un repositorio

Si nos vamos a nuestro repositorio **2020-2021-LTAW-Practicas**, vemos las **carpetas** y **ficheros** disponibles. Pero en un repositorio de github hay **más elementos** que nos ayudan en nuestro **proyecto**. Los demos en la parte superior. Por defecto está activada la pestaña **Code** que nos da acceso a los ficheros

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L02/github-01.png)

Pero existen más elementos:

* **Issues**: Comentarios o problemas detectados por otras personas que usado mi proyecto. Se utilizan para dejar constancia de errores (bug), nuevas características a implementar, etc.
* **Pull request**: Contribuciones a tu proyecto. El propieratorio del repositorio evalúa estas aportaciones, y decide si integrarlas (Merge) o no en el proyecto principal 
* **Actions**: Automatización de tareas en el repo. Por ejemplo, cada vez que se hace un commit se puede configurar para que se analicen los ficheros aportados y comprobar si son correctos o tienen errores
* **Project**: Herramientas para planificar y organizar mejor tu proyecto
* **Wiki**: Documentación de tu proyecto
* **Security**: Políticas de seguridad
* **nsights**: Estadísticas de tu proyectos

En las prácticas de LTAW sólo utilizaremos la pestaña de **Código** (Code) y la de **documentación** (Wiki)

## Creando la wiki

Pinchamos en la pestaña **Wiki** del repositorio de prácticas. Nos aparecerá una pantalla como la siguiente:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L02/wiki-01.png)

Por defecto la wiki está desactivada, y sin ninguna página. Para **activarla** pinchamos el botón verde **Create the First page**:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L02/wiki-02.png)

Ya podemos introducir los datos de la nueva página. El título que tiene por defecto es **Home**. Lo podemos cambiar al que más nos guste (página principal, documentación, etc...)

Por defecto la página está configurada para admitir **markdown**, que es el que usaremos, pero son válidos otros formatos. En la parte central es donde introducimos el texto. Por defecto se ha inicializado con el mensaje **Welcome to the 2020-2021-LTAW-Practicas wiki!**

En la parte inferior podemos añadir (opcionalmente) **comentarios** a los cambios realizados. Pinchamos en el botón **Save Page** para crear y almacenar la página

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L02/wiki-03.png)

Nos aparece el aspecto actual de la página. En la parte superior del navegador tenemos la **URL completa** de nuestra **página principal de la wiki**. Esta es la dirección que utilizaremos para dar **acceso directo** a otras personas a nuestra **documentación**

La dirección de la wiki de mi repositorio de ejemplo es: [https://github.com/Obijuan/2020-2021-LTAW-Practicas/wiki](https://github.com/Obijuan/2020-2021-LTAW-Practicas/wiki)

En la parte superior derecha vemos que pone un "1" al lado de **Pages**. Esto nos indica que actualmente la wiki contiene sólo 1 página. Es la que acabamos de crear

## Editando una página de la wiki

Para **modificar** una página de la wiki pinchamos en el botón superior derecho que pone **Edit**. Vamos a editar nuestra página principal:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L02/wiki-04.png)

Al apretar el botón de **EDIT** entramos en el **modo edición** y podemos añadir más textos. Por defecto estamos en la pestaña que pone **Write**: modo de escritura

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L02/wiki-05.png)

En cualquier momento podemos pinchar en la **pestaña Preview** para ver una **previsualización** del texto markdown actual. Como de momento sólo hemos introducido texto normal, no notaremos mucha diferencia (salvo que en el modo de previsualización NO nos permite escribir)

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L02/wiki-06.png)

Volvemos a la pestaña **Write** para continuar escribiendo. Vamos a escribir un texto en **Negrita**. Ya hemos visto en la clase de teoría que para resaltar un texto en negrita utilizamos los **dos asterioscos** colocados delante y detrás de la frase a convertir en negrita: `**Texto en negrita**`

Github nos ofrece la posiblidad de hacerlo a través de la **interfaz web**, seleccionando el texto y pinchando en el botón **B**. Nos añade automáticamente los dos asteriscos. En esta **animación** se muestra el proceso: Se añade el texto en negrita, se previualiza y se vuelve al **modo write**:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L02/wiki-07.gif)

En la **barra de formato** tenemos más opciones: encabezados (h1, h2, h3), itálica, enlace, imágenes...

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L02/wiki-08.png)

Una vez terminada la edición, pinchamos en el botón de **Save Page**. Este es el aspecto actual de nuestra wiki:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L02/wiki-09.png)

## Historial de la wiki

Debajo del título (*Home* en mi caso) nos aparece el **número de ediciones** que hemos realizado hasta el momento: 2. Si pinchamos en ese enlace vemos el **historial de la wiki**: todos los cambios que se han realizado hasta llegar a la versión actual

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L02/wiki-10-rev-01.png)

En la **izquierda** están los comentarios de los cambios (por defecto, nos añade un nombre si nosotros no hemos escrito ningún comentario). En la derecha aparece un **código** que enlaza a la wiki que había en esa versión. Vamos a pinchar para ver **cómo estaba**:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L02/wiki-10-rev-02.png)

En la **URL** que aparece en el navegador podemos ver si estamos accediendo a la última versión o bien a alguna anterior. Por ejemplo, la URL de la primera versión es:

[https://github.com/Obijuan/2020-2021-LTAW-Practicas/wiki/Home/1f5040f8fa9ca26267918372c438c90c12a8d633](https://github.com/Obijuan/2020-2021-LTAW-Practicas/wiki/Home/1f5040f8fa9ca26267918372c438c90c12a8d633)

Mientras que la **última versión** de la **página principal** estará siempre en esta URL:

[https://github.com/Obijuan/2020-2021-LTAW-Practicas/wiki](https://github.com/Obijuan/2020-2021-LTAW-Practicas/wiki)
 
## Colocando una imagen de prueba

Las imágenes en la wiki se añaden en **dos pasos**:

* **Paso 1**: Subir la imagen a tu repositorio
* **Paso 2**: Enlazar la imagen usando markdown desde la wiki

Como ejemplo de colocar una imagen en la wiki utilizaremos la que ya hemos previamente subido en el [Ejercicio 2 de la Sesión L1](https://github.com/myTeachingURJC/2020-2021-LTAW/wiki/L1:-Practica-0#ejercicio-2) de laboratorio: [Ejercicio2-img1.gif](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L01/Ejercicio2-img1.gif)

El **paso 1** ya está, por tanto, completado: la imagen se encuentra ya en nuestro repositorio. Nos vamos al repositorio en la web y localizamos el fichero: copiamos su URL

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L02/wiki-11-img-01.gif)

Ahora **editamos la wiki** y ponemos el enlace a la imagen utilizando la notación markdown (también podemos usar la barra de formato)

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L02/wiki-11-img-02.gif)

Y así es como queda la wiki de momento

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L02/wiki-11-img-03.png)

## Creando la plantilla de la barra lateral

Nuestra wiki, según las indicaciones de las ESPECIFICACIONES de la práctica 0, deberá tener un **panel lateral índice**. Para crear el panel lateral pinchamos en la opción **Add a custom sidebar** situado en la parte derecha de la wiki:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L02/wiki-12-sidebar-01.png)

La **barra lateral** es otra página de la wiki, que se edita **exactamente igual** que el resto de páginas. En la barra lateral deberemos colocar **enlaces** a las **páginas de la documentación** de las diferentes prácticas. Como de momento no las tenemos hechas, simplemente pondremos la **plantilla** con los nombres, sin añadir los enlaces todavía:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L02/wiki-12-sidebar-02.png)

En la parte superior pondremos un enlace a la página principal (Se deja indicado, pero lo debes hacer tú, es parte de la práctica)

Grabamos la página. Así es como nos está quedando:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L02/wiki-12-sidebar-03.png)

## Creando la plantilla para la práctica P0

¡¡Ya tenemos **todos los conocimientos** necesarios para **realizar la página principal** indicada en las Especificaciones!!  

Vamos a dejar indicado en el **borrador** de la página principal TODO lo que nos indican las **ESPECIFICACIONES** que debemos incluir. TAmbién aprovechamos y **borramos el gif animado**, que lo pusimos para aprender a meter imágenes, pero que NO forma parte de la documentación de nuestras prácticas

**Editamos** la página principal y hacemos **copy&paste** de las especificaciones, y las ponemos como una lista de items. La barra lateral ya está hecha (a falta de los enlaces) por lo que no la ponemos

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L02/wiki-13-plantilla-01.png)

**Guardamos** la página. Así es como nos ha quedado el **borrador**:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/L02/wiki-13-plantilla-02.png)


## Actividades NO guiadas

Ya tienes todo lo necesario para **completar la página principal** de tu wiki. Lee las especificaciones. Entiéndelas y ponte a trabajar

## Resumen de tareas a realizar

- [ ] Crear una **wiki** en tu repositorio **2020-2021-LTAW-Practias**
- [ ] Haz un borrador de la página principal con todo lo que debe tener (según las especificaciones)
- [ ] Haz los ejemplos de esta sesión para aprender a manejar la wiki
- [ ] ¡Haz la wiki!

## Conclusiones

Tras finalizar la práctica P0, deberías saber lo siguiente:

* Crear una wiki desde cero, asociada a tu repositorio
* Saber hacer documentos con markdown
* Manejo más fluido de VSCode para subir ficheros a tu repositorio

# Autores

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)
* [Jose María Cañas](https://gsyc.urjc.es/jmplaza/)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)
