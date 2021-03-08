![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/Portada/Portada.png)

# Sesión 4: XML

* **Tiempo**: 2h (50 + 50min)
* **Fecha**: Lunes, 8-Marzo-2021 
* **Objetivos de la sesión**:
  * Aprender sobre XML
  * Saber entender y usar archivos XML a nivel práctico
  * Tener nociones sobre cómo definir nuestros propios lenguajes de marcado

## Contenido

* [Introducción](#introducci%C3%B3n)  
* [XML: Crea tu lenguaje de marcado](#xml-crea-tu-lenguaje-de-marcado)  
* [VSCode y XML](#vscode-y-xml)  
* [Usos del XML](#usos-del-xml)  
* [Sintáxis: Documentos bien formados](#sint%C3%A1xis-documentos-bien-formados)  
  * [Ejemplos](#ejemplos)  
    * [Ejemplo 1: Mi primer documento XML](#ejemplo-1-mi-primer-documento-xml)  
    * [Errores de sintáxis](#errores-de-sint%C3%A1xis)  
* [Espacios de nombres](#espacios-de-nombres)  
* [Gramatica: Documentos válidos](#gram%C3%A1tica-documentos-v%C3%A1lidos)  
  * [DTD (Document Type Definition)](#dtd-document-type-definition)  
    * [Definición 1: Elemento simple](#definici%C3%B3n-1-elemento-simple)  
    * [Definición 2: Elemento dentro de elemento](#definici%C3%B3n-2-elemento-dentro-de-elemento)  
    * [Definicion 3: Uno o más elementos dentro de otro elemento](#definici%C3%B3n-3-uno-o-m%C3%A1s-elementos-dentro-de-otro-elemento)  
    * [Definición 4: Varios niveles de profundidad](#definici%C3%B3n-4-varios-niveles-de-profundidad)  
    * [Sufijos para los elementos](#sufijos-para-los-elementos)  
    * [Documento de definición del lenguaje](#documento-de-definici%C3%B3n-del-lenguaje)  
  * [XML schemas](#xml-schemas)  
    * [Estructura de los esquemas](#estructura-de-los-esquemas)  
    * [Esquema 1: Elemento simple](#esquema-1-elemento-simple)
    * [Esquema 2: Elemento dentro de otro elemento](#esquema-2-elemento-dentro-de-otro-elemento)  
  * [XML DOM](#xml-dom)
* [Autor](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)


## Introducción

Los **lenguajes de marcado**, como ya sabemos, son **metalenguajes** que nos permiten **estructurar la información**. Ya conocemos varios. Uno es **HTML**, con el que damos la estructura a las páginas web. Otro es el **markdown**, centrado más en la estrucura de las documentaciones, para poder hacerlas de forma fácil y rápidas

Hoy aprenderemos otro: **XML**. Este lenguaje se usa más para **dar estructura a los datos** que utilizan las aplicaciones. Y además, con XML, podemos construir **nuestros propios** lenguajes de marcado 

## XML: Crea tu lenguaje de marcado

En la [sesión 1](https://github.com/myTeachingURJC/2020-2021-LTAW/wiki/S1:-Lenguajes-de-marcado.-Markdown) vimos los **lenguajes de marcado**, que nos permiten **establecer una estructura**. Aunque los llamamos lenguajes de marcado, son en realidad **metalenguajes**, ya que hablan sobre otro lenguaje

El **lenguaje SGML** es un estándar industrial nos permite construir **nuestros propios** lenguajes de marcado. A partir del SGML se creó una versión simplificada, conocida como **XML** que ha sido estandarizada por el **W3C**

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-intro-01.svg)

En el XML se definen una serie de **reglas sintácticas**. Si el documento en xml cumple estas reglas se dice que es un **documento bien formado** o sintácticamente correcto. Además, nuestro lenguaje creado tiene una **gramática**: se **definen las etiquetas**y la **relación** entre ellas. Un documento bien formado que **cumple** con las **reglas gramaticales** se dice que es un **documento válido**

## VSCode y XML

Existen multitud de herramientas para trabajar con documentos XML, y que nos permiten comprobar que están bien formados y que son válidos. Nosotros usaremos la [extensión XML](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-xml) del Visual Studio Code

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-02-extension.png)

Con esta extensión podemos aprender XML de forma práctica, comprobando los ejemplos y modificándolos para ver qué ocurre

TODO: Pantallazos o animación de algún ejemplo xml

## Usos del XML

¿Y para qué queremos **definir** nuestro propio **lenguaje de marcado**? El uso fundamental es el de **estructurar datos** para poder **almacenarlos** e **intercambiarlos** fácilmente desde nuestras **aplicaciones**

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-03.svg)

Los **usos principales de XML** son:

* **Ficheros de proyecto**. El XML se usa para **almacenar** en un fichero los datos del proyecto actual creado con una aplicación. Por ejemplo, los documentos de muchas aplicaciones se guardan en xml: LibreOffice, Inkscape (Dibujos vectoriales en SVG)... En vez de tener que definir tu propio formato para los datos de tu aplicación, puedes usar directamente el XML que ya incorpora analizadores y te facilita la labor
* **Ficheros de configuración**. El archivo de configuración con las preferencias de una aplicación se puede guardar tambiéne en XML. Así no hay que inventarse un formato nuevo
* **Bases de datos**. Para el almacenamiento de datos de aplicaciones que no requieran procesamiento masivo, el XML es una buena opción
* **Intercambio de datos entre aplicaciones**: Envío/recepción de datos entre las aplicaciones
* **Conversión entre formatos**: El XML se usa mucho como formato intermedio para la conversión de unos formatos a otros. Casi todas las aplicaciones exportan sus datos a XML

## Sintáxis: Documentos bien formados

En XML se definen las **siguientes etiquetas**

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-04-sintaxis-1.svg)

Más detalles de las etiquetas, con algunos ejemplos de uso

* **Comentarios** `<!-- ... -->`:  Se pueden poner en cualquier sitio y pueden ocupar varias líneas

```xml
<!-- Este es un ejemplo de comentario en una línea -->
<!-- Este es un comentario
     Multilínea
     Ocupa
     4 líneas
-->
```

* **Declaración de XML**: `<?xml ... ?>`: Se pone al principio, para indicar que se trata de un **documento XML**. Entre los atributos que se pueden usar están **version** y **encoding**. La etiqueta típica que se pone al comienzo tiene esta pinta:
```xml
<?xml version="1.0" encoding="UTF-8" ?>
```
* **Etiqueta raiz** y **definición del documento** `<!DOCTYPE raiz opciones>`: Indica cuál es la **etiqueta Raiz** y opcionalmente se puede indicar el **archivo DTD** con la definición del lengauje (Su gramática). La etiqueta DOCTYPE es opcional en XML

```xml
<!-- Ejemplo: Declaracion de la etiqueta raiz -->
<!DOCTYPE tienda>
```
 
```xml
<!-- Ejemplo: Añadir la definición del lenguaje creado, 
     que está en el fichero tienda.dtd                  -->
<!DOCTYPE tienda SYSTEM "tienda.dtd">
```

* **Etiquetas de apertura** `<tag atributos="valor">`:  Opcionalmente pueden contener atributos. Sus valores siempre se ponen entre comillas `"`. Toda etiqueta de apertura tiene que tener su correspondiente de cierror: `</tag>`. Entre la etiqueta de apertura y cierre se encuentra el cuepor, que a su vez está formado por más etiquetas de apertura/cierre

```xml
<!-- Ejemplo: Etiquetas con cuerpo simple -->
<tienda>
  Este es el texto del cuerpo
</tienda>
```

```xml
<!-- Ejemplo: Etiquetas con cuerpo compuesto -->
<tienda>
  <producto codigo="1">
    Placa Alhambra II
  </producto>
  <producto codigo="2>
    Placa Icestick
  </producto>
</tienda>
```

* `<tag atributos="valor" />`: Existen etiquetas que no definen cuerpo. Sólo tiene atributos por lo que son a su vez etiquetas de apertura y cierre

Es importante tener en cuenta que **se distingue entre MAYÚSUCLAS y minúsculas**

La **estructura típica** de un **documento XML** es esta:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-04-sintaxis-2.svg)

### Ejemplos

Para escribir documentos XML **no hace falta** definir su gramática. Simplemente basta con empezar a **colocar etiquetas** de **comienzo** y de **fin**. Utilizaremos el VSCode

#### Ejemplo 1: Mi primer documento XML

Este es nuestro primero ejemplo. Es un documento **sintáxticamente correcto** (bien formado), pero como **NO se ha definido su gramática** las herrammientas automáticas no pueden saber si es un documento válido o no

```xml
<?xml version="1.0" encoding="UTF-8"?>

<!-- Estructura de mi tienda -->
<!-- Nodo raiz -->
<tienda>

  <!-- Mi tienda contiene productos/articulos -->
  <producto>
    Un producto
  </producto>

  <producto>
    Otro producto
  </producto>

</tienda>
```
Desde el VSCode lo escribimos muy fácilmente. Empezamos por el **documento en blanco**. Creamos un fichero nuevo: por ejemplo **Ej-01-hola-mundo.xml**. Nos ficjamos en la pestaña de **OUTLINE**. Ahí es donde irá apareciendo la estructura de nuestro documento

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-05-ejemplos-01.png)

Como el documento está en blanco, **NO** es sintácticamente correcto y en el editor nos aparece un símbolo en rojo. En la parte de OUTLINE nos indica que NO se ha encontrado ningún símbolo

Tecleamos `<` y nos aparecen sugerencias:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-05-ejemplos-02.png)

Por defecto está seleccionada la primera: Declaración de XML. Pulsamos en TAB. Nos pide los valores para la versión y la codificación. Dejamos los que nos pone por defecto: Damos 4 veces al **TAB**

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-05-ejemplos-03.png)

En esta **animación** se muestra el proceso

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-05-ejemplos-04.gif)

Ahora metemos un comentario. Tecleamos `<!` y nos aparecen las sugerencias:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-05-ejemplos-05.png)

Le damos al *TAB*. Escribimos el comentario y le damos de nuevo al TAB:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-05-ejemplos-06.png)

En esta **animación** lo vemos en acción:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-05-ejemplos-07.gif)

Ahora escribimos la etiqeuta `<tienda>`. Al terminar nos aparece automáticamente la etiqueta de cierre correspondiente: `</tienda>`. Pulsamos Enter. El cursor se nos queda en el centro para escribir el cuerpo

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-05-ejemplos-08.png)

Nos fijamos que en la parte de OUTLINE aparece el **elemento tienda**. También vemos que debajo de la etiqueta de apertura aparecen tres puntos. Si ponemos el ratón encima nos aparece este mensaje:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-05-ejemplos-09.png)

Nos está indicando que en este documento XML **no hay gramática definida** y que por tanto no puede saber si la etiqueta tienda es correcta o no. Esto NO es un error, simplemente es un aviso. El documento que hemos generado **está bien formado**, pero NO es valido

Ahora introducimos dos productos, usando la etiqueta `<producto>`. Al terminar, en la parte de OUTLINE vemos los dos nuevos productos introducidos, y cómo están dentro de tienda

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-05-ejemplos-10.png)

En esta **animación** vemos su creación. Al principio hay que escribir la etiqueta `<producto>` completamante. Sin embargo, al segunda vez ya nos aparece en la sugerencias por lo que sólo hay que dar al **TAB**

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-05-ejemplos-11.gif)

#### Errores de sintáxis

La extensión XML del VSCode analiza el código XML y nos **informa** de si está bien formado. Vamos a cometer errores sintáticos para mostrar lo que sucede. En el ejemplo anterior modificamos la **letra p** de la etiqueta de cierre `</producto>` por `P`. Como XML es sensible a las mayúsculas, las etiquetas `</producto>` y `</Producto>` son distintas

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-05-ejemplos-11.png)

En el editor se **subraya en rojo** la etiqueta de apertura `<producto>`. En la parte del esquema (OUTLINE) el primer producto también se pone en Rojo, indicando que hay un **fallo**. Si pasamos **el ratón** por **encima de la etiqueta** nos aparece más información sobre el error:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-05-ejemplos-12.png)

Nos indica que la etique de apertura `<producto>` debe tener una de cierre con el mismo nombre: `</producto`>. Lo podemos cambiar nosotros o podemos darle a la opción **Quick Fix** que nos aparece:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-05-ejemplos-13.png)

Al hacerlo nos aparecen dos opciones. Pinchamos en la primera: Reemplaza `Producto` con `producto`. Nos lo corregirá automáticamente y desaparecerá el error

Vamos a forzar otro error. Ahora metemos una etiqueta sin el `>` final:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-05-ejemplos-14.png)

Nos aparece un nuevo elemento, hola, en la parte izquierda, pero en rojo, porque contiene errores. En el editor lo vemos subrayado en rojo. Si ponemos el cursor encima vemos la causa del error:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-05-ejemplos-15.png)

Nos indique que en el elemento hola o bien debe venier un atributo o bien se debe cerrar con `>`. Pinchamos en **Quick Fix**:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-05-ejemplos-17.png)

Nos aparecen otras dos opciones. La buena es la segunda. Pinchamos en ella, y se nos completa la etiqueta de comienzo y se agrega la etiqueta de fin

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-05-ejemplos-18.png)

## Espacios de nombres

Cuando se **mezclan documentos XMLs** podría ocurrir que haya **etiquetas que tengan el mismo nombre**, pero que se utilicen para cosas diferentes. En nuestro ejemplo de la tienda se usa la etiqueta `<producto>`, que tendrá unos campos determinados. En podría ser que en otro documento también se usase la etiqueta producto pero con otros campos. Si se juntasen en el mismo documento el analizador no podría distinguirlos. La etiqueta <producto> sería `ambigüa`

Para **solucionar la ambiguedad** se usan los **espacios de nombres**. La solución consiste en **añadir un prefijo**, al que se le asigna un **nombre** (URI) que lo identifique unívocamente. Esto se hace con el **atributo xmlns**

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-06-ns-1.png)

En este ejemplo se han definido los **prefijos t1** y **t2**, que se encuentran en **espacios de nombres distintos**. Para identificar estos espacios de nombres se puede usar **cualquier cadena**. Pero típicamente se usa como **nomenclatura** una **URL**. Pero esto no quiere decir que en esa URL haya algo. **El analizador de XML NO se conecta a esas URLs**, sino que simplemente las usa para diferenciar los espacios de nombres y que **no haya ambiguedad**

## Gramática: Documentos válidos

Opcionalmente se puede añadir una **gramática** a nuestro lenguaje, para que los **analizadores de XML** puedan **procesarlo automáticamente** y determinar si es un documento válido o no. Para que sea válido, lo primero, por supuesto, es que esté **bien formado**. Si tiene errores sintácticos no se puede analizar y comprobar si es válido o no

La **gramática** de nuestro lenguaje se puede **definir** de **dos formas** diferentes:

* Mediante una **definición de tipo de documento** (DTD): Ficheros .dtd
* Mediante **esquemas en XML** (XML schema): Ficheros .xsd

### DTD (Document Type Definition)

Esta es la manera original de **definir la gramática** de nuestro lenguaje, heredada de SGML. Es un lenguaje nuevo que describe los **nombres de las etiquetas permitidas** así como **su estructura**

Vamos a aprender su uso básico mediante **ejemplos**. Para definir una gramática se usa la etiqueta `<!DOCTYPE raiz opciones>`, donde raiz es la **etiqueta raiz** de nuestro documento. XML nos permite definir la propia gramática bien en un **archivo externo** .dtd o bien **dentro de la propia etiqueta DOCTYPE**

Comenzaremos con ejemplos sencillos cuya definición se hace dentro de DOCTYPE

#### Definición 1: Elemento simple

Este documento define la etiqueta raiz `<tienda>` como un **elemento simple**, que sólo puede contener una cadena de texto. No puede contener otras etiquetas

```xml
<?xml version="1.0" encoding="UTF-8"?>

<!-- Declaracion de la gramatica -->
<!DOCTYPE tienda [
    <!ELEMENT tienda (#PCDATA)>
]>

<!-- Dentro del elemento tienda solo puede haber
     cadenas de texto. Ninguna etiqueta -->
<tienda>
    Esta es mi tienda
</tienda>
```
Cada elemento se define con la etiqueta `<!ELEMENT nombre (contenido)>`, donde se especifica el nombre del elemento definido y entre paréntesis los nombres de los elementos que pueden estar en su interior. En este ejemplo tienda es una **etiqueta simple** que sólo puede contener cadenas. Se utiliza el nombre especial `#PCDATA` para indicar que en su cuerpo debe haber datos

Para crear las definiciones basta con **empezar a escribir DOCTYPE**. A los pocos caracteres nos aparecerá en la sugerencia. Pulsamos el **TAB**

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-07-dtd-3.png)

Nos aparecen varias líneas con la estructura completa para definir la sintáxis. Se utiliza el nombre `root-element` como elemento raíz:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-07-dtd-4.png)

A continuación tecleamos el **nombre del elemento raiz**. En nuestro ejemplo es **tienda** y pulsamos en **TAB**. El cursor se mueve hacia el contenido de tienda, que por defecto se pone como #PCDATA

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-07-dtd-5.png)

Como es el que queremos pulsamos **TAB**. El cursos se sitúa al final de la etiqueta de apertura `<tienda>`. Pulsamos ENTER y escribimos una cadena dentro

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-07-dtd-6.png)

El proceso completo se muestra en esta **animación**

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-07-dtd-7.gif)

La **validación del documento** se hace **automáticamente** en VSCode. Si no fuese válido se indicarían en rojo las etiquetas que dan problemas. Este **ejemplo es válido**, y por tanto no aparecen errores

Si añadimos **cualquier etiqueta** dentro de tienda, el documento **NO será válido**, ya que en su gramática se ha especificado que sólo puede haber datos

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-07-dtd-2.png)

#### Definición 2: Elemento dentro de elemento

En este ejemplo se definen dos elementos: `tienda`, que es el raiz, y `producto`. El elemento tienda **sólo contiene el elemento producto** (sólo uno). El **elemento producto es simple**, y sólo contiene **datos**

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-07-dtd-7.png)

El tener **definida la gramática** de nuestro lenguaje tiene varias ventajas. Una de ellas es que el **VSCode conoce la estructura de nuestro lenguaje**, y por tanto **nos puede ayudar**. Si partimos del documento anterior sin haber colocado el elemento raiz, al escribir `ti` ya nos ofrece como sugerencia la etiqueta `tienda`. Esto antes no sucecía

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-07-dtd-8.png)

Al darle al **TAB** nos aparece el elemento tienda, pero en rojo. Esto es debido a que **NO es un documento válido**. El contenido de la etiqueta tienda NO es válido, ya que sólo puede ser el elemento producto

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-07-dtd-9.png)

Si en el cuerpo de `<tienda>` metemos otro elemento distinto de producto, tampoco será un documento válida y nos aparecerán elementos en rojo

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-07-dtd-10.png)

Sólo cuando ponemos la etiqueta `producto`, entonces se convierte en un **documento válido** y no hay elementos en rojo

Pero si añadimos un **producto adicional**, tampoco será un documento válido:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-07-dtd-11.png)

#### Definición 3: Uno o más elementos dentro de otro elemento

Si queremos que dentro de un elemento haya 1 ó más elementos, debemos añadir el sufijo + en el nombre de la etiqueta que va entre paréntesis. Así, en el ejemplo anterior, si queremos permitir que se puedan poner varios productos, la definición del elemento tienda tiene que ser:

```xml
<!ELEMENT tienda (producto+)>
```
Esto nos indica que tiende contiene uno o más productos. El siguiente documento es ahora válido:

```xml
<?xml version="1.0" encoding="UTF-8"?>

<!DOCTYPE tienda [

    <!-- La tienda contiene uno o más productos -->
    <!ELEMENT tienda (producto+)>
    <!ELEMENT producto (#PCDATA)>
]>

<tienda>
    <producto> Un producto</producto>
    <producto> Otro poducto</producto>
    <producto> y otro producto más...</producto>
</tienda>
```

En la parte de OUTLINE vemos todos los productos dentro de la tienda. El documento es válido porque no hay nada en rojo

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-07-dtd-12.png)

#### Definición 4: Varios niveles de profundidad

En la **definición de la gramática** podemos establecer **todos los niveles de profundidad** que queramos. Vamos a ampliar el ejemplo anterior para que el elemento producto tenga a su vez otros tres elementos: El nombre, la descripción y el stock disponible. De ellos, el **elemento descripción** es **opcional** (algunos productos lo tendrán, pero otros no). 

```xml
<?xml version="1.0" encoding="UTF-8"?>

<!DOCTYPE tienda [
    <!ELEMENT tienda (producto*)>

    <!-- El elemento descripcion es opcional -->
    <!ELEMENT producto (nombre, descripcion?, stock)>
    <!ELEMENT nombre (#PCDATA)>
    <!ELEMENT descripcion (#PCDATA)>
    <!ELEMENT stock (#PCDATA)>
]>

<tienda>
    <producto>
        <nombre>Alhambra II</nombre>
        <descripcion>Placa con FPGA ice40HX8K</descripcion>
        <stock>3</stock>
    </producto>

    <producto>
        <nombre>Icestick</nombre>
        <stock>10</stock>
    </producto>
</tienda>
```

Como es un **documento válido**, no aparecen elementos en rojo en el esquema

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-07-dtd-13.png)

#### Sufijos para los elementos

Estos son algunos de los **sufijos** más utilizados con los elementos:

| Notación  | Descripción |
|-----------|-------------|
| elemento  | Sólo puede haber 1 elemento |
| elemento+ | Uno o más elementos         |
| elemento* | Ninguno, uno o más elmentos |
| elemento? | Ninguno o uno (elemento opcional) |

#### Documento de definición del lenguaje

La **gramática** del lenguaje la podemos colocar en un archivo externo, con extensión .dtd. Este sería la definición para la tienda, que hemos usado en los apartados anteriores:

```xml
<!-- Documento de definicion de mi tienda -->

<!-- Elemento raiz -->
<!-- La tienda esta compuesta de productos:  
     Ninguno, uno o muchos                  -->
<!ELEMENT tienda (producto*)>

<!-- La descripcion de los productos es opcional -->
<!ELEMENT producto (nombre, descripcion?, stock)>

<!-- Elementos simples -->
<!ELEMENT nombre (#PCDATA)>
<!ELEMENT descripcion (#PCDATA)>
<!ELEMENT stock (#PCDATA)>
```

Ahora, en un fichero .xml separado utilizamos la etiqueta **DOCTYPE** con la opcion **SYSTEM** para indicar el fichero que contiene la definición del lenguaje:

```xml
<!DOCTYPE tienda SYSTEM "tienda.dtd">
```

El **documento .xml** con datos de mi tienda sería este:

```xml
<?xml version="1.0" encoding="UTF-8"?>

<!-- Definicion de mi tienda -->
<!DOCTYPE tienda SYSTEM "tienda.dtd">

<tienda>
    <producto>
        <nombre>Alhambra II</nombre>
        <descripcion>Placa con FPGA ice40HX8K</descripcion>
        <stock>3</stock>
    </producto>

    <producto>
        <nombre>Icestick</nombre>
        <stock>10</stock>
    </producto>
</tienda>
```
Se trata de un **documento válido**, por lo que no hay etiquetas en rojo. En la parte del esquema vemos que aparece **{} Grammars**. Nos indica que la gramática del lenguaje está definida en un fichero separado

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-07-dtd-14.png)

### XML Schemas

En XML se utilizaron los **ficheros .dtd** para las gramáticas, de forma que se mantenga la **compatibilidad** con **SGML**. Sin embargo se incluyó una **nueva forma** de definir las gramáticas: **los esquemas XML**. Los archivos de esquemas tiene la **extensión .xsd**

Algunas de las **ventajas** son:

* Los esquemas son más potentes
* Soporta tipos de datos: String, xxxxxxxxx
* Se usa el propio lenguaje XML para definir la gramática

Veremos algunos **ejemplos** para comprender los esquemas. Ahora tendremos siempre **dos documentos**: el **.xml** con nuestro documento y el **.xsd** con la definición de la gramática del lenguaje

#### Estructura de los esquemas

Los **esquemas** se definen en el **fichero .xsd**, que es también un **fichero XML** por lo que se usa la misma sintáxis. Siempre comenzarán con la declaración `<?xml ... ?>`

Para comenzar el esquema utilizamos su **elemento raiz**: `<xs:schema>` donde `xs` es el prefijo estándar usado para el espacio de nombres. Se podría utilizar otro prefijo diferente, si se quisiera (Aunque nosotros usaremos siempre **xs**). El espacio de nombres estándar es: `xmlns:xs="http://www.w3.org/2001/XMLSchema"`. 

Dentro de este elemento raiz declaramos el resto de elementos del lenguaje, usando `<xs:element name="nombre" ...>`

Por tanto, **nuestros esquemas** siempre tendrán la siguiente pinta

```xml
<?xml version="1.0" encoding="UTF-8"?>

<!-- Elemento raiz del esquema. Se define su espacio
     de nombres (xs)                                -->
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">

    <!-- Aquí se definen el elemento raiz de mi lenguaje -->
    <xs:element name="raiz">

     <!-- Aqui se definen el resto de elementos -->

    </xs:element>

</xs:schema>
```

#### Esquema 1: Elemento simple

Definiremos el **lenguaje de mi tienda** de manera que sólo tenga el **elemento simple tienda**, cuyo valor sólo puede ser una **cadena**. Lo definimos en el fichero **01-xs-simple.xsd**

```xml
<?xml version="1.0" encoding="UTF-8"?>

<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
    <xs:element name="tienda" type="xs:string">
    </xs:element>
</xs:schema>
```

Los **tipos básicos disponibles** son:

* `xs:string` --> Cadena de caracteres
* `xs:decimal` --> Número en decimal
* `xs:integer` --> Número entero
* `xs:boolean` --> Valor booleano
* `xs:date` --> Fecha
* `xs:time` --> Hora

La **plantilla** para **crear el esquema** la obtenemos fácilmente escribiendo `sch` donde nos aparece la sugerencia **New XML Schema**

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-08-xsd-1.png)

Pulsamos **TAB** y aparece la plantilla. El prefijo **xs** está resaltado para indicar que se puede cambiar por el que queramos

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-08-xsd-2.png)

Lo dejamos como está, así que apretamos **TAB**. Debemos introducir el nombre del **elemento raiz** de nuestro lenguaje

![]()https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-08-xsd-3.png

Introducimos `tienda`. Y movemos el cursor para introducir el atributo **type** para definir el elemento tienda de **tipo String**

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-08-xsd-4.png)

Al teclear `ty` nos aparece la sugerencia de `type`

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-08-xsd-5.png)

Pulsamos en **TAB**. Se autocompleta y el cursos se sitúa dentro de la cadena vacia, para escribir el tipo

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-08-xsd-6.png)

Escribimos `xs:s` y nos aparecen las sugerencias con los **tipos básicos**

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-08-xsd-7.png)

Pulsamos **Tab** y ya lo tenemos. Ahora no aparecerá ningún elemento en rojo

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-08-xsd-8.png)

En esta **animación** vemos el proceso completo:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-08-xsd-9.gif)

Ahora usamos el esquema en nuestro documento **01-xs-simple.xml**. Para ello hay que comenzar con la etiqueta raiz (`tienda`) donde se define el **espacio de nombres**. El espacio estandarizado tiene el **prefijo xsi** y el identificador es `"http://www.w3.org/2001/XMLSchema-instance"`. Para referenciar el fichero se usa el atributo `noNamespaceSchemaLocation`

```xml
<?xml version="1.0" encoding="UTF-8"?>

<tienda xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:noNamespaceSchemaLocation="01-xs-simple.xsd">

  Esta es mi tienda
</tienda>
```
Por supuesto no tenemos que teclearlo todo nosotros. Basta con que escribamos `sch` y nos aparecerán las sugerencias

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-08-xsd-9.png)

Seleccionamos la segunda: **New XML bound with noNamespaceLocation**

Se nos **despliga** la plantilla

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-08-xsd-10.png)

Escribimos el nombre de la **etiqueta raiz**: `tienda` y le damos al **TAB**

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-08-xsd-11.png)

Ahora escribimos el **nombre del fichero** con el esquema que queremos usar (01-xs-simple.xsd en nuestro caso)

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-08-xsd-12.png)

Por último escribimos una cadena dentro tienda

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-08-xsd-13.png)

Es un **documento válido**, ya que no aparecen mensajes en rojo

Sin embargo, si añadimos alguna etiqueta dentro de tienda sí que aparecerán errores y el documento ya no será válido

#### Esquema 2: Elemento dentro de otro elemento

Los **elementos que contienen otros elementos** son del tipo **complejo** (Complex Type). Para indicarlo usamos la etiqueta `xs:complexType`. Dentro de un tipo complejo debemos indicar en qué orden aparecen los elementos, pueden aparecer en cualquier orden (`xs:all`), en un orden concreto (`xs:sequence`) o sólo uno de los dos indicados (`xs:choice`)

En este ejemplo vamos a crear el **elemento producto** dentro de tienda. Este es el esquema:

```xml
<?xml version="1.0" encoding="UTF-8"?>

<!-- Comienzo del esquema -->
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">

  <!-- Elemento raiz -->
  <xs:element name="tienda">

      <!-- Es de tipo complejo porque contiene otros elementos -->
      <xs:complexType>

            <!-- Elementos en orden -->
            <!-- En este caso como solo hay 1 os da igual -->
            <xs:sequence>

              <!-- Producto: Tipo simple: cadena -->
              <xs:element name="producto" type="xs:string" />
            </xs:sequence>
      </xs:complexType>
  </xs:element>
</xs:schema>
```

En el VSCode vemos que **está bien formado**

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-08-xsd-14.png)

Ahora creamos el documento **02-xs-compuesto-1.xml** que usa ese esquema. Empezamos poniendo sólo la etiqueta raiz:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-08-xsd-15.png)

Nos sale un error: **no es un documento válido**, ya que tienda debe contener un producto. Añadimos un producto

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S04/images/xml-08-xsd-16.png)

Ahora ya es un **documento válido**

#### Esquema 3: Uno o más elementos dentro de otro elemento

Para especificar la **cantidad de veces** que puede aparecer un elemento se utilizan los atributos `maxOccurs` y `minOccurs`. Si queremos que en el ejemplo anterior pueda haber 1 ó más productos (sin limitaciones) colocaremos el atributo `maxOccurs="unbounded"` al elemento producto. Por defecto, el atributo `minOccurs` está a 1:

```xml
<?xml version="1.0" encoding="UTF-8"?>

<!-- Comienzo del esquema -->
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">

  <!-- Elemento raiz -->
  <xs:element name="tienda">

      <!-- Es de tipo complejo porque contiene otros elementos -->
      <xs:complexType>
            <!-- Elementos en orden -->
            <!-- En este caso como solo hay 1 os da igual -->
            <xs:sequence>

              <!-- Producto: Tipo simple: cadena -->
              <!-- Puede haber 1 ó más productos -->
              <xs:element name="producto" type="xs:string" maxOccurs="unbounded"/>
            </xs:sequence>
      </xs:complexType>
  </xs:element>
</xs:schema>
```

Ahora este documento sería válido:

```xml
<?xml version="1.0" encoding="UTF-8"?>

<tienda
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:noNamespaceSchemaLocation="03-xs-compuesto-2.xsd">
    
  <producto>
    Este es un producto
  </producto>

  <producto>
      Otro producto!!!!
  </producto>

  <producto>
      Y otro más!!!!
  </producto>

</tienda>
```

## XML DOM

* Define una manera estandarizada para acceder y manipular documen-tos XML
* Todos los elementos del documento XML se pueden acceder a través del DOM, localizarlos, cambiarlos, añadir nuevos o borrar existentes
* XML  DOM  define  los  objetos,  propiedades  y  métodos  de  todos  los elementos XMLSe puede ver como un modelo estandar de objetos para XMLSe puede ver como un API para programar usando documentos XML
* Es independiente de lenguaje y de plataforma
* Está estandarizado por el consorcio W3C

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)
