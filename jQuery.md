# jQuery

## Introduction to jQuery

jQuery es una de las muchas bibliotecas para JavaScript. Está diseñada para simplificar las secuencias de comandos realizadas en el lado del cliente. La característica mas reconocible de jQuery es su sintaxis de signo dólar ``$``. Con él, puede manipular fácilmente elementos, crear animaciones y manejar eventos de entrada.

__Upcoming Lessons__

* [Learn How Script Tags and Document Ready Work](#Ready_Work)
* [Target HTML Elements with Selectors Using jQuery](#Using_jQuery)
* [Target Elements by Class Using jQuery](#Class_Using_jQuery)
* [Target Elements by id Using jQuery](#id_Using_jQuery)
* [Delete Your jQuery Functions](#jQuery_Functions)
* [Target the Same Element with Multiple jQuery Selectors](#jQuery_Selectors)
* [Remove Classes from an Element with jQuery](#Remove_Classes)
* [Change the CSS of an Element Using jQuery](#Change_the_CSS)
* [Disable an Element Using jQuery](#Disable_Element)
* [Change Text Inside an Element Using jQuery](#Change_Text)
* [Remove an Element Using jQuery](#Remove_Element)
* [Use appendTo to Move Elements with jQuery](#appendTo)
* [Clone an Element Using jQuery](#Clone)
* [Target the Parent of an Element Using jQuery](#Target_Parent)
* [Target the Children of an Element Using jQuery](#Target_Children)
* [Target a Specific Child of an Element Using jQuery](#Specific_Child)
* [Target Even Elements Using jQuery](#Even_Elements)
* [Use jQuery to Modify the Entire Page](#Modify)


<a name="Ready_Work"></a>
### Learn How Script Tags and Document Ready Work.
Ahora estamos listos para aprender jQuery, la herramienta JavaScript más popular de todos los tiempos.

Antes de que podamos comenzar a usar jQuery, necesitamos agregar algunas cosas a nuestro HTML.

Primero, agregue un elemento de ``script`` en la parte suprior de su página. Asegúrese de cerrarlo en la siguiente línea.

Su navegador ejecutará cualquier JavaScript dentro de un elemento de script, incluido jQuery.

Dentro de su elemento de ``script``, agregue este código: ``$(document).ready(function() {`` a su script. Luego ciérrelo en la siguiente línea ( aún dentro de su elemento script) con : ``});``.

 Aprenderemos más sobre las ``function`` más adelante. Lo importante es saber que el código que coloque dentro de estas functions se ejecutará tan pronto como su navegador haya cargado su página.

Esto es importante porque sin una `` document ready function``, su código puede ejecutarse antes de que se procese su HTML, lo que causaría errores.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/jQuery_Codes/learn-how-script-tags-and-document-ready-work.html)

<a name="Using_jQuery"></a>
### Target HTML Elements with Selectors Using jQuery

Ahora tenemos una `` document ready function ``.

Ahora escribamos nuestra primera declaración jQuery. Todas las funciones de jQuery comienzan con un $, generalmente denominado operador de dólar o bling.

jQuery a menudo selecciona un elemento HTML con un selector, luego hace algo a ese elemento.

Por ejemplo, hagamos que todos los elementos ``button`` reboten. Simplemente agregue este código dentro de su función document ready:

`` $("button").addClass("animated bounce");`` 

Tenga en cuenta que ya hemos incluido la biblioteca jQuery y Animate.css en segundo plano para que pueda usarla en el editor. Entonces está utilizando jQuery para aplicar la clase ``bounce`` de Animate.css a los elementos button.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/jQuery_Codes/target-html-elements-with-selectors-using-jquery.html)

<a name="Class_Using_jQuery"></a>
### Target Elements by Class Using jQuery

¿Ves cómo hicimos rebotar todos los botones? Los seleccionamos con ``$("button")``, luego les agregamos algunas clases CSS con ``.addClass("animated bounce");``.

Acaba de utilizar la función ``.addClass()`` de jQuery, que le permite agregar clases a los elementos.

Primero, apuntemos bien sus elementos ``div`` con la clase ``well`` usando el selector ``$(".well")``.

Tenga en cuenta que, al igual con las declaraciones CSS, escriba ``.`` antes del nombre de la clase.

Luego use la función ``.addClass()`` para agregar las clases ``animated`` ``shake``.

Por ejemplo, puede hacer que todos los elementos con la clase ``text-primary`` se muevan agregue lo siguiente a su función de `` document ready function`` :

``$(".text-primary").addClass("animated shake");`` 

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/jQuery_Codes/target-elements-by-class-using-jquery.html)

<a name="id_Using_jQuery"></a>
### Target Elements by id Using jQuery

También puede elegir sus elementos por sus atributos de id.

Primero apunte a su elemento button con el ir ``target3`` usando el selector ``$("#target3")``.

Tenga en cuenta que al igual que con las declaraciones CSS, escribe un ``#`` antes del nombre de id.

Luego use la función ``.addClass()`` de jQuery para agregar las clase ``animated`` y ``fadeOut``.

Así es como se desvanecería el elemento del button con el id target6: 

``$("#target6").addClass("animated fadeOut")`` 

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/jQuery_Codes/target-elements-by-id-using-jquery.html)

<a name="jQuery_Functions"></a>
### Delete Your jQuery Functions

Esta animaciones fueron geniales al principio, pero ahora se están volviendo un poco molestas.

Elimine las tres funciones de jQuery de su función de ``document ready function`` pero deje su función "document ready function" intacta.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/jQuery_Codes/delete-your-jquery-functions.html)

<a name="jQuery_Selectors"></a>
### Target the Same Element with Multiple jQuery Selectors

Ahora que conoce tres formas de seleccionar elementos, por tipo: ``$("button")`` , por clase ``$(".btn")`` , por id `` $("#target1")``. 

Aunque es posible agregar varias clases en una sola llamada ``addClass()``, agreguemos las al mismo elemento de tres maneras distintas.

Usando ``.addClass()`` , agregue solo una clase a la vez al mismo elemento, de tres maneras diferentes:

Agregue la clase ``animated`` a todos los elementos con el tipo ``button``.

Agregue la clase ``shake`` a todos los elementos con la clase ``.btn``.

Agregue la clase ``btn-primary`` a los botones con el id ``#target1``.

Nota: Solo debe apuntar a un elemento y agregar solo una clases a la vez. En total, sus tres selectores individuales terminarán agregando las tres clases shake, animated y btn-primary a #target1.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/jQuery_Codes/target-the-same-element-with-multiple-jquery-selectors.html)

<a name="Remove_Classes"></a>
### Remove Classes from an Element with jQuery

De la misma manera que puede agregar clases a un elemento con la función ``addClass()`` de jQuery, puede eliminarlas con la función ``removeClass()`` de jQuery. 

Así es como lo haría para un botón específico:

``$("#target2").removeClass("btn-default");`` 

Eliminemos la clase ``btn-default`` de todos nuestros elemento de botón.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/jQuery_Codes/remove-classes-from-an-element-with-jquery.html)

<a name="Change_the_CSS"></a>
### Change the CSS of an Element Using jQuery

También podemos cambiar el CSS de un elemento HTML directamente con jQuery.

jQuery tiene una función llamada ``.css()`` que le permite cambiar el CSS de un elemento.

Así cambiaríamos su color a azul:

``$("#target1").css("color", "blue");`` 

Esto es ligeramente diferentes de una declaración CSS normal, porque la propiedad CSS y su valor están entre comillas y separador por una coma en lugar de dos puntos.

Elimine sus selectores jQuery, dejando document ready function vacío.

Seleccione ``target1`` y cambie su color a rojo.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/jQuery_Codes/change-the-css-of-an-element-using-jquery.html)

<a name="Disable_Element"></a>
### Disable an Element Using jQuery

También puede cambiar las propiedades que no son CSS de los elementos HTML con jQuery. Por ejemplo, puede deshabilitar los botones.

Cuando deshabilita un botón, aparecerá atenuado y ya no se podrá hacer clic en él.

jQuery tiene una función llamada ``.prop()`` que le permite ajustar las propiedades de los elementos.

Así es como deshabilitaría todos los botones:

`` $("button").prop("disabled", true);``

Deshabilita  solo el botón target1.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/jQuery_Codes/disable-an-element-using-jquery.html)

<a name="Change_Text"></a>
### Change Text Inside an Element Using jQuery



<a name="Remove_Element"></a>
### Remove an Element Using jQuery

<a name="appendTo"></a>
### Use appendTo to Move Elements with jQuery

<a name="Clone"></a>
### Clone an Element Using jQuery

<a name="Target_Parent"></a>
### Target the Parent of an Element Using jQuery

<a name="Target_Children"></a>
### Target the Children of an Element Using jQuery

<a name="Specific_Child"></a>
### Target a Specific Child of an Element Using jQuery

<a name="Even_Elements"></a>
### Target Even Elements Using jQuery

<a name="Modify"></a>
### Use jQuery to Modify the Entire Page
