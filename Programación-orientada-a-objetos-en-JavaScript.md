# Programación orientada a objetos en JavaScript

## Introducción

La programación orientada a objetos, también conocida como POO, es una forma de organizar el código usando objetos. Un objeto puede representar algo real o conceptual dentro de un programa, como un usuario, un producto, una tarea o un coche.

En JavaScript, la POO permite agrupar datos y acciones relacionadas dentro de una misma estructura. Esto ayuda a que el código sea más ordenado, reutilizable y fácil de mantener.

## Funcionamiento

La POO se basa en crear clases y objetos. Una clase funciona como una plantilla. A partir de esa plantilla se pueden crear objetos concretos.

Por ejemplo, una clase `Usuario` puede tener propiedades como `nombre` y `edad`, y métodos como `saludar()`. Después, podemos crear distintos usuarios usando esa misma clase.

## Sintaxis

```js
class Usuario {
  constructor(nombre, edad) {
    this.nombre = nombre;
    this.edad = edad;
  }

  saludar() {
    console.log(`Hola, soy ${this.nombre}`);
  }
}
```

## Ejemplo práctico 1

```js

class Usuario {
  constructor(nombre, edad) {
    this.nombre = nombre;
    this.edad = edad;
  }

  saludar() {
    console.log(`Hola, soy ${this.nombre} y tengo ${this.edad} años`);
  }
}

const usuario1 = new Usuario("Maialen", 25);

usuario1.saludar();
```

En este ejemplo se crea una clase llamada Usuario. Después se crea un objeto concreto llamado usuario1 usando la palabra clave new.

## Ejemplo práctico 2

```js
class Producto {
  constructor(nombre, precio) {
    this.nombre = nombre;
    this.precio = precio;
  }

  mostrarInformacion() {
    console.log(`${this.nombre} cuesta ${this.precio} euros`);
  }
}

const producto1 = new Producto("Ordenador", 900);

producto1.mostrarInformacion();
```

Este ejemplo representa un producto de una tienda. La clase permite guardar el nombre y el precio del producto, y el método muestra esa información por consola.

## Cuándo usarlo

La programación orientada a objetos se usa cuando queremos representar elementos con características y comportamientos propios.

Se utiliza mucho en aplicaciones reales cuando hay que trabajar con usuarios, productos, pedidos, cursos, alumnos, vehículos, tareas o cualquier elemento que tenga datos y acciones relacionadas.

También es útil cuando el proyecto empieza a crecer, porque permite dividir el código en partes más claras y reutilizables.

## Buenas prácticas

- Usar nombres claros para las clases.
- Escribir las clases con la primera letra en mayúscula.
- Crear métodos que tengan una responsabilidad clara.
- No mezclar demasiadas funciones diferentes dentro de una misma clase.
- Usar `this` para acceder a las propiedades del objeto.

## Errores comunes

- Olvidar usar `new` al crear un objeto.
- No entender bien qué representa `this`.
- Crear clases demasiado grandes.
- Usar POO cuando una función simple sería suficiente.
- Confundir clase con objeto.

## Imagen útil

<img width="1536" height="1024" alt="poo-javascript" src="https://github.com/user-attachments/assets/362ee041-9549-4ba2-b318-a52448962e60" />

Esta imagen muestra la relación entre una clase, un objeto, sus propiedades y sus métodos, ayudando a entender visualmente cómo se organiza la programación orientada a objetos.
