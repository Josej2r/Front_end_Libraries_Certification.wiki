# Sass

## Introduction to the Sass Challenges

Sass, o "Syntactically Awesome StyleSheets", es una extensión de lenguaje de CSS. Agrega características que no están disponibles con la sintaxis básica de CSS. Sass facilita a los desarrolladores simplificar y mantener las hojas de estilo para sus proyectos.

Sass puede extender el lenguaje CSS porque es un prepocesador. Toma el código escrito usando la sintaxis Sass y lo convierte en CSS básico. Esto le permite crear variables, anidar reglas CSS en otros e importar otros archivos Sass, entre otras cosas. El resultado es un código más compacto y fácil de de leer.

Hay dos sintaxis disponibles para Sass. El primero, conocido como SCSS (Sassy CSS) y utilizado en todos estos desafíos, es una extensión de la sintaxis de CSS. Esto significa que cada hoja de estilo CSS válida es un archivo SCSS válido con el mismo significado. Los archivos que usan esta sintaxis tienen la extensión .scss.

La segunda y más antigua sintaxis, conocida como sintaxis con sangría (o, a veces, simplemente "Sass"), utiliza sangría en lugar de corchetes para indicar la anidación de los selectores y líneas nuevas en lugar de punto y coma para separa las propiedades. Los archivos que usan esta sintaxis tienen la extensión .sass.

Esta sección presenta las características básicas de Sass.

__Upcoming Lessons__

* [Store Data with Sass Variables](#Store_Data)
* [Nest CSS with Sass](#Nest)
* [Create Reusable CSS with Mixins](#Reusable_CSS)
* [Use @if and @else to Add Logic To Your Styles](#Logic)
* [Use @for to Create a Sass Loop](#Loop)
* [Use @each to Map Over Items in a List](#List)
* [Apply a Style Until a Condition is Met with @while](#while)
* [Split Your Styles into Smaller Chunks with Partials](#Split)
* [Extend One Set of CSS Styles to Another Element](#Extend)


<a name="Store_Data"></a>
### Store Data with Sass Variables

Una característica de Sass que es diferente de CSS es que usa variables. Se declaran y configuran para almacenar datos de forma similar a JavaScript.

En JavaScript, las variables se definen con las palabras clave ``let`` y ``const``. En Sass, las variables comienzan con un ``$`` seguido del nombre de la variable.

Aquí hay una par de ejemplos:

```
$main-fonts: Arial, sans-serif;
$headings-color: green;

//To use variables:
h1 {
  font-family: $main-fonts;
  color: $headings-color;
}
```
Un ejemplo en el que las variables son útiles es cuando varios elementos deben ser el mismo color. Si se cambia ese color, el único lugar para editar el código es el valor variable.

Cree una variable ``$text-color`` y configúrela en rojo. Luego cambie el valor de la propiedad de valor ``color`` para ``.blog-post`` y ``h2`` a la variable ``$text-color ``.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Sass_Codes/store-data-with-sass-variables.html)

<a name="Nest"></a>
### Nest CSS with Sass

Sass permite anidar reglas CSS, que es una forma útil de organizar una hoja de estilo.

Normalmente, cada elemento está dirigido a una línea diferente para darle estilo, así:

```
nav {
  background-color: red;
}

nav ul {
  list-style: none;
}

nav ul li {
  display: inline-block;
}
```
Para un proyecto grande, el archivo CSS tendrá muchas líneas y reglas. Aquí es donde la anidación puede ayudar a organizar su código al colocar reglas de estilo secundario dentro de los elementos principales respectivos:

```
nav {
  background-color: red;

  ul {
    list-style: none;

    li {
      display: inline-block;
    }
  }
}
```
Use la técnica de anidación que se muestra arriba para reorganizar las reglas CSS para ambos elementos secundarios del elemento ``.blog-post``. Para fines de prueba el ``h1`` debe aparecer antes que el elemento ``p``,

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Sass_Codes/nest-css-with-sass.html)

<a name="Reusable_CSS"></a>
### Create Reusable CSS with Mixins

En Sass, un mixin es un grupo de declaraciones CSS que se pueden reutilizar en toda la hoja de estilos.

Las nuevas funciones de CSS toman tiempo antes de que se adopten por completo y estén listas para usar en todos los navegadores. A medida que se agregan características a los navegadores, las reglas CSS que las usan pueden necesitar prefijos de proveedor. Considere "box-shadow":

```
div {
  -webkit-box-shadow: 0px 0px 4px #fff;
  -moz-box-shadow: 0px 0px 4px #fff;
  -ms-box-shadow: 0px 0px 4px #fff;
  box-shadow: 0px 0px 4px #fff;
}
```
Es una gran cantidad de tipeo reescribir esta regla para todos los elementos que tienen una ``box-shadow``, o cambiar cada valor para probar diferentes efectos. Los mixins son como funciones para CSS. Aquí está cómo escribir uno:

```
@mixin box-shadow($x, $y, $blur, $c){ 
  -webkit-box-shadow: $x $y $blur $c;
  -moz-box-shadow: $x $y $blur $c;
  -ms-box-shadow: $x $y $blur $c;
  box-shadow: $x $y $blur $c;
}
```

La definición comienza con ``mixin`` seguido de un nombre personalizado. Los parámetros ($x, $y, $blur, and $c) son opcionales.Ahora, cada vez que se necesita una regla de ``box-shadow``, solo una línea que llama al mixin reemplaza tener que escribir todos los prefijos de proveedor. Se llama a un mixin con la directiva ``@include``:

```
div {
  @include box-shadow(0px, 0px, 4px, #fff);
}
```
Escribe un mixin para ``border-radius`` y dele un parámetro ``$radius``. Debería usar todos los prefijos de proveedor del ejemplo. Luego use el mixin de border-radius para darle al ejemplo ``#awesome`` un radio de borde de 15px.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Sass_Codes/create-reusable-css-with-mixins.html)

<a name="Logic"></a>
### Use @if and @else to Add Logic To Your Styles 

La directiva ``@if`` en Sass es útil para probar un caso específico: funciona igual que la instrucción if JavaScript.

```
@mixin make-bold($bool) {
  @if $bool == true {
    font-weight: bold;
  }
}
```
Y al igual que en JavaScript, ``@else if`` y ``@else`` prueban más condiciones:

```
@mixin text-effect($val) {
  @if $val == danger {
    color: red;
  }
  @else if $val == alert {
    color: yellow;
  }
  @else if $val == success {
    color: green;
  }
  @else {
    color: black;
  }
}
```

Cree un mixin llamado ``border-stroke `` que tome un parámetro ``$val``. El mixin debe verificar las siguientes condiciones usando ``@if``, ``@else if``y ``@else``:

```
light - 1px solid black
medium - 3px solid black
heavy - 6px solid black
```
Sí, ``$val`` no es ``light``, ``medium`` o ``heavy``, el borde debe establecerse en ``none``.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Sass_Codes/use-if-and-else-to-add-logic-to-your-styles.html)

<a name="Loop"></a>
### Use @for to Create a Sass Loop

La directiva ``@for`` agrega estilos en bucle muy similares a un bucle for en JavaScript.

``@for`` se usa de dos maneras: "inicio hasta final" o "principio a fin". La principal diferencia es que el inicio hasta el final , excluye el número final como parte del recuento, y el principio a fin incluye el número final como parte del recuento.

Aquí un ejemplo de through (incluye el último número):

```
@for $i from 1 through 12 {
  .col-#{$i} { width: 100%/12 * $i; }
}
```

la parte ``#{$i}`` es la sintaxis para combinar una variable ``i`` con texto para formar una cadena. Cuando el archivo Sass se convierte a CSS, se ve así:

```
.col-1 {
  width: 8.33333%;
}

.col-2 {
  width: 16.66667%;
}

...

.col-12 {
  width: 100%;
}
```

Esta es una forma poderosa de crear un diseño de cuadrícula. Ahora tiene doce opciones para anchos de columna disponibles como clases CSS.

Escribe una directiva ``@for`` que tome una variable ``$j`` que va del 1 al 6.( en vez de usar through  seria to)

Debería crear 5 clases llamadas ``text-1`` a ``text-5`` donde cada una tiene un tamaño de fuente establecido en 15px multiplicado por el índice.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Sass_Codes/use-for-to-create-a-sass-loop.html)

<a name="List"></a>
### Use @each to Map Over Items in a List

<a name="while"></a>
### Apply a Style Until a Condition is Met with @while

<a name="Split"></a>
### Split Your Styles into Smaller Chunks with Partials

<a name="Extend"></a>
### Extend One Set of CSS Styles to Another Element
