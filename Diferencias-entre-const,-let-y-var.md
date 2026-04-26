# Diferencias entre const, let y var

## Introducción

En JavaScript, las variables permiten almacenar información que puede utilizarse a lo largo del programa. Para declararlas existen tres palabras clave principales: `var`, `let` y `const`.

Aunque todas permiten crear variables, su comportamiento es diferente en aspectos clave como el alcance (scope), la posibilidad de modificar su valor y el hoisting. Comprender estas diferencias es fundamental para escribir código claro, seguro y mantenible.

## Funcionamiento

Las palabras clave `var`, `let` y `const` tienen comportamientos distintos.

`var` fue la forma original de declarar variables en JavaScript. Sin embargo, presenta limitaciones importantes, como no respetar el ámbito de bloque, lo que puede generar errores difíciles de detectar.

Por otro lado, `let` y `const` fueron introducidas en versiones modernas del lenguaje para solucionar estos problemas. Ambas respetan el ámbito de bloque, lo que significa que solo existen dentro del bloque `{}` en el que se declaran.

Además, `const` se utiliza para valores que no deben cambiar, mientras que `let` permite reasignar valores.

## Sintaxis

```js
var nombre = "Ana";
let edad = 25;
const pais = "España";
```

## Ejemplo práctico 1

Reasignación de variables con var y let:

```js
var nombre = "Ana";
nombre = "Luis";
console.log(nombre); // Luis

let edad = 25;
edad = 30;
console.log(edad); // 30
```

## Ejemplo práctico 2

Uso de const:

```js
const pais = "España";
console.log(pais);


// Esto daría error:
// pais = "Francia";
```

## Cuándo usarlo
- Usar `const` cuando el valor no va a cambiar.
- Usar `let` cuando se necesite modificar el valor.
- Evitar `var` en la mayoría de los casos.

## Buenas prácticas
- Priorizar el uso de `const` por defecto.
- Usar `let` solo cuando sea necesario.
- Evitar el uso de `var`.
- Utilizar nombres de variables claros.
- Declarar variables en el bloque donde se usan.

## Errores comunes
- Intentar reasignar una variable declarada con `const`.
- Usar `var` sin entender su comportamiento.
- Declarar variables fuera de su ámbito necesario.
- Confundir el comportamiento del hoisting.

## Explicación adicional: scope y hoisting

El scope (alcance) determina dónde se puede usar una variable.

- `var` tiene scope de función.
- `let` y `const` tienen scope de bloque.

El hoisting es el comportamiento por el cual JavaScript eleva las declaraciones al inicio del código.

- var puede usarse antes de declararse (aunque no es recomendable).
- let y const no pueden usarse antes de declararse.

## Imagen útil

<img width="1536" height="1024" alt="tabla-const-let-var" src="https://github.com/user-attachments/assets/1d462388-1d1e-48f5-9a59-2d32bdbbc566" />

Esta imagen muestra las diferencias principales entre const, let y var, ayudando a entender visualmente su comportamiento en cuanto a alcance, reasignación y hoisting.


