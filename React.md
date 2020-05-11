# React

## Introduction to the React Challenges

React, creado por Facebook, es una biblioteca de JavaScript de código abierto para construir interfaces de usuario. Se utiliza para crear componentes, manejar estado y accesorios, utilizar escuchas de eventos y ciertos métodos de ciclo de vida para actualizar los datos a medida que cambian.

React combina HTML con la funcionalidad de JavaScript para crear su propio lenguaje de marcado, JSX. Esta sección le presentará todos estos conceptos y cómo importarlos para usarlos en su propios proyectos.

__Upcoming Lessons__

* [Create a Simple JSX Element](#Simple_JSX)
* [Create a Complex JSX Element](#Complex_JSX)
* [Add Comments in JSX](#Comments)
* [Render HTML Elements to the DOM](#Render)
* [Define an HTML Class in JSX](#Define)
* [Learn About Self-Closing JSX Tags](#Self_Closing)
* [Create a Stateless Functional Component](#Create_Stateless)
* [Create a React Component](#Create_React_Component)
* [Create a Component with Composition](#Composition)
* [Use React to Render Nested Components](#Nested_Components)
* [Compose React Components](#Compose)
* [Render a Class Component to the DOM](#Class_Component)
* [Write a React Component from Scratch](#Write_Scratch)
* [Pass Props to a Stateless Functional Component](#Stateless_Functiona)
* [Pass an Array as Props](#Pass_Array_Props)
* [Use Default Props](#Default_Props)
* [Override Default Props](#Override)
* [Use PropTypes to Define the Props You Expect](#Props_You_Expect)
* [Access Props Using this.props](#Access_Props)
* [Review Using Props with Stateless Functional Components](#Review_Stateless)
* [Create a Stateful Component](#Create_Stateful_Component)
* [Render State in the User Interface](#Render_State)
* [Render State in the User Interface Another Way](#Render_State_Another_Way)
* [Set State with this.setState](#Set_State)
* [Bind 'this' to a Class Method](#Bind_this)
* [Use State to Toggle an Element](#State_Toggle)
* [Write a Simple Counter](#Simple_Counter)
* [Create a Controlled Input](#Controlled_Input)
* [Create a Controlled Form](#Controlled_Form)
* [Pass State as Props to Child Components](#Child_Components)
* [Pass a Callback as Props](#Callback_Props)
* [Use the Lifecycle Method componentWillMount](#componentWillMount)
* [Use the Lifecycle Method componentDidMount](#componentDidMount)
* [Add Event Listeners](#Event_Listeners)
* [Optimize Re-Renders with shouldComponentUpdate](#shouldComponentUpdate)
* [Introducing Inline Styles](#Inline_Styles)
* [Add Inline Styles in React](#Add_Inline)
* [Use Advanced JavaScript in React Render Method](#Advanced_JavaScript)
* [Render with an If-Else Condition](#If_Else_Condition)
* [Use && for a More Concise Conditional](#Concise_Conditional)
* [Use a Ternary Expression for Conditional Rendering](#Ternary_Expression)
* [Render Conditionally from Props](#Render_Conditionally)
* [Change Inline CSS Conditionally Based on Component State](#Inline_CSS)
* [Use Array.map() to Dynamically Render Elements](#Dynamically)
* [Give Sibling Elements a Unique Key Attribute](#Give_Sibling)
* [Use Array.filter() to Dynamically Filter an Array](#Dynamically_Filter)
* [Render React on the Server with renderToString](#renderToString)

<a name="Simple_JSX"></a> 
### Create a Simple JSX Element

__Introducción__: React es una biblioteca vista de código abierto creada y mantenida por Facebook. Es una gran herramienta para representar la interfaz de usuario (UI) de las aplicaciones web modernas.

React utiliza una extensión de sintaxis de JavaScript llamada JSX que le permite escribir HTML directamente dentro de JavaScript. Esto tiene varios beneficios. Le permite utilizar todo el poder programático de JavaScript dentro de HTML y le ayuda a mantener su código legible. En su mayor parte, JSX es similar al HTML que ya ha aprendido, sin embargo, hay algunas diferencias clave que se cubrirán a lo largo de estos desafíos.

Por ejemplo, debido a que JSX es una extensión sintáctica de JavaScript, puede escribir JavaScript directamente dentro de JSX. Para hacer esto, simplemente incluya el código que desea que se trate como JavaScript entre llaves ``{ 'this is treated as JavaScript code' }``. Tenga esto en cuenta, ya que se usa en varios desafíos futuros.

Sin embargo, debido a que JSX no es JavaScript válido, el código JSX debe compilarse en JavaScript. El transpilador Babel es una herramienta popular para este proceso. Para su comodidad, ya se agregó detrás de escena para estos desafíos. Si usted escribe JSX sintácticamente inválido, verá que la primera prueba en estos desafíos falla.

Vale la pena señalar que bajo el capó, los desafíos están llamando a ``ReactDOM.render(JSX, document.getElementById('root'))``. Esta llamada a la función es lo que coloca su JSX en la representación ligera del DOM del propio React. Luego, React utiliza instantáneas de su propio DOM para optimizar la actualización de solo partes especificas del DOM real.

Instrucciones: el código actual usa JSX para asignar un elemento ``<div>``  a la constante JSX. Reemplace el div con un elemento h1 y agregue el texto Hello JSX! .

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/React_Codes/create-a-simple-jsx-element.html)

<a name="Complex_JSX"></a> 
### Create a Complex JSX Element

En el último desafío fue un ejemplo simple de JSX, pero JSX también puede representar HTML más complejo.

Una cosa importante que debe saber sobre JSX anidado es que debe devolver un solo elemento. 

Este elemento principal envolvería todos los demás niveles de elementos anidados.

Por ejemplo, varios elementos de JSX escritos como herramientas sin elemento contenedor primario no se transpilarán.

Aquí hay un ejemplo:

__JSX válido__
```
<div>
  <p>Paragraph One</p>
  <p>Paragraph Two</p>
  <p>Paragraph Three</p>
</div>
```

__JSX no válido__ 

```
<p>Paragraph One</p>
<p>Paragraph Two</p>
<p>Paragraph Three</p>
```

Define una nueva constante JSX que represente un div que contenga los siguientes elementos en orden:

Un h1, un p y una lista que contenga tres elementos li. Puede incluir cualquier texto dentro de cada elemento.

__Nota__: Al representar múltiples elementos como este, puede envolverlo todos entre paréntesis, pero no es estrictamente necesario. Observe también que este desafío utiliza una etiqueta <div> para envolver todos los elementos secundarios dentro de un único elemento primario. Si elimina el div, el JSX ya no se transpilará. Tenga en cuenta, ya que también se aplicará cuando devuelve elementos JSX en componentes React.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/React_Codes/create-a-complex-jsx-element.html)

<a name="Comments"></a> 
### Add Comments in JSX

JSX es una sintaxis que se compila en JavaScript válido. A veces, para facilitar la lectura, es posible que deba agregar comentarios a su código. Como la mayoría de los lenguajes de programación, JSX tiene su propia forma de hacer esto.

Para poner comentarios dentro de JSX, usa la sintaxis ``{/* */} `` para ajustar el texto del comentario.

 El editor de código tiene un elemento JSX similar al que creó en el último desafío. Agregue un comentario en algún lugar dentro del elemento div proporcionado, sin modificar los elementos h1 o p existentes.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/React_Codes/add-comments-in-jsx.html)


<a name="Render"></a> 
### Render HTML Elements to the DOM

Hasta ahora hemos aprendido que JSX es una herramienta conveniente para escribir HTML legible dentro de JavaScript. Con React, podemos renderizar este JSX directamente al DOM HTML usando la API de renderizado de React conocida como ReactDOM.

ReactDOM ofrece un método simple para representar elementos React ante el DOM que se ve así: ``ReactDOM.render(componentToRender, targetNode)``,  donde el primer argumento es el elemento o componente React que desea representar, y el segundo argumento es el nodo DOM al que desea representar el componente.

Como era de esperar, se debe llamar a ReactDOM.render() después de las declaraciones de elementos JSX, al igual que debe declarar las variables antes de usarlas.

El editor de código tiene un componente JSX simple. Use el método ReactDOM.render() para representar este componente en la página. Puede pasar elementos JSX definidos directamente como primer argumento y usar ``document.getElementById ()`` para seleccionar el nodo DOM para representarlos. Hay un ``div`` con ``id='challenge-node'`` disponible para su uso. Asegúrese de no cambiar la constante JSX.

Ejemplo y solución:
```
ReactDOM.render(JSX, document.getElementById("challenge-node"));
```
El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/React_Codes/render-html-elements-to-the-dom.html)

<a name="Define"></a> 
### Define an HTML Class in JSX

Ahora que se siente cómodo escribiendo JSX, es posible que se pregunte cómo difiere del HTML.

Hasta ahora, puede parecer que HTML y JSX son exactamente lo mismo.

Una diferencia clave en JSX es que ya no puede usar la  palabra ``class`` para definir clases HTML. Esto se debe a que ``class`` es una palabra reservada en JavaScript. En cambio, JSX usa ``className``.

De hecho, la convención de nomenclatura para todos los atributos HTML y referencias de eventos en JSX se utiliza camelCase. Por ejemplo, un evento en JSX es ``onClick`` en lugar de ``onclick``. Del mismo modo, ``onchange`` se convierte en ``onChange``. Si bien esta es una diferencia sutil, es importante tenerla en cuenta para avanzar.

Aplique una clase de ``myDiv`` al ``div`` proporcionado en el código JSX.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/React_Codes/define-an-html-class-in-jsx.html)

<a name="Self_Closing"></a> 
### Learn About Self-Closing JSX Tags

Hasta ahora, ha visto cómo JSX difiere de HTML en una forma clave con el uso de ``className`` y ``class`` para definir clases en HTML.

Otra forma importante en la que JSX difiere de HTML es en la idea de la etiqueta de cierre automático.

En HTML, casi todas la etiquetas tiene una etiqueta de apertura y una de cierre: ``<div></div>``, la etiqueta de cierre siempre tiene una barra diagonal antes del nombre del a etiqueta que está cerrando. Sin embargo, hay instancias especiales en HTML llamadas ``self-closing tags`` o etiquetas que no requieren tanto una etiqueta de apertura como una de cierre antes de que pueda  comenzar otra etiqueta. 

Por ejemplo, la etiqueta de salto de línea se puede escribir como ``<br>`` o ``<br />``,pero nunca se debe escribir como ``<br> </br>``, ya que no contiene ningún contenido.

En JSX, las reglas son un poco difirentes. Cualquier elemento JSX puede escribirse con una etiqueta de cierre automático, y cada elemento debe cerrarse. La etiqueta de salto de línea, por ejemplo, siempre debe escribirse como ``<br />`` para que sea JSX válido que se pueda transpilar. Una ``<div>``, por otro lado, puede escribirse como ``<div /> o ``<div> </div>``. La diferencia es que en la primera versión de sintaxis no hay forma de incluir nada en ``<div />``. Verá en desafíos posteriores que esta sintaxis es útil al representar componentes React.

Solucione los errores en el editor de código para que sea JSX válido y se transpile correctamente. Asegúrese de no cambiar ninguno de los contenidos, solo necesita cerrar las etiquetas donde se necesitan.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/React_Codes/learn-about-self-closing-jsx-tags.html).

<a name="Create_Stateless"></a> 
### Create a Stateless Functional Component

Los componentes son el núcleo de React. Todo en React es un componente y aquí aprenderás cómo crear uno.

Hay dos formas de crear un componente React. La primera forma es usar una función de JavaScript. La definición de un componente de esta manera crea un componente funcional sin estado. El concepto de estado en una aplicación se cubrirá en desafíos posteriores. Por ahora, piense en un componente sin estado como uno que puede recibir datos y representarlos, pero no gestiona ni realiza un seguimiento de los cambios en esos datos. (Cubriremos la segunda forma de crear un componentes React en el próximo desafío).

Para crear un componente con una función, simplemente escriba una función de JavaScript que devuelva JSX o nulo. Una cosa importante a tener en cuenta es que React requiere que el nombre de su función comience con una letra mayúscula. Aquí hay un ejemplo de componente funcional sin estado que se asigna una clase HTML en JSX:

```
// After being transpiled, the <div> will have a CSS class of 'customClass'
const DemoComponent = function() {
  return (
    <div className='customClass' />
  );
};
```

Debido a que un componente JSX representa HTML, puede juntar varios componentes para crear una página HTML más compleja. Esta es una de las principales ventajas de la arquitectura de componentes que proporciona React. Le permite componer su IU a partir de muchos componentes separados y aislados. Esto facilita la creación y el mantenimiento de interfaces de usuarios complejas.

El editor de código tiene una función llamada MyComponent. Complete esta función para que devuelva un único elemento div que contenga una cadena de texto.

__Nota__:El texto se considera un elemento secundario del elemento div, por lo que no podrá utilizar una etiqueta de cierre automático.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/React_Codes/create-a-stateless-functional-component.html).

<a name="Create_React_Component"></a> 
### Create a React Component

La otra forma de definir un componente React es con la sintaxis de ``class`` ES6. En el siguiente ejemplo, ``Kitten`` extiende de ``React.Component``:

```
class Kitten extends React.Component {
  constructor(props) {
    super(props);
  }

  render() {
    return (
      <h1>Hi</h1>
    );
  }
}
```

Esto crea una clase de Kitten que extiende de la clase React.Component. Por lo tanto, la clase Kitten ahora tiene acceso a muchas características útiles de React, como el estado local y los ciclos de vida (lifecycle hooks). No se preocupe si aún no está familizarizado con estos termios, se tratarán con mayor detalle en desafíos posteriores. Observe también que la clase Kitten tiene un constructor definido dentro que llama a super(). Utiliza super() para llamar al constructor de la clase padre, en este caso React.Component. El constructor es un método especial utilizado durante la inicialización de los objetos que se crean con la palabra clave ``class``. Se recomienda llamar al constructor de un componente con super y pasar accesorios (prop) ambos. Esto asegura que el componente se inicialice correctamente. Por ahora, sepa que es estándar incluir este código. Pronto verá otros usos para el contructor, así como accesorios.

``MyComponent`` se define en el editor de código utilizando la sintaxis de clase. Termine de escribir el método ``render`` para que devuelva un elemento ``div`` que contenga un ``h1`` con el texto ``Hello React !``.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/React_Codes/create-a-react-component.html)

<a name="Composition"></a> 
### Create a Component with Composition

Ahora veremos cómo podemos componer múltiples componente React juntos. Imagine que está creando una aplicación y ha creado tres componentes, Navbar,Dashboard y Footer.

Para componer estos componentes juntos, puede crear un componente principal (App) de la aplicación que represente cada uno de estos tres componentes como elementos secundarios. Para representar un componente como elemento secundario en un componente React, debe incluir el nombre del componente escrito como una etiqueta HTML personalizada en el JSX. Por ejemplo, en el método de render podría escribir:

```
return (
 <App>
  <Navbar />
  <Dashboard />
  <Footer />
 </App>
)
```
Cuando React encuentra una etiqueta HTML personalizada que hace referencia a otro componente (un nombre de componente envuelto en ``</>`` como en este ejemplo), representa el marcado para ese componente en la ubicación de la etiqueta. Esto debería ilustrar la relación padre/hijo entre el componente de App y la Navbar, Dashboard y Footer.

En el editor de código, hay un componente funcional simple llamado ``ChildComponent `` y un componente de clase llamado ``ParentComponent``.Asegúrese de cerrar la etiqueta ChildComponent  con una barra diagonal.

Nota:ChildComponent  se define con una función de flecha ES6 porque esta es una práctica muy común cuando se usa React. Sin embargo, sepa que esto es solo una función. Si no está familiarizado con la sintaxis de la función de flecha, consulte la sección de JavaScript.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/React_Codes/create-a-component-with-composition.html).

<a name="Nested_Components"></a> 
### Use React to Render Nested Components

El último desafió mostró una forma simple de componer dos componentes, pero hay muchas formas de diferentes de componer componentes con React.

La composición de componentes es una de las poderosas características de React. Cuando trabaja con React, es importante comenzara pensar en su interfaz de usuario en términos de componentes como el ejemplo de la aplicación en el último desafío. Descompone su interfaz de usuario en sus bloques de construcción básicos, y esas piezas se convierten en los componentes. Esto ayuda a separar el código responsable de la interfaz de usuario del código responsable de manejar la lógica de su aplicación.
Puede simplificar enormemente el desarrollo y mantenimiento de de proyectos complejos.

Hay dos componentes funcionales definidos en el editor de código, llamados ``TypesOfFruit `` y ``Fruits``. Tome el componente ``TypesOfFruit `` y componga o anide dentro del componente ``Fruits``. Luego tome el componente ``Fruits`` y anidelo dentro del componente ``TypesOfFood ``. El resultado debería ser un componente padre, que está anidado dentro de un componente padre, que esta anidado dentro de un componente padre propio.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/React_Codes/create-a-component-with-composition.html)

<a name="Compose"></a> 
### Compose React Components

A medida que los desafíos continúan utilizando composiciones más complejas con componentes React y JSX, hay un punto importante a tener en cuenta. Renderizar los componentes de la clase estilo ES6 dentro de otros componentes no es diferente a renderizar los componentes simples que utilizó en los últimos desafíos. Puede representar elementos JSX, componentes funcionales sin estado y componentes de clase ES6 dentro de otros componentes.

En el editor de código, el componente de ``TypesOfFood `` ya está representando un componente llamado ``Vegetables``. Además, está el componente de ``Fruits `` del último desafío. 

Anide dos componentes dentro de las ``Fruits ``: primero ``NonCitrus`` y luego ``Citrus``. Ambos componentes se proporcionan detrás de escena. A continuación, anide el componente de la clase ``Fruits `` en el componente ``TypesOfFood ``, debajo del encabezado h1 y encima de ``Vegetables``. El resultado debe ser una serie de componentes andados, que utilizan dos tipos de componentes diferentes.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/React_Codes/compose-react-components.html)

<a name="Class_Component"></a> 
### Render a Class Component to the DOM

Puede recordar haber utilizado la API ReactDOM en un desafío anterior para representar elementos JSX en el DOM. El proceso para renderizar los componentes de React se verá muy similar. Los últimos desafíos se centraron en los componentes y la composición, por lo que el renderizado se realizó detrás de escena. Sin embargo, ninguno de los códigos de React que escriba se procesará en el DOM sin realizar una llamada a la API de ReactDOM.
 
Aquí hay una actualización sobre la sintaxís: ``ReactDOM.render(componentToRender, targetNode).`` . El primer argumento es el componente React que desea representar. El segundo argumento es el nodo DOM en el que desea representar ese componente.

Los componentes de React se pasan a ``ReactDOM.render()`` de forma un poco diferente a los elementos JSX. Para los elementos JSX, pasa el nombre del elemento que desea representar. Sin embargo, para los componentes React, debe usar la misma sintaxis que si estuviera representando un componente anidado, por ejemplo ``ReactDOM.render(<ComponentToRender />, targetNode)``. Utiliza esta sintaxis tanto para componentes de clase ES6 como para componentes funcionales.

Los componentes de ``Fruits`` y ``Vegetables`` están definidos para usted detrás de escena. Renderice ambos componentes como elementos secundarios del componente, ``TypesOfFood `` al DOM. Hay un div con ``id='challenge-node'`` disponible para su uso.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/React_Codes/render-a-class-component-to-the-dom.html)

<a name="Write_Scratch"></a> 
### Write a React Component from Scratch

Ahora que ha aprendido los conceptos básicos de los componentes JSX y React, es hora de escribir un componente por su cuenta. Los componentes de React son los componentes básicos de las aplicaciones de React, por lo que es importante familiarizarse con su escritura. Recuerde, un componente React típico es una clase ES6 que extiende ``React.Component``. Tiene un método de representación que devuelve HTML (de JSX) o nulo. Esta es la forma básica de un componente React. Una vez que comprenda esto bien, estará preparado para comenzar a construir proyectos React más complejos.

Defina una clase ``MyComponent `` que extienda de ``React.Component.`` Su método de renderizado debería  devolver un div que contiene una etiqueta h1 con el texto ``My First React Component!``. Use este texto exactamente, el case y la puntuación importan. Asegúrese de llamar también al constructor de su componente.

Procese este componente en el DOM utilizando ``ReactDOM.render().``. Hay un div con ``id='challenge-node'`` disponible para su uso.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/React_Codes/write-a-react-component-from-scratch.html)

<a name="Stateless_Functiona"></a> 
### Pass Props to a Stateless Functional Component

Los desafíos anteriores cubrieron mucho sobre las creación y composición de elementos JSX, componentes funcionales y componentes de clase estilo ES6 en React. Con esta base, es hora de ver otra característica muy común en React:__props__. En React, puede pasar props o propiedades a componentes secundarios. Supongamos que tiene un componente de aplicación que representa un componente secundarios llamado ```Welcome``, que es un componente funcional sin estado. Puede pasar le a ``Welcome`` una propiedad de ``user`` escribiendo:

```
 <App>
  <Welcome user='Mark' />
</App>
```
Utiliza atributos HTML personalizados creados por usted y respaldados por React para pasarlos al componente. En este caso, el user de la propiedad creada se pasa al componente Welcome. Dado que ``Welcome`` es un componente sin estado, tiene acceso a este valor de la siguiente manera:

```
const Welcome = (props) => <h1>Hello, {props.user}!</h1>
```

Es el estándar para llamar a este valor ``props``  cuando se trata de componentes funcionales sin estado, básicamente lo considera como un argumento para una función que devuelve JSX. 
Puede acceder al valor del argumento en el cuerpo de la función. Con los componentes de clase, verá que esto es un poco diferente.

Hay un componente ``Calendar`` y ``CurrentDate `` en el editor de código. Al representar ``CurrentDate `` desde el componente ``Calendar``, pase una propiedad de ``date`` asignada a la fecha actual desde el objeto ``Date`` de JavaScript. Luego acceda a este ``prop`` en el componente ``CurrentDate``, que muestra su valor dentro de las etiquetas p. Tenga en cuenta que para que los valores prop se evalúen como JavaScript, deben estar entre corchetes, por ejemplo, ``date={Date()}``.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Front_end_Libraries_Certification/blob/master/React_Codes/pass-props-to-a-stateless-functional-component.html)
<a name="Pass_Array_Props"></a> 
### Pass an Array as Props

El último desafío demostró cómo pasar información de un componente primara un componente secundario como accesorio o prop. Este desafío analiza cómo se pueden pasar matrices como accesorios. Para pasar una matriz a un elemento JSX, debe tratarse como JavaScript y envolverse entre llaves.

```
<ParentComponent>
  <ChildComponent colors={["green", "blue", "red"]} />
</ParentComponent>
```

El componente hijo tiene acceso a los colors de propiedad de la matriz. Los métodos de matriz como ``join()`` se pueden usar al acceder a la propiedad. ``const ChildComponent = (props) => <p>{props.colors.join(', ')}</p>``. Esto unirá todos los elementos de la matriz de ``colors`` en una cadena separada por comas y producirá: ``<p>green, blue, red</p>``. Más adelante, aprenderemos sobre otros métodos comunes para representar matrices de datos en React.

Hay componentes ``List`` y ``ToDo`` en el editor de código. Al representar cada ``List`` desde el componente ``ToDo`` pase una propiedad de ``tasks`` asignada a una serie de tareas pendientes, por ejemplo, ``["walk dog", "workout"]``. Luego acceda a esta matriz de ``tasks`` en el componente ``List``, mostrando su valor dentro del elemento ``p``. Use ``join(", ")``, para mostrar los ``props.tasksarray`` en el elemento ``p`` separada por comas. La lista de hoy debe tener al menos 2 tareas y la de mañana debe tener al menos 3 tareas.

El código con la solución se encuentra aquí:[Download]()





<a name="Default_Props"></a> 
### Use Default Props

<a name="Override"></a> 
### Override Default Props

<a name="Props_You_Expect"></a> 
### Use PropTypes to Define the Props You Expect

<a name="Access_Props"></a> 
### Access Props Using this.props

<a name="Review_Stateless"></a> 
### Review Using Props with Stateless Functional Components

<a name="Create_Stateful_Component"></a> 
### Create a Stateful Component

<a name="Render_State"></a> 
### Render State in the User Interface

<a name="Render_State_Another_Way"></a> 
### Render State in the User Interface Another Way

<a name="Set_State"></a> 
### Set State with this.setState

<a name="Bind_this"></a> 
### Bind 'this' to a Class Method

<a name="State_Toggle"></a> 
### Use State to Toggle an Element

<a name="Simple_Counter"></a> 
### Write a Simple Counter

<a name="Controlled_Input"></a> 
### Create a Controlled Input

<a name="Controlled_Form"></a> 
### Create a Controlled Form

<a name="Child_Components"></a> 
### Pass State as Props to Child Components

<a name="Callback_Props"></a> 
### Pass a Callback as Props

<a name="componentWillMount"></a> 
### Use the Lifecycle Method componentWillMount

<a name="componentDidMount"></a> 
### Use the Lifecycle Method componentDidMount

<a name="Event_Listeners"></a> 
### Add Event Listeners

<a name="shouldComponentUpdate"></a> 
### Optimize Re-Renders with shouldComponentUpdate

<a name="Inline_Styles"></a> 
### Introducing Inline Styles

<a name="Add_Inline"></a> 
### Add Inline Styles in React

<a name="Advanced_JavaScript"></a> 
### Use Advanced JavaScript in React Render Method

<a name="If_Else_Condition"></a> 
### Render with an If-Else Condition

<a name="Concise_Conditional"></a> 
### Use && for a More Concise Conditional

<a name="Ternary_Expression"></a> 
### Use a Ternary Expression for Conditional Rendering

<a name="Render_Conditionally"></a> 
### Render Conditionally from Props

<a name="Inline_CSS"></a> 
### Change Inline CSS Conditionally Based on Component State

<a name="Dynamically"></a> 
### Use Array.map() to Dynamically Render Elements

<a name="Give_Sibling"></a> 
### Give Sibling Elements a Unique Key Attribute

<a name="Dynamically_Filter"></a> 
### Use Array.filter() to Dynamically Filter an Array

<a name="renderToString"></a> 
### Render React on the Server with renderToString
