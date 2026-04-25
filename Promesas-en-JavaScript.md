# Programación orientada a objetos en JavaScript

## Introducción

En JavaScript, la programación orientada a objetos (POO) es un paradigma que permite organizar el código de forma más estructurada mediante el uso de objetos. Este enfoque facilita la reutilización de código, la organización de la lógica y el mantenimiento de aplicaciones más grandes.

En lugar de trabajar solo con variables y funciones sueltas, la POO permite agrupar datos y comportamientos en una misma estructura llamada objeto. Esto hace que el código sea más claro y más fácil de escalar en proyectos reales.

Esto es clave en aplicaciones grandes donde múltiples partes del sistema comparten lógica común…

## Funcionamiento

La programación orientada a objetos se basa en varios conceptos clave: clases, objetos, propiedades y métodos.

Una **clase** es como un molde o plantilla que define cómo será un objeto. A partir de una clase se pueden crear múltiples objetos con las mismas características.

Un **objeto** es una instancia de una clase. Contiene datos, llamados propiedades, y funciones, llamadas métodos, que definen su comportamiento.

Las **propiedades** son los valores que describen al objeto, mientras que los **métodos** son funciones que definen lo que el objeto puede hacer.

En aplicaciones reales, este modelo se utiliza constantemente en sistemas donde se gestionan múltiples entidades, como usuarios en una plataforma, productos en un ecommerce, pedidos en una tienda online o alumnos en una aplicación educativa.

## Sintaxis

### Crear una clase

```js
class Persona {
  constructor(nombre, edad) {
    this.nombre = nombre;
    this.edad = edad;
  }
}
```

El método `constructor` se ejecuta automáticamente cuando se crea un nuevo objeto a partir de la clase. Sirve para dar valores iniciales a las propiedades del objeto.

### Crear un objeto

```js
const persona1 = new Persona("Maialen", 24);

console.log(persona1.nombre); // Maialen
```

En este ejemplo, `persona1` es un objeto creado a partir de la clase `Persona`. La palabra clave `new` permite crear una nueva instancia de esa clase.

## Métodos en clases

Los métodos permiten definir comportamientos dentro de una clase. Es decir, indican qué acciones puede realizar un objeto.

```js
class Persona {
  constructor(nombre, edad) {
    this.nombre = nombre;
    this.edad = edad;
  }

  saludar() {
    return "Hola, soy " + this.nombre;
  }
}

const persona1 = new Persona("Maialen", 24);

console.log(persona1.saludar());
```

En este caso, el método `saludar()` utiliza la propiedad `nombre` del objeto para devolver un mensaje personalizado.

## Herencia en programación orientada a objetos

La herencia es un concepto clave dentro de la programación orientada a objetos que permite crear nuevas clases a partir de otras. Esto significa que una clase puede heredar propiedades y métodos de otra, evitando repetir código y facilitando la reutilización.

En JavaScript, la herencia se implementa utilizando la palabra clave `extends`.

```js
class Animal {
  hablar() {
    return "Hace un sonido";
  }
}

class Perro extends Animal {
  hablar() {
    return "Ladra";
  }
}

const perro1 = new Perro();

console.log(perro1.hablar()); // Ladra

```

## Ejemplo práctico

```js
class Usuario {
  constructor(nombre, ciudad) {
    this.nombre = nombre;
    this.ciudad = ciudad;
  }

  mostrarInfo() {
    return `${this.nombre} vive en ${this.ciudad}`;
  }
}

const usuario1 = new Usuario("Ana", "Madrid");

console.log(usuario1.mostrarInfo());
```

En este ejemplo, se crea una clase `Usuario` que permite generar objetos con información específica. Cada objeto puede ejecutar su propio método para mostrar datos.

Esto es muy útil en aplicaciones reales donde se manejan múltiples usuarios con estructuras similares. En lugar de repetir el mismo código muchas veces, se crea una clase y a partir de ella se generan diferentes objetos.

## Cuándo usarlo

La programación orientada a objetos se utiliza cuando se trabaja con estructuras complejas o cuando se necesita organizar mejor el código.

En aplicaciones reales, se usa constantemente para representar datos como usuarios, productos, pedidos o configuraciones. También es muy común en proyectos grandes y en frameworks modernos, donde organizar el código correctamente es fundamental.

Por ejemplo, en una aplicación web, cada usuario puede ser un objeto con sus propios datos y funciones. Esto facilita la gestión de la información y permite que el código sea más ordenado, reutilizable y fácil de mantener.

## Buenas prácticas

- Usar clases cuando se necesite organizar datos complejos.
- Dar nombres claros a clases, propiedades y métodos.
- Mantener cada clase con una responsabilidad clara.
- Evitar clases demasiado grandes o con demasiadas funciones.
- Reutilizar clases cuando sea posible.
- Utilizar `this` de forma clara para acceder a las propiedades del objeto.
- Crear métodos que representen acciones concretas del objeto.

## Errores comunes

- No usar correctamente `this` dentro de las clases.
- Crear clases innecesarias para casos simples.
- Mezclar demasiadas responsabilidades en una sola clase.
- No entender la diferencia entre clase y objeto.
- Olvidar usar `new` al crear instancias.
- Poner demasiada lógica dentro del `constructor`.
- Usar nombres poco claros para las clases o métodos.

## Imagen útil

![Esquema de programación orientada a objetos en JavaScript](poo-javascript.png)

Esta imagen muestra cómo una clase actúa como plantilla para crear objetos, ayudando a entender visualmente la relación entre clase, propiedades y métodos.