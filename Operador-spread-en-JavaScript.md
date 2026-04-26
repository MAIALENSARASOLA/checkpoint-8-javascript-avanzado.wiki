# Operador spread en JavaScript

## Introducción

El operador spread en JavaScript se representa con tres puntos `...` y permite expandir los elementos de un array, objeto o conjunto de valores. Es una herramienta muy utilizada en JavaScript moderno porque ayuda a copiar, combinar y pasar datos de forma más limpia y sencilla.

Este operador es especialmente útil cuando se trabaja con arrays y objetos, ya que permite crear nuevas estructuras sin modificar directamente las originales. Esto es importante porque en programación muchas veces se busca evitar cambios inesperados en los datos.

## Funcionamiento

El operador spread funciona “desempaquetando” los valores de una estructura. Por ejemplo, si tenemos un array con varios elementos, el spread permite sacar esos elementos y colocarlos dentro de otro array, pasarlos como argumentos a una función o combinarlos con otros valores.

En objetos, el operador spread permite copiar propiedades o combinar varios objetos en uno nuevo. Esto se usa mucho en aplicaciones reales cuando se actualizan datos de usuarios, formularios, configuraciones o estados de una aplicación.

Una característica importante es que el spread no modifica directamente el array u objeto original. En su lugar, crea una copia superficial. Esto significa que copia los valores principales, pero si dentro hay objetos anidados, esos objetos internos siguen estando referenciados.

## Sintaxis

### Uso con arrays

```js
const numeros = [1, 2, 3];

const copiaNumeros = [...numeros];

console.log(copiaNumeros); // [1, 2, 3]
```

En este ejemplo, el operador spread copia todos los valores del array `numeros` dentro de un nuevo array llamado `copiaNumeros`.

### Combinar arrays

```js
const frutas = ["manzana", "pera"];
const verduras = ["lechuga", "zanahoria"];

const alimentos = [...frutas, ...verduras];

console.log(alimentos); // ["manzana", "pera", "lechuga", "zanahoria"]
```

Aquí se combinan dos arrays diferentes en uno nuevo. Esto permite unir listas sin modificar las listas originales.

## Uso con objetos

```js
const usuario = {
  nombre: "Ana",
  edad: 30
};

const copiaUsuario = { ...usuario };

console.log(copiaUsuario); // { nombre: "Ana", edad: 30 }
```

En este caso, el spread copia las propiedades del objeto `usuario` dentro de un nuevo objeto.

## Ejemplo práctico

```js
const usuario = {
  nombre: "Carlos",
  ciudad: "Bilbao"
};

const usuarioActualizado = {
  ...usuario,
  ciudad: "Donostia",
  profesion: "Desarrollador"
};

console.log(usuarioActualizado);
```

En este ejemplo, se crea un nuevo objeto a partir del objeto original. La propiedad `ciudad` se actualiza y se añade una nueva propiedad llamada `profesion`.

Esto es muy útil porque no se modifica directamente el objeto original, sino que se crea una nueva versión con los cambios necesarios.

## Uso en funciones

El operador spread también se puede usar para pasar los valores de un array como argumentos de una función.

```js
const numeros = [5, 10, 3];

const mayor = Math.max(...numeros);

console.log(mayor); // 10
```

La función `Math.max()` necesita recibir números separados. Gracias al operador spread, el array se expande y sus valores se pasan como argumentos individuales.

## Cuándo usarlo

El operador spread se utiliza mucho cuando queremos copiar arrays, combinar listas, actualizar objetos o pasar valores a funciones.

En aplicaciones reales, se usa constantemente cuando se trabaja con datos que vienen de formularios, APIs o estados de una aplicación. Por ejemplo, si una aplicación recibe la información de un usuario y solo queremos cambiar su ciudad, podemos crear una copia del objeto original y modificar solo esa propiedad.

También es muy común en frameworks como React, donde se recomienda no modificar directamente los datos originales, sino crear nuevas copias actualizadas.

## Buenas prácticas

- Usar spread para copiar arrays u objetos sin modificar los originales.
- Utilizarlo para combinar datos de forma clara y ordenada.
- Recordar que crea una copia superficial, no una copia profunda.
- Evitar usarlo en estructuras demasiado complejas si puede dificultar la lectura.
- Usarlo cuando ayude a que el código sea más limpio y fácil de mantener.

## Errores comunes

- Pensar que el spread hace una copia profunda de todos los datos.
- Modificar objetos anidados creyendo que están totalmente copiados.
- Usarlo demasiado y hacer que el código sea difícil de entender.
- Confundir el operador spread `...` con el parámetro rest, aunque visualmente sean iguales.
- Sobrescribir propiedades de objetos sin darse cuenta del orden.

## Diferencia importante: spread y rest

Aunque spread y rest usan los tres puntos `...`, no significan exactamente lo mismo.

El operador spread expande valores:

```js
const numeros = [1, 2, 3];

console.log(...numeros); // 1 2 3
```

El parámetro rest agrupa valores:

```js
function sumar(...numeros) {
  return numeros;
}

console.log(sumar(1, 2, 3)); // [1, 2, 3]
```

La diferencia principal está en el uso: spread expande datos y rest los agrupa.

## Imagen útil

<img width="1536" height="1024" alt="spread-operator-javascript" src="https://github.com/user-attachments/assets/c5ad75e2-0a82-4bd6-80de-8a95c2ae1f84" />

Esta imagen muestra cómo el operador spread permite copiar, combinar y expandir arrays u objetos, ayudando a entender visualmente cómo se distribuyen los valores dentro de nuevas estructuras.
