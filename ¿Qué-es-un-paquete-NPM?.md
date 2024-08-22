# ¿Qué es un paquete NPM?

## Qué es

Un paquete NPM (Node Package Manager) es un gestor de paquetes, un repositorio (funciones, bibliotecas, etc.) que están organizados para ser utilizados por otros desarrolladores en sus propios proyectos. Los paquetes se distribuyen a través de un registro público llamado _npm registry_, que es la fuente centralizada donde se almacenan y gestionan todos los paquetes. Los desarrolladores pueden descargar e instalar paquetes, gestionar dependencias y compartir sus propios paquetes.

## Qué beneficios tiene

Se utiliza para poder reutilizar de código de otras personas. Si existen soluciones ya construidas por otros, se puede aprovechar con pocas líneas de código. 

Además, NPM facilita la gestión de dependencias, es decir, los paquetes de los que depende tu proyecto. Puedes instalar, actualizar o eliminar dependencias de manera sencilla.

NPM cuenta con una comunidad de desarrolladores que publican y mantienen paquetes de todo tipo. Esto significa que existe una gran cantidad de herramientas y bibliotecas disponibles para prácticamente cualquier necesidad.

A parte de instalar paquetes, puedes publicar tus propios proyectos en NPM, lo que permite compartir públicamente tu librería.

## Cuando y por qué lo utilizarás

Para publicar tu propia librería o utilizar otras que puedan ser útil en el proyecto.

## Ejemplo

Para poder utilizar una librería, por ejemplo _lodash_, escribiremos en la línea de comandos:

```
npm install lodash
```

Está preparado para importar desde el documento.

```
var _ = require('lodash');
```

En los siguientes links podemos encontrar los pasos a seguir para poder publicar tus librerías (accedido el 22/08/2024):

https://www.campusmvp.es/recursos/post/como-publicar-tus-librerias-javascript-en-npm-como-un-profesional.aspx

https://www.youtube.com/watch?v=htl0Ve3lmXM

## Referencias 

Links interesantes (accedido el 22/08/2024):

https://www.npmjs.com/ (La página oficial)

https://lenguajejs.com/npm/introduccion/que-es/

https://www.arsys.es/blog/que-es-npm-javascript-para-principiantes