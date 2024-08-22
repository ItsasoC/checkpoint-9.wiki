# ¿Qué es Moment JS?

## Qué es

_Moment.js_ es una biblioteca o librería (library en inglés) de JavaScript que facilita la manipulación, validación, análisis y visualización de fechas y horas. 

## Qué beneficios tiene

El objetivo principal de usar librerías es poder aprovechar el trabajo de otras personas (no inventar la rueda). De esta manera, se mejora la productividad (ahorro de tiempo) y la calidad del código.

En concreto, ésta está preparada para trabajar con fechas y con horas, ampliamente utilizado en muchas aplicaciones existentes. Sigue leyendo los siguientes apartados!

## Cuando lo utilizarás

Se puede utilizar esta librería para cambiar fácilmente el formato a las fechas, hacer cálculos con fechas o con horas, cambio de zona horaria, etc. Incluso se puede utilizar diferentes idiomas como el vasco! Aun así, se ha quedado obsoleto (lee el apartado "Información extra").

## Por qué lo utilizarás 

Si ya se utiliza en una aplicación, tiene sentido seguir trabajando con esta librería. Además tiene amplia comunidad para resolver dudas y tiene buenos tutoriales.

## Ejemplos

Instalación:

Si estás utilizando _npm_, puedes instalar _Moment.js_ mediante el siguiente comando en tu terminal:

```
npm install moment
```

Para crear una fecha con la hora actual. 

```
import moment from 'moment';
const fecha = moment();
```

Con format, podemos saber el día de la semana (poniendo _dddd_) o el formato que queremos visualizar la variable, por ejemplo:

```
fecha.format('dddd');  // Thursday
fecha.format("MMM Do YY");  // Aug 22nd 24                
```

Función _fromNow()_:

```
moment("20111031", "YYYYMMDD").fromNow();  \\ 13 years ago
```

Cambio de zona horaria con _tz_ (ejemplo de https://dev.to/beresiartejuan/manipulacion-de-fechas-y-horas-con-momentjs-5a7c):

```
// Crear un objeto Moment.js a partir de la hora local
let fechaHora = moment();

// Convertir la hora local a la zona horaria de Nueva York
let fechaHoraNY = moment.tz(fechaHora, "America/New_York");

console.log(fechaHora.format()); // "2023-05-03T20:25:34+02:00"
console.log(fechaHoraNY.format()); // "2023-05-03T14:25:34-04:00"
```

Sumar o restar días:

```
fecha.add(1, 'day')
fecha.subtract(2, 'days')
```

Verificaciones:

```
const isValid = moment('2024-08-22').isValid();
console.log(isValid);  // true
```

## Información extra

Alternativas más modernas a esta librería son _Day.js_ o _Luxon_. Incluso en la página oficial está anunciado: "Considering using Moment in your project? There may be better modern alternatives. For more details and recommendations, please see Project Status in the docs".

## Referencias (accedido el 22/08/20234)

https://momentjs.com/ 

https://www.npmjs.com/package/moment

https://dev.to/beresiartejuan/manipulacion-de-fechas-y-horas-con-momentjs-5a7c

https://devhints.io/moment 
