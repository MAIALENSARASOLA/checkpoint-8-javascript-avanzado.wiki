# Desestructuración de variables en JavaScript

## Introducción

La desestructuración de variables en JavaScript permite extraer valores de arrays u objetos de forma sencilla y directa. En lugar de acceder a cada valor usando índices o propiedades, se pueden asignar múltiples variables en una sola línea de código.

Este concepto es muy utilizado en el desarrollo moderno porque hace que el código sea más limpio, más corto y más fácil de entender.

## Funcionamiento

La desestructuración funciona creando variables a partir de la estructura de un array o un objeto. En los arrays, JavaScript asigna los valores según la posición. En los objetos, asigna los valores según el nombre de la propiedad.

Esto se usa mucho en aplicaciones reales cuando recibimos datos de una API y necesitamos quedarnos solo con una parte de la información.
<img width="1536" height="1024" alt="destructuring-javascript" src="https://github.com/user-attachments/assets/6243d78d-913a-44dc-b150-c4660064dd3c" />

Internamente, la desestructuración no modifica el array u objeto original, sino que crea nuevas variables con los valores extraídos. Esto permite trabajar con los datos sin alterar la fuente original.

## Sintaxis

### Desestructuración de arrays

```javascript
const numeros = [1, 2, 3];

const [a, b, c] = numeros;

console.log(a); // 1
console.log(b); // 2
console.log(c); // 3
```

## Desestructuración de objetos
```js
const persona = {
  nombre: "Maialen",
  edad: 24
};

const { nombre, edad } = persona;

console.log(nombre); // Maialen
console.log(edad); // 24
```

## Ejemplo práctico

```js
const usuario = {
  nombre: "Ana",
  ciudad: "Madrid",
  edad: 30
};

const { nombre, ciudad } = usuario;

console.log(nombre); // Ana
console.log(ciudad); // Madrid
```

En este ejemplo, se extraen directamente las propiedades necesarias sin tener que escribir usuario.nombre o usuario.ciudad.

## Cuándo usarlo

La desestructuración se utiliza mucho en aplicaciones reales cuando se trabaja con datos de APIs, objetos grandes o arrays con varios valores.

Por ejemplo, si una API devuelve un usuario con nombre, email, ciudad, edad y profesión, podemos extraer solo los datos que necesitamos usar en pantalla. Esto hace que el código sea más claro y evita repetir muchas veces el nombre del objeto.

Esto se usa constantemente en aplicaciones reales cuando trabajamos con respuestas de APIs, ya que permite extraer directamente los datos que se van a mostrar en la interfaz sin recorrer todo el objeto.

## Buenas prácticas
- Usar nombres claros para las variables.
- Utilizar desestructuración cuando mejora la legibilidad.
- Evitar usarla si hace el código más confuso.
- En objetos, comprobar que las propiedades existen antes de usarlas.
- Usarla especialmente cuando se trabaja con datos estructurados.

## Errores comunes
- Intentar desestructurar valores que no existen.
- Confundir la sintaxis de arrays `[]` con la de objetos `{}`.
- Usar nombres incorrectos en objetos.
- Desestructurar demasiadas propiedades en una sola línea y hacer el código difícil de leer.

## Imagen útil

<img width="1536" height="1024" alt="destructuring-javascript" src="https://github.com/user-attachments/assets/49e44fe4-2936-46d8-a6bc-bbae3e6b5c0c" />

Esta imagen muestra cómo se extraen valores de un array u objeto, ayudando a entender visualmente cómo funciona la desestructuración.
