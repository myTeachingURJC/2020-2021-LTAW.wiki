![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S08/Portada/Portada.png)

# Sesión 8: NPN. Paquetes para Node.js
* **Tiempo**: 2h (50 + 50min)
* **Fecha**: Lunes, 19-Abril-2021 
* **Objetivos de la sesión**:
  * TODO

## Contenido

* [Introducción](#introducci%C3%B3n)  
* [Jerarquías de módulos](#jerarqu%C3%ADa-de-m%C3%B3dulos)  
  * [Módulos internos](#m%C3%B3dulos-internos)  
  * [Módulos de Node](#m%C3%B3dulos-de-node)  
  * [Módulos externos](#m%C3%B3dulos-externos)  
* [NPM: Gestor de paquetes](#npm-gestor-de-paquetes)  
  * [Buscando paquetes](#buscando-paquetes)  
  * [Instalando paquetes](#instalando-paquetes)  
* TODO
* [Autor](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)


## Introducción

TODO

## Jerarquía de módulos

Node utiliza el [motor de Javascript V8](https://v8.dev/) de Google, que es **software libre** y está implementado en C++. Se pueden acceder a funciones y objetos disponibles en tres tipos módulos: Módulos **internos**, **módulos de Node** y **módulos externos**

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S08/Images/modulos-01.svg)

### Módulos internos

Están disponibles **globalmente**. No hay que hacer nada especial para usarlos: simplemente están ahí 😀️. Hay uno que conocemos, y que hemos utilizado mucho: `console`. Estos son ejemplos de módulos internos:

* [Console](https://nodejs.org/docs/latest-v14.x/api/console.html): Objeto que contiene métodos para mostrar información en la consola. Típicamente se usa para la depuración de nuestros programas

* [Process](https://nodejs.org/dist/latest-v14.x/docs/api/process.html): Contiene información sobre el proceso Node usado, así como métodos para controlarlo

Por ejemplo, usando `process` podemos conocer en qué **plataforma** se está ejecutando nuestra aplicación, qué **procesador** se está usando o desde qué **directorio** se ha arrancado, por ejemplo:

```
> process.platform
'linux'
> process.arch
'x64'
> process.cwd()
'/home/obijuan'
```

### Módulos de Node

Al instalar Node, ya se incorporan una serie de módulos. Algunos ya los conocemos: HTTP, fs, url...  Para usarlos es necesario importarlos en nuestra aplicación, utilizando la instrucción `require()`.  

```js
const http = require('http');
```

Pero a parte de esto, no hay que hacer nada más. Los módulos están listos para usarse

### Módulos externos

Son módulos creados por otras personas, y que no forman parte de Node. Para poder usar módulos externos debemos **instalarlos** primero. Los módulos externos se sitúan en la carpeta `node_modules`, dentro de nuestro directorio de trabajo

Una vez que ya están instalados correctamente, utilizamos `require()` para importarlos, igual que los módulos de Node

Por ejemplo, para utilizar el módulo de colores (colors) lo importamos así:

```js
const colors = require('colors');
```
En las próximas secciones veremos cómo instalarlo y como usarlo

## NPM: Gestor de paquetes

Para instalar los módulos fácilmente existen unas herramientas conocidas como **gestores de paquetes**. Nosotros utilizaremos [npm](https://www.npmjs.com/) que suele venir instalada con Node

Vamos a asegurarnos que la tienes instalada. Abre un terminal y ejecuta el comando `npm -v`. Si lo tienes instalado, te saldrá la versión que tienes. La versión que tengas instalada no es importante 

```
$ npm -v
6.14.11
```
NPM es un **gestor de paquetes** en **línea de comandos**. Puedes encontrar información sobre todos sus comandos en este enlace: [NPM CLI](https://docs.npmjs.com/cli/v6/commands)

### Buscando paquetes

En el repositorio de npm existen miles de **paquetes**. Lo primero es encontrar lo que queremos. Normalmente los paquetes a instalar serán dependencias de otros paquetes, o bien nos lo pedirán en las instrucciones de instalación de alguna app

Si estamos buscando algo podemos utilizar el [Buscador de paquetes npm](https://www.npmjs.com/) situado en la parte superior

![](https://github.com/myTeachingURJC/2020-2021-LTAW/raw/main/S08/Images/npm-01.png)

TODO

### Instalando paquetes



(TODO)

```
npm install colors
```

```
npm remove colors
```


# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Créditos

* Imagen de la llave: By Fleshgrinder - Own work, Public Domain, https://commons.wikimedia.org/w/index.php?curid=36442019

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Using XMLHttpRequest](https://developer.mozilla.org/es/docs/Web/API/XMLHttpRequest/Using_XMLHttpRequest) (MDN Wed Boc))  
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)
