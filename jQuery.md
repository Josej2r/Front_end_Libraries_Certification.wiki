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

<a name="id_Using_jQuery"></a>
### Target Elements by id Using jQuery

<a name="jQuery_Functions"></a>
### Delete Your jQuery Functions

<a name="jQuery_Selectors"></a>
### Target the Same Element with Multiple jQuery Selectors

<a name="Remove_Classes"></a>
### Remove Classes from an Element with jQuery

<a name="Change_the_CSS"></a>
### Change the CSS of an Element Using jQuery

<a name="Disable_Element"></a>
### Disable an Element Using jQuery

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
