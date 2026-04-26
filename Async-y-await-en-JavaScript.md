# Async y await en JavaScript

## Introducción

En JavaScript, muchas operaciones no se ejecutan de forma inmediata, como las peticiones a servidores o la carga de datos. Para gestionar este tipo de situaciones, se utilizan mecanismos asíncronos.

Aunque las promesas permiten manejar estas operaciones, en ocasiones el código puede volverse difícil de leer cuando se encadenan muchos `.then()`.

Para solucionar esto, JavaScript introduce `async` y `await`, que permiten trabajar con código asíncrono de una forma más clara y similar al código síncrono.

## Funcionamiento

Las palabras clave `async` y `await` se utilizan juntas para simplificar el uso de promesas.

- `async` se utiliza para declarar una función asíncrona.
- `await` se utiliza dentro de una función `async` para esperar el resultado de una promesa.

Cuando se usa `await`, JavaScript detiene la ejecución de esa función hasta que la promesa se resuelve, sin bloquear el resto del programa.

Esto hace que el código sea más fácil de leer y mantener.

## Sintaxis

```js
async function obtenerDatos() {
  return "Datos recibidos";
}
```

Una función async siempre devuelve una promesa, aunque se devuelva un valor simple.

## Uso de await


```js
function obtenerDatos() {
  return new Promise(resolve => {
    setTimeout(() => {
      resolve("Datos recibidos");
    }, 2000);
  });
}

async function mostrarDatos() {
  const resultado = await obtenerDatos();
  console.log(resultado);
}

mostrarDatos();
```

En este ejemplo, await hace que la función espere a que la promesa se complete antes de continuar.

## Comparación con .then()


```js
// Con promesas
obtenerDatos().then(data => {
  console.log(data);
});
```

```js
// Con async/await
async function ejemplo() {
  const data = await obtenerDatos();
  console.log(data);
}
```

El uso de async/await hace que el código sea más limpio y fácil de entender.

## Cuándo usarlo

Se utiliza cuando trabajamos con operaciones asíncronas como:

- Peticiones a APIs
- Carga de datos
- Operaciones que tardan en ejecutarse

En aplicaciones reales, se usa constantemente para mejorar la claridad del código y evitar estructuras complejas con múltiples .then().

## Buenas prácticas

- Usar `async/await` en lugar de muchos `.then()`.
- Utilizar `try...catch` para manejar errores.
- Mantener las funciones simples y claras.
- No abusar de `await` en bucles innecesarios.

## Errores comunes

- Usar `await` fuera de una función `async`.
- No manejar errores con `try...catch`.
- Pensar que `await` bloquea todo el programa.
- Mezclar `.then()` y `await` sin necesidad.

## Imagen útil

<img width="1536" height="1024" alt="async-await" src="https://github.com/user-attachments/assets/5b5737ea-adad-4310-89c7-1d0b7a13094e" />


Esta imagen muestra cómo una función espera el resultado de una promesa antes de continuar, ayudando a entender visualmente el flujo de ejecución asíncrono.
