
# Promesas en JavaScript

## Introducción

En JavaScript, muchas operaciones no se ejecutan de forma inmediata. Por ejemplo, cuando una aplicación hace una petición a una API o carga datos desde un servidor, el resultado puede tardar unos segundos en llegar.

Para gestionar este tipo de situaciones, JavaScript utiliza las promesas, que permiten trabajar con operaciones asíncronas de forma más ordenada y controlada.

Las promesas representan un valor que puede estar disponible ahora, en el futuro o nunca.

## Funcionamiento

Una promesa puede tener tres estados:

- **Pending (pendiente):** la operación aún no ha terminado.
- **Fulfilled (resuelta):** la operación se ha completado correctamente.
- **Rejected (rechazada):** la operación ha fallado.

Las promesas permiten ejecutar código cuando una operación termina, ya sea con éxito o con error.

## Sintaxis

```js
const promesa = new Promise((resolve, reject) => {
  const exito = true;

  if (exito) {
    resolve("Operación completada");
  } else {
    reject("Error en la operación");
  }
});

```

## Uso de .then() y .catch()

```js
promesa
  .then(resultado => {
    console.log(resultado);
  })
  .catch(error => {
    console.log(error);
  });

```

El método .then() se ejecuta cuando la promesa se cumple, mientras que .catch() se ejecuta cuando ocurre un error.

## Ejemplo práctico


```js
function obtenerDatos() {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      resolve("Datos recibidos");
    }, 2000);
  });
}

obtenerDatos().then(data => {
  console.log(data);
});
```

En este ejemplo, la promesa simula una operación que tarda 2 segundos en completarse, como una petición a una API.

## Cuándo usarlo

Las promesas se utilizan cuando trabajamos con operaciones asíncronas como:

- Peticiones a APIs
- Carga de datos
- Operaciones que tardan en ejecutarse

En aplicaciones reales, son fundamentales para manejar correctamente el flujo de datos sin bloquear la ejecución del programa.

## Buenas prácticas

- Usar promesas para gestionar operaciones asíncronas.
- Encadenar `.then()` para manejar resultados.
- Utilizar `.catch()` para gestionar errores.
- Evitar código desordenado o difícil de seguir.

## Errores comunes

- No manejar errores con `.catch()`.
- Encadenar demasiados `.then()` sin estructura clara.
- No entender los estados de la promesa.
- Mezclar promesas sin control del flujo.

## Imagen útil

<img width="1536" height="1024" alt="promesas-javascript" src="https://github.com/user-attachments/assets/c1f335f9-e8b4-47ad-ae34-c1af0216bfde" />

Esta imagen muestra cómo una promesa pasa de estado pendiente a resuelta o rechazada, ayudando a entender visualmente el flujo de una operación asíncrona.

