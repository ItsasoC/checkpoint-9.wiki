# ¿Por qué es importante la gestión de errores?

## Qué es

La gestión de errores es el conjunto de prácticas y técnicas utilizadas en el desarrollo de software para manejar, controlar y responder adecuadamente a los errores o excepciones que pueden ocurrir durante la ejecución de una aplicación. Podemos tener errores de sintaxis (por ejemplo, un paréntesis faltante), errores de ejecución (Runtime Errors) o excepciones (como intentar acceder a un archivo que no existe).

La gestión de errores es fundamental para garantizar la estabilidad, seguridad y rendimiento de una aplicación. Permite mejorar la experiencia del usuario, facilita el mantenimiento y desarrollo del software, y asegura que los problemas sean identificados y resueltos de manera efectiva. Una estrategia robusta de gestión de errores no solo mejora la calidad del software, sino que también contribuye a una experiencia de usuario más confiable y satisfactoria.

## Qué beneficios tiene y por qué lo utilizarás 

Gracias a la gestión de errores, se mejora la Experiencia del Usuario (User Experience, UX). Se evitan interrupciones inesperadas con una buena gestión de errores ya que se asegura que la aplicación no se bloquee o se comporte de manera inesperada cuando ocurre un problema. En lugar de mostrar mensajes genéricos o fallos, puedes ofrecer mensajes de error amigables, personalizado y añadir sugerencias para el usuario.

Además, facilita el mantenimiento del código. Una gestión de errores efectiva permite a los desarrolladores identificar rápidamente la causa de los problemas. Esto facilita el diagnóstico y la resolución de errores, lo que reduce el tiempo de desarrollo y el coste de mantenimiento.

Respecto a la seguridad, manejar los errores adecuadamente ayuda a evitar que se expongan datos sensibles o información del sistema en mensajes de error. Esto es crucial para prevenir posibles brechas de seguridad.

Señalar también que facilita el desarrollo de nuevas funcionalidades, ya que los desarrolladores pueden manejar situaciones inesperadas y asegurarse de que la aplicación maneje todos los casos posibles.

## Cuando lo utilizarás

Siempre que exista la opción de producir un error inesperado. Links que no existen, tipos de datos incorrectos, en las llamadas a APIs, lecturas o escrituras de archivos, consultas a bases de datos, en las interacciones con el usuario (cuando el software depende de la entrada del usuario, es vital validar y gestionar los errores de manera adecuada para evitar que entradas sean incorrectas). 

## try-catch

La sintaxis de try-catch es el siguiente:

```
try {
    // Código que podría generar un error
} catch (error) {
    // Manejo del error
    console.error('Ha ocurrido un error:', error.message);
} finally {
    // Código que se ejecuta siempre
}
``` 

### Ejemplo: Dividir por 0

```
function dividir(a, b) {
    try {
        if (b === 0) {
            throw new Error("División por cero no permitida");
        }
        return a / b;
    } catch (error) {
        console.error("Error:", error.message);
        return null;  // Retorna un valor por defecto
    }
}

// Ejemplos
console.log(dividir(10, 2)); // Salida: 5
console.log(dividir(10, 0)); // Salida: "Error: División por cero no permitida"
```

## Ejemplos simples

Para manejar errores predecibles, no críticos o comunes, no es necesario usar _try-catch_. Así que el código es más simple y directo. 

```
function greet(name) {
    if (typeof name !== 'string') {
        console.error("Error: El nombre debe ser una cadena de texto");
        return;
    }
    console.log(`Hola, ${name}!`);
}

greet("Juan");  // Salida: "Hola, Juan!"
greet(123);     // Salida: "Error: El nombre debe ser una cadena de texto"
```

```
function dividir(a, b) {
    if (b === 0) {
        console.error("Error: División por cero no permitida");
        return null;  // Retorna un valor por defecto o puedes manejarlo de otra manera
    }
    return a / b;
}
```

## Recursos (accedidos el día 26/08/2024)

https://kinsta.com/es/blog/errores-en-javascript/

https://es.javascript.info/try-catch

https://developer.mozilla.org/es/docs/Web/JavaScript/Guide/Control_flow_and_error_handling

https://stackify.com/node-js-error-handling/

