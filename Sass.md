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

El último desafío mostró cómo la directiva ``@for`` usa un valor inicial y final para recorrer un cierto número de veces. Sass también ofrece la directiva ``@each`` que recorrer cada elemento en un lista o mapa. En cada iteración, la variable se asigna al valor actual de lista o mapa.

```
@each $color in blue, red, green {
  .#{$color}-text {color: $color;}
}
```
Un mapa tiene una sintaxis ligeramente diferente. Aquí hay un ejemplo:
```
$colors: (color1: blue, color2: red, color3: green);

@each $key, $color in $colors {
  .#{$color}-text {color: $color;}
}
```
Tenga en cuenta que la variable ``$key`` es necesaria para hacer referencia a las claves en el mapa. De lo contrario, el CSS compilado tendría ``color1, color2`` ... en el. Los dos ejemplos de código anteriores se convierten en el siguiente CSS:
```
.blue-text {
  color: blue;
}

.red-text {
  color: red;
}

.green-text {
  color: green;
}
```
Escriba una directiva ``@each`` que pase por una lista: ``blue, black, red`` y asigne a cada variable a una clase ``.color-bg`` donde la parte de "color" cambia para cada elemento. Cada clase debe establecer el color de fondo del color respectivo.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Sass_Codes/use-each-to-map-over-items-in-a-list.html).

<a name="while"></a>
### Apply a Style Until a Condition is Met with @while

La directiva ``@while`` es una opción con una funcionalidad similar al bucle while de JavaScript. Crea reglas CSS hasta que se cumpla una condición.

El desafío ``@for`` dio un ejemplo para crear un sistema de cuadrícula simple. Esto también puede funcionar con ``@while``.

```
$x: 1;
@while $x < 13 {
  .col-#{$x} { width: 100%/12 * $x;}
  $x: $x + 1;
}
```

Primero defina una variable ``$x`` y configúrela en 1.Luego, use la directiva @while para crear un sistema de cuadrícula mientras ``$x`` es menos que 13. Después de configurar la regla CSS para el ancho, ``$x`` se incrementa en 1 para evitar un bucle infinito.

Use ``@while`` para crear una serie de clases con diferentes tamaños de fuente ``font-size``.

Debe haber 5 clases diferentes de ``text-1`` hasta ``text-5``. Luego establezca el font-size en 15 px multiplicado por el número de índice actual. Asegúrate de evitar un bucle infinito.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Sass_Codes/apply-a-style-until-a-condition-is-met-with-while.html)

<a name="Split"></a>
### Split Your Styles into Smaller Chunks with Partials

Los _partials_ en Sass son archivos separados que contienen segmentos de código CSS. Estos se importan y se usan en otros archivos Sass. Esta es una excelente manera de agrupar código similar en un módulo para mantenerlo organizado.

Los nombres para los partials comienzan con el carácter de subrayado ``_`` que le dice a Sass que es un pequeño segmento de CSS y que no debe convertirlo en un archivo CSS. Además, los archivos Sass terminan con la extensión de .scss. Para llevar el código parcial a otro archivo Sass, usa la directiva ``@import``.

Por ejemplo, si todos sus mixins se guardan en un parcial llamado ``_mixins.scss``, y se necesitan en el archivo "main.css", esta es la forma de usarlo en el archivo principal:

```
// In the main.scss file

@import 'mixins'
```
Tenga en cuenta que el subrayado y la extensión de archivo no son necesarios en la declaración de importación: Sass entiende que es parcial. Una vez que se importa un parcial a un archivo, todas las variables, mixins y otros códigos están disponibles para su uso.

Escriba una intrucción ``@import`` para importar un parcial llamado ``_variables.scss`` en el archivo main.scss.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Sass_Codes/split-your-styles-into-smaller-chunks-with-partials.html)

<a name="Extend"></a>
### Extend One Set of CSS Styles to Another Element

Sass tiene una característica llamada ``extend`` que facilita tomar prestadas las reglas CSS de un elemento y construir sobre ellas en otro.

Por ejemplo, el siguiente bloque de reglas CSS diseña una clase ``.panel``. Tiene un ``background-color``, ``height `` y ``border``.

```
.panel{
  background-color: red;
  height: 70px;
  border: 2px solid green;
}
```

Ahora quieres otro panel llamado ``.big-panel``. Tiene la mismas propiedades base que el ``.panel``, pero también necesita un ``width `` y un ``font-size``. Es posible copiar y pegar las reglas CSS iniciales de .panel, pero el código se vuelve repetitivo a medida que agrega más tipos de paneles. La directiva ``extend`` es una manera simple de reutilizar las reglas escritas para un elemento, luego agrega más para otro:

```
.big-panel{
  @extend .panel;
  width: 150px;
  font-size: 2em;
}
```
El ``.big-panel `` tendrá las mismas propiedades que .panel`` además de los nuevos estilos.

Haga una clase ``.info-important`` que extienda ``.info`` y que también tenga un ``background-color`` establecido como magenta.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Sass_Codes/extend-one-set-of-css-styles-to-another-element.html)