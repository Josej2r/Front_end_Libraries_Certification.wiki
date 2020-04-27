# Bootstrap

## Introduction to the Bootstrap Challenges

Bootstrap es un marco de front-end utilizando para diseñar páginas web receptivas y aplicaciones web. Se necesita un enfoque móvil primero para el desarrollo web. Bootstrap incluye estilos y clases CSS preconstruidos, además de algunas funciones de JavaScript. Bootstrap utiliza un diseño de cuadrícula de 12 columnas receptivo y tiene plantillas de diseños para:

* buttons
* images
* tables 
* forms 
* navigation

Para saber más sobre esto y cómo incluir Bootstrap en sus propios proyectos, visite [Bootstrap](https://getbootstrap.com/docs/4.1/getting-started/introduction/)

Esta sección presenta algunas de las formas de usar Bootstrap en sus proyectos web.


__Upcoming Lessons__

* [Use Responsive Design with Bootstrap Fluid Containers](#Responsive_Design_Bootstrap)
* [Make Images Mobile Responsive](#Images_Mobile_Responsive)
* [Center Text with Bootstrap](#Center_Text)
* [Create a Bootstrap Button](#Bootstrap_Button)
* [Create a Block Element Bootstrap Button](#Block_Element)
* [Taste the Bootstrap Button Color Rainbow](#Color_Rainbow)
* [Call out Optional Actions with btn-info](#Call_out_Optional)
* [Warn Your Users of a Dangerous Action with btn-danger](#btn_danger)
* [Use the Bootstrap Grid to Put Elements Side By Side](#Side_By_Side)
* [Ditch Custom CSS for Bootstrap](#Ditch_Custom)
* [Use a span to Target Inline Elements](#span)
* [Create a Custom Heading](#Custom_Heading)
* [Add Font Awesome Icons to our Buttons](#Font_Awesome_Icons)
* [Add Font Awesome Icons to all of our Buttons](#Font_Awesome_Icons_all)
* [Responsively Style Radio Buttons](#Radio_Buttons)
* [Responsively Style Checkboxes](#Checkboxes)
* [Style Text Inputs as Form Controls](#Form_Controls)
* [Line up Form Elements Responsively with Bootstrap](#Line_up_Form)
* [Create a Bootstrap Headline](#Bootstrap_Headline)
* [House our page within a Bootstrap container-fluid div](#container_fluid_div)
* [Create a Bootstrap Row](#Bootstrap_Row)
* [Split Your Bootstrap Row](#Split_Bootstrap_Row)
* [Create Bootstrap Wells](#Bootstrap_Wells)
* [Add Elements within Your Bootstrap Wells](#Your_Bootstrap_Wells)
* [Apply the Default Bootstrap Button Style](#Bootstrap_Button_Style)
* [Create a Class to Target with jQuery Selectors](#jQuery_Selectors)
* [Add id Attributes to Bootstrap Elements](#Add_id_Attributes)
* [Label Bootstrap Wells](#Label_Bootstrap_Wells)
* [Give Each Element a Unique id](#Unique_id)
* [Label Bootstrap Buttons](#Label_Bootstrap_Buttons)
* [Use Comments to Clarify Code](#Clarify_Code)


<a name="Responsive_Design_Bootstrap"></a> 
### Use Responsive Design with Bootstrap Fluid Containers

En la sección de HTML5 y CSS de freeCodeCamp creamos una aplicación Cat Photo. Ahora volvamos a ello. Esta vez, lo diseñaremos utilizando el popular framework de CSS Bootstrap.

Bootstrap determinará qué tan ancha es su pantalla y responderá cambiando el tamaño de sus elementos HTML, de ahí el nombre de diseño receptivo.

Con un diseño receptivo, no es necesario diseñar una versión móvil de su estilo web. Se verá bien en dispositivos con pantalla de cualquier ancho.

Puede agregar Bootstrap a cualquier aplicación agregando el siguiente código en la parte superior de su HTML:

```
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css" integrity="sha384-BVYiiSIFeK1dGmJRAkycuHAHRg32OmUcww7on3RYdg4Va+PmSTsz/K68vbdEjh4u" crossorigin="anonymous"/>
```
En este caso, ya lo hemos agregado para usted a esta página detrás de escena. Tenga en cuenta que usar ``>`` o `` />`` para cerrar la etiqueta de link es aceptable.

Para comenzar, debemos anidar todo nuestro HTML (excepto la etiqueta de link y el elemento de style) en un elemento div con la clase container-fluid.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Bootstrap_Codes/use-responsive-design-with-bootstrap-fluid-containers.html)

<a name="Images_Mobile_Responsive"></a> 
### Make Images Mobile Responsive 

Primero, agregue una nueva imagen debajo de la existente. Establezca su atributo src en ``https://bit.ly/fcc-running-cats``.

Sería genial si esta imagen pudiera ser exactamente el ancho de la pantalla de nuestro teléfono.

Afortunadamente, con Bootstrap, todo lo que necesitamos hacer es agregar la clase ``img-responsive`` a su imagen. Haga esto, y la imagen debe ajustarse perfectamente al ancho de su página.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Bootstrap_Codes/make-images-mobile-responsive.html)

<a name="Center_Text"></a> 
### Center Text with Bootstrap

Ahora que estamos usando Bootstrap, podemos centrar nuestro elemento de encabezado para que se vea mejor. Todo lo que necesitamos hacer es agregar es la clase ``text-cente`` a nuestro elemento h2.

Recuerde que puede agregar varias clases al mismo elemento separando cada una de ellas con una espacio como este:

``<h2 class="red-text text-center">your text</h2>``

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Bootstrap_Codes/center-text-with-bootstrap.html)

<a name="Bootstrap_Button"></a> 
### Create a Bootstrap Button

Bootstrap tiene sus propios estilos para elementos de botón, que se ven mucho mejor que los HTML simples.

Crea un nuevo elemento de ``button`` debajo de tu foto grande. Déle las clases ``btn`` y ``btn_default`` , así como el texto "Like".

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Bootstrap_Codes/create-a-bootstrap-button.html)

<a name="Block_Element"></a> 
### Create a Block Element Bootstrap Button

Normalmente, los elementos de sus ``button`` con las clases ``btn`` y ``btn-defualt`` son tan anchos como el texto que contienen. Por ejemplo:

```
<button class="btn btn-default">Submit</button>
```
Este botón sería tan ancho como la palabra "Submit".

Al hacer elementos de bloque con la clase adicional de ``btn-block``, su botón se estirará para llenar todo el espacio horizontal de su página y cualquier elemento que lo siga fluirá a una nueva línea debajo del bloque.

``<button class="btn btn-default btn-block">Submit</button>``

Este botón ocuparía el 100% del ancho disponible.

Tenga en cuenta que estos botones todavía necesitan la clase ``btn``.

Agregue la clase ``btn-block`` de Bootstrap a su botón.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Bootstrap_Codes/create-a-block-element-bootstrap-button.html)

<a name="Color_Rainbow"></a> 
### Taste the Bootstrap Button Color Rainbow

La clase ``btn-primary`` es el color principal que usará en su aplicación. Es útil para resaltar las acciones que desea que realice su usuario.

Reemplace la clase ``btn-default`` por `` btn-primary`` en su botón.

Tenga en cuenta que este botón seguirá necesitando las clases de ``btn`` y ``btn-block``.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Bootstrap_Codes/taste-the-bootstrap-button-color-rainbow.html)


<a name="Call_out_Optional"></a> 
### Call out Optional Actions with btn-info

Bootstrap viene con varios colores predefinidos para botones. La clase ``btn-info`` se usa para llamar la atención sobre acciones opcionales que el usuario puede realizar.

Cree un nuevo botón Bootstrap block-level debajo del botón de Like con el texto "Info", y agregue las clases de ``btn-info`` y ``btn-block`` de Bootstrap.

Tenga en cuenta que estos botones todavía necesitan las clases de btn y btn-block.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Bootstrap_Codes/call-out-optional-actions-with-btn-info.html)

<a name="btn_danger"></a> 
### Warn Your Users of a Dangerous Action with btn-danger

Bootstrap viene con varios colores predefinidos para botones. La clase ``btn-danger`` es el color del botón que usará para notificar a los usuarios que el botón realiza una acción destructiva, como eliminar una foto de gato.

Crea un botón con el texto, "Delete" y dale la clase ``btn-danger``.

Tenga en cuenta que estos botones todavía necesitan las clases ``btn`` y ``btn-block``.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Bootstrap_Codes/warn-your-users-of-a-dangerous-action-with-btn-danger.html)

<a name="Side_By_Side"></a> 
### Use the Bootstrap Grid to Put Elements Side By Side

Bootstrap utiliza un sistema de cuadrícula de 12 columnas que facilita la colocación de elementos en filas y especifica el ancho relativo de cada elemento. La mayoría de las clases de Bootstrap se pueden aplicar a un elemento div.

Bootstrap tiene diferentes atributos de ancho de columna que usa dependiendo de qué tan ancha sea la pantalla del usuario. Por ejemplo, los teléfonos tienen pantallas estrechas y las computadoras portátiles tienen pantallas mas anchas.

Tomemos, por ejemplo, la clase ``col-md-*`` de Bootstrap. Aquí, ``md`` significa medio, y ``*`` es un número que especifica cuántas columnas de ancho debe tener el elemento. En este caso, el ancho de columna de una elemento es una pantalla de tamaño mediano, como una computadora portátil.

En la aplicación, Cat Photo que estamos creando, usaremos ``col-xs-*`` donde xs significa extra pequeño ( como una pantalla de teléfono móvil extra pequeña), y ``*`` es el número de columnas que especifica cuántas columnas de ancho el elemento debe ser.

Coloque los botones, Like, Info, Delete uno al lado del otro anidando los tres dentro de un elemento ``<div class="row"> ``, luego cada uno de ellos dentro de un elemento `` <div class="col-xs-4">`` .

La clase fija ``row`` se aplica a un ``div`` y los botones mismos se pueden anidar dentro de ella.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Bootstrap_Codes/use-the-bootstrap-grid-to-put-elements-side-by-side.html).


<a name="Ditch_Custom"></a> 
### Ditch Custom CSS for Bootstrap

Podemos limpiar nuestro código y hacer que nuestra aplicación Cat Photo parezca más convencional usando los estilos integrados de Bootstrap en lugar de los estilos personalizados de que creamos anteriormente.

No se preocupe, habrá más tiempo para personalizar nuestro CSS más adelante.

Elimine las declaraciones de CSS .red-text, p y smaller-image de su elemento style para que las únicas declaraciones que quedan en su elemento de style sea h2 y border-green-thinck.

Luego elimine el elemento p que contiene un enlace muerto. Luego, elimine la clase de red-text de su elemento h2 y reemplácela por la clase ``text-primary``  de bootstrap.

Finalmente, la clase ``smaller-image`` de su primer elemento ``img`` y reemplácela con la clase ``img-responsive``.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Bootstrap_Codes/ditch-custom-css-for-bootstrap.html)

<a name="span"></a> 
### Use a span to Target Inline Elements

Puede usar spans para crear elementos en línea. ¿Recuerdas cuando usamos la clase ``btn-block`` para hacer que el botón llene toda la fila?

Al usar el elemento span en línea, puede colocar varios elementos en la misma línea e incluso diseñar diferentes partes de la misma línea de manera diferente.

Anide la palabra "love" en su elemento "Things cats love" a continuación dentro de un elemento ``span``. Luego, dale a ese lapso la clase de ``text-danger`` para que sea rojo.

Así es como haría esto con el elemento "Top 3 things cats hate":

`` <p>Top 3 things cats <span class="text-danger">hate:</span></p>``

El código son la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Bootstrap_Codes/use-a-span-to-target-inline-elements.html)

<a name="Custom_Heading"></a> 
### Create a Custom Heading

Haremos un encabezado simple para nuestra aplicación Cat Photo al poner el título y la imagen relajante del gato en la misma fila.

Recuerde, Bootstrap utiliza un sistema de cuadrícula sensible, que facilita colocar elementos en filas y especificar el ancho relativo de cada elemento. La mayoría de clases de Bootstrap se pueden aplicar a un elemento div.

Anide su primera imagen y su elemento h2 dentro de un solo elemento ``<div class = "row">``. Anide su elemento h2 dentro de una ``<div class = "col-xs-8">`` y su imagen en una ``<div class = "col-xs-4">`` para que estén en la misma línea.

¿Te das cuenta de que la imagen ahora tiene el tamaño adecuado para ajustarse a lo largo del texto?.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Bootstrap_Codes/create-a-custom-heading.html)

<a name="Font_Awesome_Icons"></a> 
### Add Font Awesome Icons to our Buttons 

Font Awesome es una biblioteca conveniente de íconos. Estos iconos pueden ser wefonts o gráficos vectoriales. Estos iconos se tratan como las fuentes. Puede especificar su tamaño usando píxeles, y asumirán el tamaño de fuente de sus elementos HTML principales.

Puede incluir Font Awesome en cualquier aplicación agregando el siguiente código en la parte superior de su HTLM:

```
<link rel="stylesheet" href="https://use.fontawesome.com/releases/v5.8.1/css/all.css" integrity="sha384-50oBUHEmvpQ+1lW4y57PTFmhCaXp0ML5d60M1M7uH2+nqUivzIebhndOJK28anvf" crossorigin="anonymous">
```

En este caso, ya lo hemos agregado para usted a esta página detrás de la escena. 

El elemento ``i`` se usó originalmente para poner otros elementos en cursiva, pero ahora se usa comúnmente para iconos. Puede agregar las clases Font Awesome al elemento i para convertirlo en un icono por ejemplo:

```
<i class="fas fa-info-circle"></i>
```
Tenga en cuenta que el elemento span también es aceptable para su uso con iconos. 

Use Font Awesome para agregar un ícono de pulgar ``thumbs-up`` al botón de Like , dándole un elemento i con las clases ``fas`` y ``fa-thumbs-up``. Asegúrese de mantener el texto "Like" al lado del icono.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Bootstrap_Codes/add-font-awesome-icons-to-our-buttons.html)

<a name="Font_Awesome_Icons_all"></a> 
### Add Font Awesome Icons to all of our Buttons

Font Awesome es un biblioteca conveniente de iconos. Estos iconos puedes ser fuentes web o gráficos vectoriales. Estos iconos se tratan como las fuentes. Puede especificar su tamaño utilizando píxeles, y asumirán el tamaño de fuente sus elementos HTML principales.

Use Font Awesome para agregar un icono de círculo de información ``info-circle`` a su botón de información y un icono de ``trash``a su botón de eliminación.

Nota: el elemento ``span`` es una alternativa aceptable al elemento ``i`` para las instrucciones a continuación.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Bootstrap_Codes/add-font-awesome-icons-to-all-of-our-buttons.html)

<a name="Radio_Buttons"></a> 
### Responsively Style Radio Buttons

También puede usar las clases ``col-xs-*`` de Bootstrap en elementos de ``form``. De esta manera, nuestros botones de opción se distribuirán uniformemente por la página, independientemente de la amplitud de la resolución de la pantalla.

Anide ambos botones de radio dentro de un elemento ``<div class="row"> ``. Luego anide cada uno de ellos dentro de un elemento ``<div class = "col-xs-6"> ``.

Nota: Como recordatorio, los botones de radio son elementos de ``input`` de tipo ``radio``.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Bootstrap_Codes/responsively-style-radio-buttons.html)

<a name="Checkboxes"></a> 
### Responsively Style Checkboxes

Como las clases ``col-xs-*`` de Bootstrap se aplican a todos los elementos de formulario, también puedes usarlas en tus casillas de verificación. De esta manera, las casillas de verificación se distribuirán uniformemente por la página, independientemente de qué tan amplia sea la resolución de la pantalla.

Anide las tres casillas de verificación en un elemento ``<div class = "row">``. Luego anide cada uno de ellos en un elemento ``<div class="col-xs-4"> ``.

El código con la solución se encuentra aquí: [Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Bootstrap_Codes/responsively-style-checkboxes.html)

<a name="Form_Controls"></a> 
### Style Text Inputs as Form Controls

Puede agregar el icono de Font Awesome ``fa-paper-plane`` agregando ``<i class="fa fa-paper-plane"></i>``
dentro del elemento de button submit.

Dele al campo de entrada de texto la clase ``form-control``
Dele al botón de submit de su formulario las clases de ``btn`` `` btn-primary``. También dele a ese botón el icono de Font Awesome ``fa-paper-plane``.

Todos los elementos textuales ``<input>``,``<textarea>`` y ``<select>``, con la clase ``.form-control`` teniendo un ancho del 100%.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Bootstrap_Codes/style-text-inputs-as-form-controls.html)

<a name="Line_up_Form"></a> 
### Line up Form Elements Responsively with Bootstrap

Ahora obtengamos su input de formulario y su button en la misma línea. Haremos esto de la misma manera que antes: usando un elemento div con la class row y otros elementos  div dentro de él usando la clase ``col-xs-*``.

Anide tanto el input de su formulario como el botton submit dentro de un div con la clase row. Anide la entrada input con la clase ``col-xs-7``. Anide el botón de submit en un elemento con la clase ``col-xs-5 ``.

Este es el último desafío que haremos para nuestra aplicación Cat Photo por ahora. !Esperamos que hayas disfrutado aprendiendo Font Awesome, Bootstrap y un diseño receptivo!.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Bootstrap_Codes/line-up-form-elements-responsively-with-bootstrap.html)

<a name="Bootstrap_Headline"></a> 
### Create a Bootstrap Headline

Ahora construyamos algo desde cero para practicar nuestra habilidades HTML, CSS y Bootstrap.

Construiremos un patio de juegos jQuery, que pronto pondremos en uso en nuestro desafíos jQuery.

Para empezar, cree un elemento h3, con el texto ``jQuery Playground ``.

Colorea tu elemento h3 con la clase de Bootstrap text-primary y céntralo con la clase text-center de Bootstrap.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Bootstrap_Codes/create-a-bootstrap-headline.html).

<a name="container_fluid_div"></a> 
### House our page within a Bootstrap container-fluid div

Ahora, asegurémonos de que todo el contenido de su página responda a dispositivos móviles.

Anidemos su elemento h3 dentro de un elemento div con la clase ``container-fluid``.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Bootstrap_Codes/house-our-page-within-a-bootstrap-container-fluid-div.html)

<a name="Bootstrap_Row"></a> 
### Create a Bootstrap Row

Ahora crearemos una fila Bootstrap para nuestro elementos en línea.

Cree un elemento div debajo de la etiqueta h3 con una clase row.
El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Bootstrap_Codes/create-a-bootstrap-row.html)

<a name="Split_Bootstrap_Row"></a> 
### Split Your Bootstrap Row

Ahora que tenemos una fila Bootstrap, dividámosla en dos columnas para alojar nuestros elementos.

Cree dos elementos div dentro de su fila, ambos con la clase ``col-xs-6``.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Bootstrap_Codes/split-your-bootstrap-row.html)

<a name="Bootstrap_Wells"></a> 
### Create Bootstrap Wells

Bootstrap tiene una clase llamada ``well`` que puede crear una sensación visual de profundidad para sus columnas.

Anide un elemento div con la clase well dentro de cada uno de sus elementos ``col-xs-6``.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Bootstrap_Codes/create-bootstrap-wells.html)

<a name="Your_Bootstrap_Wells"></a> 
### Add Elements within Your Bootstrap Wells

Ahora tenemos varios elementos div en cada columna de nuestra fila. Esto es tan profundo como tendremos que ir. Ahora podemos agregar nuestro elementos de botón.

Anide tres elementos de button dentro de cada uno de sus elementos div.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Bootstrap_Codes/add-elements-within-your-bootstrap-wells.html)

<a name="Bootstrap_Button_Style"></a> 
### Apply the Default Bootstrap Button Style

Bootstrap tiene otra clase de botón llamada ``btn-default``.

Aplique las clases ``btn`` y ``btn-default`` a cada uno de los elementos de su botón.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Bootstrap_Codes/apply-the-default-bootstrap-button-style.html)

<a name="jQuery_Selectors"></a> 
### Create a Class to Target with jQuery Selectors

No todas las clases necesitan tener CSS correspondiente. A veces creamos clases solo con el propósito de seleccionar estos elementos más fácilmente usando jQuery.

Dele a cada uno de sus elementos button la clase ``target``.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Bootstrap_Codes/create-a-class-to-target-with-jquery-selectors.html)

<a name="Add_id_Attributes"></a> 
### Add id Attributes to Bootstrap Elements 

Recuerde que además de los atributos de clase, puede asignar a cada uno de sus elementos un atributo de identificación ``id``.

Cada id debe ser único para un elemento específico y usarse solo un vez por página.

Vamos a dar una especificación única a cada uno de nuestros elementos div con la clase well.

Recuerda que puedes darle a un elemento una identificación como esta:

``<div class="well" id="center-well"> `` 

Le daremos al well de la izquierda la identificación de ``left-well`` y al de la derecha ``right-well``.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Bootstrap_Codes/add-id-attributes-to-bootstrap-elements.html)

<a name="Label_Bootstrap_Wells"></a> 
### Label Bootstrap Wells

Para ser mas claros, etiquetemos nuestros dos well con sus identificadores.

Encima del well izquierdo, dentro de su elemento ``div`` ``col-xs-6`` agregue un elemento h4 con el texto ``#left-well``.

Encima del well derecho, dentro de su elemento ``div`` ``col-xs-6`` agregue un elemento h4 con el texto ``#rigth-well``

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Bootstrap_Codes/label-bootstrap-wells.html)

<a name="Unique_id"></a> 
### Give Each Element a Unique id

También queremos poder usar jQuery para apuntar a cada botón por su identificación única.

Dele a cada uno de sus botones una identificación única, comenzando con target1 y terminando con target6.

Asegúrese de que target1 a target3 estén en #left-well, y target4 a target6 estén en #right-well.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Bootstrap_Codes/give-each-element-a-unique-id.html)

<a name="Label_Bootstrap_Buttons"></a> 
### Label Bootstrap Buttons


Al igual que etiquetamos nuestros well, queremos etiquetar nuestros botones.

Dele a cada uno de los elementos de su botón el texto que corresponda al selector de su id.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Bootstrap_Codes/label-bootstrap-buttons.html)

<a name="Clarify_Code"></a> 
### Use Comments to Clarify Code

Cuando comenzamos a usar jQuery, modificaremos los elementos HTML sin necesidad de cambiarlos realmente en HTML.

Asegurémonos de que todos sepan que en realidad no deberían modificar ninguno de estos códigos directamente.

Recuerde que puede comenzar un comentario con ``<!--`` y finalizar un comentario con ``-->``.

Agregue un comentario en la parte superior de su HTML que diga `` Only change code above this line``.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/Bootstrap_Codes/use-comments-to-clarify-code.html)
