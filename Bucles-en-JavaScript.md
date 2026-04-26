# Bucles en JavaScript

## Introducción

En programación, es muy común tener que repetir una misma acción varias veces. Por ejemplo, recorrer una lista de datos, mostrar elementos en pantalla o procesar información de forma repetitiva. Para resolver este tipo de situaciones, JavaScript ofrece estructuras llamadas bucles, que permiten ejecutar un bloque de código múltiples veces de forma controlada.

Los bucles son una herramienta fundamental en cualquier lenguaje de programación, ya que permiten automatizar tareas repetitivas y trabajar de forma eficiente con colecciones de datos como arrays.

## Funcionamiento

Un bucle funciona repitiendo un bloque de código mientras se cumpla una condición determinada. Esta condición se evalúa en cada iteración, y cuando deja de cumplirse, el bucle se detiene.

Existen diferentes tipos de bucles en JavaScript, cada uno diseñado para situaciones específicas. Algunos se utilizan cuando conocemos el número de repeticiones, mientras que otros se utilizan cuando no sabemos exactamente cuántas veces se ejecutará el código.

## Tipos de bucles

### Bucle for

Se utiliza cuando sabemos cuántas veces queremos repetir una acción.

```js
for (let i = 0; i < 5; i++) {
  console.log(i);
}
```

### Bucle while

Se utiliza cuando no sabemos cuántas veces se repetirá el bucle.

```js
let i = 0;

while (i < 5) {
  console.log(i);
  i++;
}
```

### Bucle do...while

Este bucle se ejecuta al menos una vez, incluso si la condición no se cumple desde el inicio.

```js
let i = 0;

do {
  console.log(i);
  i++;
} while (i < 5);

```


### Bucle for...of

Se utiliza para recorrer elementos de un array.

```js
const nombres = ["Ana", "Luis", "Carlos"];

for (const nombre of nombres) {
  console.log(nombre);
}
```

### Bucle for...in

Se utiliza para recorrer propiedades de un objeto.

```js
const persona = {
  nombre: "Ana",
  edad: 25
};

for (let propiedad in persona) {
  console.log(propiedad);
}
```

### Ejemplo práctico 1

Recorrer una lista de nombres:

```js
const miLista = ["velma", "exploradora", "jane", "john", "harry"];

for (let i = 0; i < miLista.length; i++) {
  console.log(miLista[i]);
}
```

### Ejemplo práctico 2

Recorrer la misma lista con while:

```js
let contador = 0;

while (contador < miLista.length) {
  console.log(miLista[contador]);
  contador++;
}
```

### Cuándo usarlo

Los bucles se utilizan cuando necesitamos repetir una acción varias veces, como recorrer arrays, procesar datos, generar listas o automatizar tareas repetitivas.

En aplicaciones reales, los bucles se usan para mostrar productos, recorrer usuarios, validar formularios o procesar datos recibidos desde una API.

### Buenas prácticas
- Evitar bucles infinitos.
- Usar nombres de variables claros.
- Utilizar el tipo de bucle adecuado según el caso.
- Mantener el código dentro del bucle lo más simple posible.

### Errores comunes
- Olvidar actualizar el contador.
- Crear condiciones que nunca se cumplen.
- Usar el tipo de bucle incorrecto.
- Generar bucles infinitos sin querer.

## Imagen útil: flujo de un bucle

<img width="1024" height="1536" alt="diagrama-bucle-for-javascript" src="https://github.com/user-attachments/assets/4cbb7332-fee2-4ac8-b35d-be84f8db642c" />

Esta imagen muestra cómo funciona el flujo de un bucle, ayudando a entender visualmente cómo se repite una acción hasta que se cumple una condición.
