![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/Soluciones/Portada/Portada.png)

# Soluciones. S1: Lenguajes de marcado. Markdown

## Contenido

* [Ejercicio 1](#ejercicio-1)  
* [Ejercicio 2](#ejercicio-2)  
* [Ejercicio 3](#ejercicio-3)  
* [Ejercicio 4](#ejercicio-4)  
* [Ejercicio 5](#ejercicio-5)  
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)


## Ejercicio 1

* **a)** La primera línea es una **etiqueta especial** que indica el **tipo de documento**. La definición de este documento se encuentra en el fichero local **urjc_ml.dtd**. El programa que haga el procesado de este documento deberá abrir primero el documento de la definición para saber **qué etiquetas son válidas** y poder así validar el documento o encontrar **errores en su sintáxis**

* **b)** Al no incluirse esa línea, el analizador sintáctico no sabrá de qué tipo de documento se trata, y por tanto no podrá analizarlo. Se producirá un error

* **c)** En el documento DTD están definidas las etiquetas de nuestro lenguaje (Su gramática). Sin saber su contendio no tenemos ni idea de si las etiquetas usadas son válidas o no. Por ello NO PODEMOS DETERMINAR si es válido o no. (Por ejemplo, la etiqueta <nombre> podría ser que no estuviese definida, o que la etiqueta para definir un nomobre fuese <name>. No lo sabemos). Sin embargo, sí podemos ver que es sintáticamente correcto (o bien formado), ya que todas las etiquetas siguen la sintáxis de SGML. Resumiendo: Sí es un documento sintacticamente correcto, pero no podemos determinar si es válido o no.

* **d)** La tercera línea es un comentario que ha puesto el creador del archivo. POr tantao, NO HACE NADA. Es información para el creador

* **e)** En total hay 9 etiquetas de apertura. Si las ponemos en orden sería: \<urjc_ml\>, \<campus\>, \<nombre\>, \<escuela\>, \<nombre\>, \<grado\>, \<nombre\>, \<asignatura\> y \<asignatura\>. Y de cierra hay otras 9. Las mismas pero con el símbolo / delante del nombre de la etiqueta. La Primera etiqueta es especial: Es autocontenida. Lo mismo con la etiqueta del comentario

* **f)** Diagrama de contenedores:

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/Soluciones/S01/Ej1-01.png)

* **g)** TODO

## Ejercicio 2

TODO

## Ejercicio 3

TODO

## Ejercicio 4

TODO

### Ejercicio 5

TODO

# Autores

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/Portada/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)