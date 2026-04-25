# Ejercicios prácticos

En esta página se recogen los ejercicios prácticos del Checkpoint 8. El objetivo es aplicar algunos conceptos básicos de JavaScript, como los bucles `for`, los bucles `while` y las funciones de flecha.

## Código del ejercicio

```js
const miLista = ["velma", "exploradora", "jane", "john", "harry"];

for (let i = 0; i < miLista.length; i++) {
  console.log(miLista[i]);
}

let contador = 0;

while (contador < miLista.length) {
  console.log(miLista[contador]);
  contador++;
}

const saludo = () => "Hola mundo";

console.log(saludo());
```

## Explicación

El primer bloque utiliza un bucle `for` para recorrer una lista de elementos y muestra cada elemento del array en la consola mediante `console.log`.

El segundo bloque utiliza un bucle `while`, que depende de una condición. En este caso, se utiliza un contador que aumenta en cada iteración para evitar un bucle infinito.

El tercer bloque muestra una función de flecha, que es una forma más moderna y concisa de declarar funciones en JavaScript. Esta función devuelve el texto "Hola mundo".

Este tipo de ejercicios es muy común en programación, ya que recorrer listas y procesar datos es una de las tareas más habituales en aplicaciones reales.

## Qué se ha aplicado en este ejercicio

- Uso de bucles `for` para recorrer arrays
- Uso de bucles `while` con control de condición
- Uso de funciones de flecha en JavaScript

Este tipo de estructuras es fundamental en desarrollo web, ya que permite trabajar con datos dinámicos como resultados de APIs o listas de usuarios.