# Directivas en Vue
- [Directivas en Vue](#directivas-en-vue)
  - [Directivas básicas](#directivas-básicas)
  - [Condicionales: v-if](#condicionales-v-if)
  - [Bucles: v-for](#bucles-v-for)
  - [Eventos: v-on](#eventos-v-on)
    - [Modificadores de eventos](#modificadores-de-eventos)
  - [Ejemplo de aplicación](#ejemplo-de-aplicación)
    - [Solución de la aplicación](#solución-de-la-aplicación)


## Directivas básicas
Las directivas son atributos especiales que se ponen en las etiquetas HTML y que les dan cierta funcionalidad. Todas comienzan por **v-**. 

Las más comunes son:
* `v-text`: es equivalente a hacer una interpolación (**{\{ ... }}**). Muestra el valor en la etiqueta. Los dos ejemplos siguientes son equivalentes:
  ```html
  <p v-text="mensaje"></p>
  <p>{ { mensaje }}</p>
  ```

* `v-once`: igual pero una vez renderizado no cambia lo mostrado en la vista aunque cambie el valor de la variable
* `v-html`: permite que el texto que se muestra contenga caracteres HTML que interpretará el navegador (al usar la interpolación las etiquetas HTML son escapadas). Internamente hace un `.innerHTML` del elemento mientras que `v-text` (y `{ {...}}`) hacen un `.textContent`
* `v-bind`: para asignar el valor de una variable a un atributo de una etiqueta HTML (no entre la etiqueta y su cierre como hace la interpolación). Por ejemplo si tenemos la variable _estado_ cuyo valor es _error_ y queremos que un _span_ tenga como clase ese valor haremos:
```html
<span v-bind:class="estado">...
```
El resultado será: `<span class="error">`. La directiva _v-bind:_ se puede abreviar simplemente como __`:`__ (`<span :class="estado">`)
* `v-model`: permite enlazar un input a una variable (la hemos visto en el capítulo anterior). Tiene 3 modificadores útiles.
  * `.lazy`: em lugar de actualizar el valor al pulsar cada tecla (_onInput_) lo hace al perder el foco (_onChange_)
  * `.number`: convierte el contenido a Number
  * `.trim`: elimina los espacios al principio y al final del texto
* `v-if`: renderiza o no el elemento que la contiene en función de una condición
* `v-show`: similar al _v-if_ pero siempre renderiza el elemento (está en el DOM) y lo que hace es mostrarlo u ocultarlo (`display: none`) en función de la condición. Es mejor si el elemento va a mostrarse y ocultarse a menudo porque no tiene que volver a renderizarlo cada vez
* `v-for`: repite el elemento HTML que contiene esta etiqueta para cada elemento de un array
* `v-on`: le pone al elemento HTML un escuchador de eventos (ej `<button v-on:click="pulsado">Pulsa</button>`. La directiva `v-on:` se puede abreviar como `@`, por ejemplo `<button @click="pulsado">Pulsa</button>`.

Lo que enlazamos en una directiva o una interpolación puede ser una variable o una expresión Javascript. Ej.:
```html
<p>{ { name }}</p>
<p>{ { 'Cómo estás ' + name }}</p>
<p>{ { name=='root'?'Hola Administrador':'Hola ' + name }}</p>
```

## Condicionales: v-if
Esta directiva permite renderizar o no un elemento HTML en función de una variable o expresión.

```vue
<script setup>
import { ref } from 'vue'

const marcado = ref(true)
</script>

<template>
  <input type="checkbox" v-model="marcado"> Marca y desmarca
  <p v-if="marcado">
    El checkbox está marcado
  </p>
  <p v-else>
    El checkbox está desmarcado
  </p>
</template>
```

Puedes probarlo en la [Vue Playground](https://play.vuejs.org/#eNp1jzEOwjAMRa/ylQUYoDsKlRgYuUGWkrqiokmsxK1AiMNwFi5GWyiCgc35eu/buaot86prSa2hdLKxZkEiaTk3vnYcouCKSBVuqGJwmPXszHjjbfBJ4IpoizJgMzBziS0tjNfZqygfOC3kuCmE+hega8+tQC5MG6PskezpEM5GoVu6UFLTh+9Ko3LshxEXlJTGdGzgnq2rH3DIgV2DqRCU5HGfrhu1jPOPTk2iv9K07NvT2dcv1O0J1lxrrw==).

El checkbox está enlazado a la variable _marcado_ (a la que al inicio le hemos dado el valor true, por eso aparece marcado por defecto) y los párrafos se muestran o no en función del valor de dicha variable.

La directiva `v-else` es opcional (puede estar sólo el `v-if`) pero si la ponemos el elemento con el `v-else` debe ser el inmediatamente siguiente al del `v-if` (su _nextElementSibling_).

También se pueden enlazar varios _if_ _else_ con `v-else-if`:
```html
<div v-if="type === 'A'">
  A
</div>
<div v-else-if="type === 'B'">
  B
</div>
<div v-else-if="type === 'C'">
  C
</div>
<div v-else>
  Not A/B/C
</div>
```

| Haz el ejercicio del tutorial de [Vue.js](https://vuejs.org/tutorial/#step-6)

## Bucles: v-for
Esta directiva repite el elemento HTML en que se encuentra una vez por cada elemento del array al que se enlaza.

```html
  <ul>
    <li v-for="elem in todos">
      { { elem.title}}
    </li>
  </ul>
```

```javascript
  const todos = reactive([
    { title: 'Aprender Vue', done: true },
    { title: 'Aprender React', done: false },
    { title: 'Aprender Angular', done: false }
  ])
```

La directiva v-for recorre el array _todos_ y para cada elemento del array crea una etiqueta \<li> y carga dicho elemento en la variable _elem_ a la que podemos acceder dentro del \<li>. Fijaos que al ser un array en lugar de usar _ref_ usamos _reactive_.

Además del elemento nos puede devolver su índice en el array: `v-for="(elem, index) in todos" ...`.

Vue es más eficiente a la hora de renderizar si cada elemento que crea *v-for* tiene su propia clave, lo que se consigue con el atributo *key*. Podemos indicar como clave algún campo único del elemento (como su _id_) o su índice:
```html
<... v-for="(item) in todos" :key="item.id" ...>
o
<... v-for="(item, index) in todos" :key="index" ...>
```

Pasar una _key_ en cada _v-for_ es recomendable ahora pero será obligatorio al usarlo en componentes así que conviene usarlo siempre.

También podemos usar `v-for` para que se ejecute sobre un rango (como el típico `for (i=0; i<10; i++)`):
```html
<span v-for="i in 10" :key="i">{ { i }}</span>
```

NOTA: No se recomienda usar `v-for` y `v-if` sobre el mismo elemento. Si se hace siempre se ejecuta primero el `v-if`.

| Haz el ejercicio del tutorial de [Vue.js](https://vuejs.org/tutorial/#step-7)

## Eventos: v-on
Esta directiva captura un evento y ejecuta un método como respuesta al mismo.

```html
  <ul>
    <li v-for="elem in todos">
      {{ elem.title}}
    </li>
  </ul>
  <button v-on:click="delTodos">Borrar lista</button>
```

```javascript
  const todos = reactive([
    { title: 'Aprender Vue', done: true },
    { title: 'Aprender React', done: false },
    { title: 'Aprender Angular', done: false }
  ])

  const delTodos = () => {
      if (confirm('¿Deseas borrar la lista de cosas a hacer?')) {
        todos.splice(0, todos.length);
      }
    }
```

NOTA: Fijaos que para acceder a la variable _todos_ no se usa el `.value` como en el caso de las variables _ref_ porque _todos_ es un objeto reactivo creado con _reactive_. Pero no podemos volver a asignarle un nuevo valor (como `todos = []`) porque _reactive_ no permite cambiar la referencia del objeto, sólo sus propiedades (se perdería su reactividad). Por eso usamos el método _splice_ para vaciar el array.

El evento que queremos capturar se pone tras el carácter `:` y como valor del atributose indica el método que se ejecutará.

Se puede pasar un parámetro a la función escuchadora:
```vue
<button v-on:click="pulsado('prueba')">Pulsa</button>
```
```javascript
  pulsado(valor) {
    alert(valor);
  }
```

Esta directiva se usa mucho así que se puede abreviar con **`@`**. El código equivalente sería:
```html
<button @click="pulsado('prueba')">Pulsa</button>
```

| Haz el ejercicio del tutorial de [Vue.js](https://vuejs.org/tutorial/#step-4)

### Modificadores de eventos
A un evento gestionado por una directiva _v-on_ podemos añadirle (separado por .) un modificador. Alguno de los más usados son:
* **_.prevent_**: equivale a hacer un preventDefault()
* **_.stop_**: como stopPropagation()
* **_.self_**: sólo se lanza si el evento se produce en este elemento y no en alguno de sus hijos
* **_.once_**: sólo se lanza la primera vez que se produce el evento (sería como hacer un _addEventListener_ y tras ejecutarse la primera vez hacer un _removeEventListener_)

Ejemplo:
```html
<form @submit.prevent="enviaForm">
```

En el caso de eventos de teclado (keydown, keyup) podemos usar modificadores para indicar qué tecla concreta queremos capturar. Algunos de los más comunes son: **_.enter_**, **_.tab_**, **_.delete_**, **_.esc_**, **_.space_**, **_.up_**, **_.down_**, **_.left_**, **_.right_**, **_.ctrl_**, **_.alt_**, **_.shift_**, **_.meta_**, **_.exact_** (para que no se capturen otras teclas modificadoras junto a la indicada), **_.f1_**, **_.f2_**, ..., **_.f12_**, etc.

Ejemplo:
```html
<input @keyup.enter="busca">
```

Y en el caso de eventos de ratón (click, dblclick, mouseup, mousedown) podemos usar **_.left_** (botón izquierdo), **_.right_** (botón derecho), **_.middle_** (botón central), **_.self_** (sólo se lanza si el evento se produce en este elemento y no en alguno de sus hijos), etc.

Ejemplo:
```html
<div @click.right="menuContextual">
```
 
## Ejemplo de aplicación
Vamos a hacer una aplicación para gestionar una lista de cosas a hacer. Cada cosa a hacer tiene un título y puede estar hecha o no.

Debe aparecer la lista de cosas a hacer con:
* un checkbox para cada cosa que nos indica si está o no hecha (y que podemos marcar/desmarcar para cambiar su estado)
* el título de la cosa a hacer, que aparecerá tachado si su estado es que ya está hecha
* un botón para borrar la tarea de la lista

Además queremos que:
* bajo la lista muestre un input y un botón para añadir nuevas cosas a la lista. Sólo se añade si hemos introducido texto y su estado al añadirla será de NO hecha
* debajo tendremos otro botón que borrará toda la lista de cosas a hacer tras pedir confirmación al usuario

### Solución de la aplicación
Puedes ver una solución al problema planteado en [Vue SFC Playground](https://play.vuejs.org/#eNqVVG1v0zAQ/iunfGkrhQQY4sPICtvYByY0EJv2hSDkJpfWm2MH2+k6Vf1R+wVI7I9xdl6ajjGBFEWy7+655+4e3zo4rKpoWWOwHyQm07yyYNDW1TSVvKyUtrAGjUVIP5ZZvkTYQKFVCSMKGqUylZmSxoJVuTJw0LuNv6YSYO1+AJZbgfuQBh+RaQmnbMnOfa40CBuPXElyKJgw6C424V9CL2v8j5ijmoscjCrRLricA7tBd3iAYDWBOoBUfptsK5J4c0FF+ZqK8Wg0MOUoWtOYyxxXEziYNsl9GyJTCZ5hYwvhxeRNKgm8iWV53sVuw3gB4zZftGSixklfiwesarMYr7vCdjzDYR9g43K5uB0fSjYaeQPR6Jm0VbipPaBC9oLrcjz69fM9GmQGZkprph0bBoI+biwjAMiUISuDBctQvx1NHvBuG/E8bM8C5dwuGo4NlVQmcaM7UhwdLJaVYBbpBJAsXk6PhxkAjUVg93dqP4nJ6J1qActnvDhIg2GSNPBWsgtO9kJpchhzwg+hHRqXDa3e1TmzGYr+SBdcVjXJ+7ZCis8WmF3P1CoNCLJU1EG6dJiRG8IAhwLJ2PF63IOexxq8yc8VNtSOPjqm8CGaqZgkOKQh/zOEi9lWFu+Wlsxqa5WEdxmN6JpItnJoFU1Mj/zMk7hx7LoZC960Pa4bsKTqeJ0pmtItWEZLwMAP0l2pjPUYbp/0zdy2rlVp25Y/KLVvhcyH93cs57tkkpl+PKwTdl/Drm53QaoptbDZXptNQzSJByoMwsAa/yDm0ZVRkhallziJQZUVF6g/VZbTg0qD/U78xFwIdXPq79x6afdNK6BH7q8MacqtrM+aHpxebncUqZrpOdKqdOaT8zNcbddmGlAna0HeTxi/0NITtePYuB3VMifaAz/P9oNf97QmL8zJyqI0XVH9fvT+aUCL//iJ0rd096JX3UOnLn635hK1Q6UWvo6eR3vB5jdOax27).

Cosas a comentar:
* *HTML* 
  * linea 38: el \<ul> sólo se mostrará si hay elementos en la lista (todos.length)
  * línea 39: la directiva v-for además de crear una variable con el elemento crea otra con su posición dentro del array que usaremos para borrarla
  * línea 41: enlazamos cada checkbox con la propiedad _done_ del elemento de forma que al marcar al checkbox la propiedad valdrá *true* y al desmarcarlo valdrá *false*
  * líneas 42 a 47: para mostrar un elemento no hecho usamos un **_span_** y para mostrar uno hecho un **_del_** para que aparezca tachado
  * línea 49: al método que llamamos al producirse el evento _click_ sobre un botón de borrar le pasamos el índice de dicho elemento en el array de cosas a hacer
  * línea 52: si no se muestra el \<ul> se mostrará un párrafo diciendo que no hay elementos en la lista
  * línea 53: el input para añadir una nueva tarea lo enlazamos a la variable, _newTodo_, donde se guarda lo que se escriba
* *Javascript* 
  * línea 4: creamos la variable reactiva _todos_ con las tareas a hacer. COmo es un objeto se declara con _reactive_ y no con _ref_
  * línea 17: creamos la variable _newTodo_ para guardar el título de la nueva cosa a añadir. Lo inicializamos a una cadena vacía y así el input estará vacío de entrada. En este casi sí se crea con _ref_ porque es una variable simple y no un objeto, por loq eu para cambiarla hay que usar la propiedad `.value`
  * línea 19: delTodo recibe como parámetro el índice del elemento a borrar así que sólo tiene que hacer un splice al array
  * línea 22: addTodo añade al array un nuevo elemento con el texto que hay en el input y después vacía dicho texto
  * línea 28: delTodos borra toda la lista de cosas a hacer tras pedir confirmación al usuario. La borramos con un splice para no perder la reactividad del array.
