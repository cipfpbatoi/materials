# Profundizando en Vue
Tabla de contenidos
- [Profundizando en Vue](#profundizando-en-vue)
  - [Computed](#computed)
  - [Watchers](#watchers)
  - [Acceder al DOM: 'ref'](#acceder-al-dom-ref)
    - [nextTick](#nexttick)
  - [Clases HTML](#clases-html)
    - [Sintaxis de objeto](#sintaxis-de-objeto)
    - [Sintaxis de array](#sintaxis-de-array)
    - [Asignar clases a un componente](#asignar-clases-a-un-componente)
    - [Asignar estilos directamente](#asignar-estilos-directamente)
  - [Ciclo de vida del componente](#ciclo-de-vida-del-componente)
    - [El ciclo de vida de un componente](#el-ciclo-de-vida-de-un-componente)
  - [Componentes asíncronos](#componentes-asíncronos)
  - [Custom Directives](#custom-directives)
  - [Imágenes](#imágenes)
  - [Transiciones](#transiciones)
  - [Entornos](#entornos)
  - [Guards del router](#guards-del-router)


## Computed
Como ya hemos visto podemos usar variables _calculadas_ a partir de otras variables reactivas y se declaran como _computed_. Lo hemos usado para obtener datos del _store_ pero también podemos usarlo para hacer cálculos con variables reactivas del propio componente, por ejemplo:
- para hacer accesibels localmente variables del _store_
- para mostrar totales
- para formatear fechas
- para filtrar listas
- para simplificar expresiones complejas en el HTML
- etc

Por ejemplo, en lugar de hacer en el _template_ del componente:
```vue
<template>
  <p>Autor: { { author.name + ' ' + author.surname }}</p>
  <p>Ha publicado libros: { { author.books.length > 0 ? 'Sí' : 'No' }}</p>
</template>

<script setup>
import { ref } from 'vue';

const author = ref({
  name: 'John',
  surname: 'Doe',
  books: [
    'Vue 2 - Advanced Guide',
    'Vue 3 - Basic Guide',
    'Vue 4 - The Mystery'
  ]
})
</script>
```

se puede simplificar el _template_ creando variables calculadas:

```vue
<template>
  <p>Autor: { { fullName }}</p>
  <p>Ha publicado libros: { { hasPublished }}</p>
</template>

<script setup>
import { ref, computed } from 'vue';

const author = ref({
  name: 'John',
  surname: 'Doe',
  books: [
    'Vue 2 - Advanced Guide',
    'Vue 3 - Basic Guide',
    'Vue 4 - The Mystery'
  ]
});

const fullName = computed(() => {
  return author.value.name + ' ' + author.value.surname;
});

const hasPublished = computed(() => {
  return author.value.books.length > 0 ? 'Sí' : 'No'
});
</script>
```

En lugar de definir _computed_ podríamos haber obtenido el mismo resultado usando métodos, pero la ventaja de las propiedades calculadas es que se cachean por lo que si se vuelven a tener que renderizar en el DOM no vuelven a evaluarse, a menos que cambie el valor de alguna de las variables reactivas que use.

| Haz el ejercicio del tutorial de [Vue.js](https://vuejs.org/tutorial/#step-4)

Por defecto las variables _computed_ sólo hacen un _getter_, por lo que no se puede cambiar su valor. Pero podemos si queremos hacerlo podemos definir métodos _getter_ y _setter_:

```javascript
const name = ref('John');
const surname = ref('Doe');

const fullName = computed({
  // getter
  get() {
    return name.value + ' ' + surname.value
  },
  // setter
  set(newValue) {
    // Note: we are using destructuring assignment syntax here.
    [name.value, surname.value] = newValue.split(' ')
  }
})
```

Si hacemos `fullName.value = 'John Doe'` estaremos asignando los valores adecuados a las variables _name_ y _surname_.

## Watchers
Un _watcher_ es una función que oberva cuándo cambia el valor de una variable reactiva y se ejecuta en ese momento. A diferencia de una _computed_ que devuelve un valor cuando cambia una variable, el _watcher_ nos va a permitir realizar acciones cuando cambia su valor. Por ejemplo, queremos mostrar por consola el valor de un contador cada vez que cambie:
```javascript
import { ref, watch } from 'vue';
const counter = ref(0);
watch(counter, (newValue, oldValue) => {
  console.log(`El contador ha cambiado de ${oldValue} a ${newValue}`);
});
```

La sintaxis de `watch` es:
```javascript
watch(variableReactiva, callbackFunction, opciones?)
```

Le pasamos la variable reactiva a observar y una función que recibe el nuevo valor y el antiguo. Cada vez que cambie el valor de _counter_ se ejecutará la función.

En sintaxis _Options API_:
```javascript
  data() {
    return {
      counter: 0
    }
  },
  watch: {
    counter(newValue, oldValue) {
      console.log(`El contador ha cambiado de ${oldValue} a ${newValue}`);
    },
  },
```

Podemos poner un _watcher_ para cualquier variable reactiva, ya sea con _ref_ o con _reactive_. Pero si es un _ref_ que contiene un objeto o un array, por defecto el _watcher_ sólo se ejecuta cuando se le asigna un objeto nuevo (`user.value = {...}`), no cuando cambia alguna de sus propiedades (`user.value.age++`). Si queremos que reaccione a cualquier cambio dentro del objeto debemos pasarle la opción `deep: true`:
```javascript
import { ref, watch } from 'vue';
const user = ref({ name: 'John', surname: 'Doe', age: 20 });
watch(user, (newValue) => {
  console.log(`El usuario ha cambiado: ${JSON.stringify(newValue)}`);
}, { deep: true });
```

Fijaos que en este caso no usamos el valor antiguo: cuando lo que cambia es una propiedad del objeto, _newValue_ y _oldValue_ son el mismo objeto (ya modificado), así que no podemos comparar el valor antiguo y el nuevo.

Un _watcher_ sobre una variable declarada con `reactive()` es siempre profundo, sin necesidad de indicarlo.

Pero si quiero reaccionar al cambio de sólo una de sus propiedades debo cambiar la sintaxis. Por ejemplo quiero reaccionar sólo a la edad 

```javascript
// MAL
// watch(user.value.age, (newValue, oldValue) => {
// BIEN
watch(() => user.value.age, (newValue, oldValue) => {
  console.log(`La edad ha cambiado de ${oldValue} a ${newValue}`);
});
```

Un ejemplo más útil sería poner un _watcher_ en la variable de ruta para poder reaccionar a los cambios en la misma.

NOTA: los _watcher_ son costosos por lo que no debemos abusar de ellos

| Haz el ejercicio del tutorial de [Vue.js](https://vuejs.org/tutorial/#step-10)

Podéis consultar la [documentación oficial de Vue sobre watchers](https://vuejs.org/guide/essentials/watchers.html) para ver todas las posibilidades que ofrecen.

Otra forma de hacerlo es con `watchEffect`, que no necesita que le pasemos la variable a observar sino que observa todas las variables reactivas que usemos dentro de la función que le pasamos:
```javascript
import { ref, watchEffect } from 'vue';
const counter = ref(0);
watchEffect(() => {
  console.log(`El contador vale ${counter.value}`);
});
```

En este caso _watchEffect_ observará la variable _counter_ porque la usamos dentro de la función. Cada vez que cambie su valor se ejecutará la función.

## Acceder al DOM: 'ref'
Aunque Vue se encarga de la vista por nosotros en alguna ocasión podemos tener que acceder a un elemento del DOM. En ese caso no haremos un `document.getElement...` sino que le ponemos una referencia al elemento `ref` para poder acceder al mismo desde nuestro script:
```vue
<script setup>
import { useTemplateRef, onMounted } from 'vue'

const input = useTemplateRef('my-input')

onMounted(() => {
    input.value.focus()
});
</script>

<template>
  <input ref="my-input" />
</template>
```

En sintaxis _Options API_ no hay que declarar la variable sino que está accesible desde `this.$refs`:
```vue
<script>
export default {
  mounted() {
    this.$refs['my-input'].focus()
  }
}
</script>
```

Hay que tener en cuenta que sólo se puede acceder a un elemento después de montarse el componente (en el _hook_ **mounted()** o después).

| Haz el ejercicio del tutorial de [Vue.js](https://vuejs.org/tutorial/#step-9)

### nextTick
Si modificamos una variable reactiva el cambio se refleja automáticamente en el DOM, pero no inmediatamente sino que se espera hasta el evento _next tick_ en el ciclo de modificación para asegurarse de no cambiar algo que quizá va a volverse a cambiar en este ciclo.

Si accedemos al DOM antes de que se produzca este evento el valor aún será el antiguo. Para obtener el nuevo valor tras producirse el cambio ejecutamos _nextTick()_ para esperar a que se actualice el DOM:
```vue
<template>
  <p ref="parrafo">{ { count }}</p>
  <button @click="increment">Incrementa</button>
</template>

<script setup>
import { ref, useTemplateRef, nextTick } from 'vue';
const count = ref(0);
const parrafo = useTemplateRef('parrafo');

async function increment() {
  count.value++
  console.log('Variable: ' + count.value)
  // Mostrará el valor nuevo
  console.log('Contador en el DOM: ' + parrafo.value.textContent)
  // Mostrará el valor anterior porque el DOM aún no se ha actualizado
  await nextTick()
  console.log('Contador en el DOM tras nextTick: ' + parrafo.value.textContent)
  // Mostrará el valor nuevo
}
</script>
```

Realmente es algo que seguramente nunca necesitemos pero así conocemos un poco más cómo funciona Vue internamente.

## Clases HTML
Ya hemos visto que en Javascript usamos las clases con mucha frecuencia, normalmente para asignar a elementos estilos definidos en el CSS, pero también para identificar elementos sin usar una _id_ (como hacíamos poniendo a los botones de acciones de los productos las clases _subir_, _bajar_, _editar_ o _borrar_).

En Vue tenemos diferentes formas de asignar clases. La más simple sería _bindear_ el atributo _class_ y gestionarlas directamente en el código, pero no es lo más cómodo:
```html
<div :class="clasesDelDiv"></div>
```

En este caso tendríamos que asignar a la variables _clasesDelDiv_ las diferentes clases separadas por espacio, lo que es engorroso de mantener.

### Sintaxis de objeto
Una forma más sencilla es _bindear_ un objeto donde cada propiedad es el nombre de una posible clase y su valor es un booleano que indica si tendrá o no dicha clase, por ejemplo:
```html
<div 
    class="static"
    :class="{ active: isActive, 'text-danger': hasError }"
></div>
```

En este caso el \<DIV> tendrá las clases:
- static: siemrpe tendrá esta clase. Como véis puede coexistir la directiva _:class_ con el atributo _class_ y se suman ambos
- active: tendrá esta clase si el valor de la variable _isActive_ es _true_
- text-danger: ídem para la variable _hasError_. Si el nombre de una clase tiene más de una palabra hay que entrecomillarla

Para mejorar la legibilidad del HTML podemos poner el objeto de las clases en el Javascript
```html
<div 
    class="static"
    :class="classObject"
></div>
```

```javascript
const classObject = ref({
  active: true,
  'text-danger': false
})
```

### Sintaxis de array
Podemos indicar las clases en forma de array de variables que contienen la clase a asignar:
```html
<div :class="[activeClass, errorClass]"></div>
```

```javascript
const activeClass = ref('active')
const errorClass = ref('text-danger')
```

En este caso el \<DIV> tendrá las clases `active` y `text-danger`. 

Y es posible incluir sintaxis de objeto dentro de la sintaxis de array:
```html
<div :class="[{ active: isActive}, errorClass]"></div>
```

### Asignar clases a un componente
En la etiqueta de un componente podemos ponerle un atributo _class_ que le asignará las clases incluidas y que se sumaran a las que se le asignen dentro del propio componente. Por ejemplo, si el \<DIV> del ejemplo anterior es el _template_ de un componente llamado MyComponent puedo poner:
```html
<my-component class="main highligth"></my-component>
```

En este caso el \<DIV> tendrá las clases `main`, `highligth`, `active` si la variable _isActive_ vale _true_ y `text-danger`. 

En Vue3 el _template_ de un componente puede tener varios elementos raíz. En ese caso para indicar a cuál se aplicarán las clases definidas en el padre se usa la propiedad `$attr.class`:
```html
<template>
    <p :class="$attrs.class">Hi!</p>
    <span>This is a child component</span>
</template>
```

### Asignar estilos directamente
Aunque no es lo recomendable, podemos asignar directamente estilos CSS igual que asignamos clases y también podemos usar la sintaxis de objeto o la de array.
```html
<div :style="{ color: activeColor, fontSize: fontSize + 'px' }"></div>
```

```javascript
const activeColor = ref('red')
const fontSize = ref(30)
```

## Ciclo de vida del componente
### El ciclo de vida de un componente
Al crearse la instancia de Vue o un componente la aplicación debe realizar unas tareas como configurar la observación de variables, compilar su plantilla (_template_), montarla en el DOM o reaccionar ante cambios en las variables volviendo a renderizar las partes del DOM que han cambiado. Además ejecuta funciones definidas por el usuario cuando sucede alguno de estos eventos, llamadas _hooks_ del ciclo de vida:
```vue
<script setup>
import { onMounted } from 'vue'

onMounted(() => {
  console.log(`the component is now mounted.`)
})
</script>
```

En la siguiente imagen podéis ver el ciclo de vida de la instancia Vue (y de cualquier componente) y los eventos que se generan y que podemos interceptar:

![Ciclo de vida de Vue](https://vuejs.org/assets/lifecycle.MuZLBFAS.png)

Los principales _hooks_ son:
- **beforeCreate**: aún no se ha creado el componente (sí la instancia de Vue) por lo que no tenemos acceso a sus variables, etc
- **created**: se usa por ejemplo para realizar peticiones a servicios externos lo antes posible
- **beforeMount**: ya se ha generado el componente y compilado su _template_
- **mounted**: ahora ya tenemos acceso a todas las propiedades del componete. Es el sitio donde hacer una patición externa si el valor devuelto queremos asignarlo a una variable del componente
- **beforeUpdate**: se ha modificado el componente pero aún no se han renderizado los cambios
- **updated**: los cambios ya se han renderizado en la página
- **beforeUnmount**: antes de que se destruya el componente
- **unmounted**: ya se ha destruido el componente

| Haz el ejercicio del tutorial de [Vue.js](https://vuejs.org/tutorial/#step-9)

## Componentes asíncronos
En proyectos grandes con centenares de componentes podemos hacer que en cada momento se carguen sólo los componentes necesarios de manera que se ahorra mucho tiempo de carga de la página.

Para que un componente se cargue asíncronamente en lugar de importarlo directamente usamos la función **`defineAsyncComponent`**, a la que le pasamos una función que importa el componente. Un componente normal (síncrono) se importaría así:
```vue
<script setup>
import ProductItem from './ProductItem.vue'
...
</script>
```

Si queremos que se cargue asíncronamente no lo importamos hasta que se vaya a renderizar:
```vue
<script setup>
import { defineAsyncComponent } from 'vue'

const ProductItem = defineAsyncComponent(() => import('./ProductItem.vue'))
...
</script>
```

En el _template_ se usa igual que cualquier otro componente. Vite generará un fichero JS aparte para ese componente que sólo se descargará la primera vez que haya que mostrarlo.

También podemos decirle qué componente queremos mostrar mientras está cargando el componente (y cuánto tiempo esperar antes de mostrarlo) o cuál mostrar si hay un error al cargarlo:
```vue
<script setup>
import { defineAsyncComponent } from 'vue'
import CompLoading from './CompLoading.vue'
import CompError from './CompError.vue'

const ProductItem = defineAsyncComponent({
  loader: () => import('./ProductItem.vue'),
  loadingComponent: CompLoading,  // componente que se mostrará mientras se está cargando
  delay: 200,                     // milisegundos a esperar antes de mostrar el loadingComponent
  errorComponent: CompError,      // componente que se mostrará si hay un error al cargarlo
  timeout: 6000,                  // si tarda más de esto (en ms) se considera un error
})
...
</script>
```

Podemos encontrar más información en la [documentación de Vue](https://vuejs.org/guide/components/async.html).

## Custom Directives
Podemos crear nuestras propias directivas para usar en los elementos que queramos. Una directiva es un objeto con los estados del elemento en que queremos que reaccione. Por ejemplo vamos a hacer una directiva para que se le asigne el foco al elemento al que se la pongamos, que será de tipo _input_.

En un componente con `<script setup>` cualquier variable cuyo nombre empiece por **v** seguida de una mayúscula se puede usar como directiva en el _template_. Así, la variable _vFocus_ será la directiva _v-focus_:
```vue
<script setup>
const vFocus = {
  mounted: (el) => el.focus()
}
</script>

<template>
  ...
  <input v-focus type="text" name="nombre">
  ...
</template>
```

Si queremos utilizarla en muchos componentes podemos registrarla de forma global en el _main.js_ con `app.directive`, pasándole su nombre (sin la _v-_) y el objeto. Así estará disponible en todos los componentes sin tener que importarla:
```javascript
const app = createApp(App)

app.directive('focus', {
  mounted: (el) => el.focus()
})

app.mount('#app')
```

Los estados de la directiva en los que podemos actuar son:
- **created**: antes de que se apliquen al elemento sus atributos y _listeners_
- **beforeMount**: justo antes de insertar el elemento en el DOM
- **mounted**: cuando el componente que contiene el elemento se ha montado
- **updated**: cuando se actualice el componente que contiene el elemento
- **unmounted**: cuando se desmonte el componente que contiene el elemento
- ...

Podemos encontrar más información en la [documentación de Vue](https://vuejs.org/guide/reusability/custom-directives.html).

## Imágenes
Si se trata de imágenes estáticas lo más sencillo es ponerlas dentro de la carpeta `public` y hacer referencia a ellas usando **ruta absoluta**. Todo lo que está en _public_ se referencia como si estuviera en la raíz de nuestra aplicación:
```html
  <img src="/img/elPatitoFeo.jpeg" height="100px" alt="El Patito Feo">
```

También podemos poner las imágenes en la carpeta `assets`, pero antes de usarlas deberemos imnportarlas. Ejemplo:
```html
<script setup>
  import imgUrl from './assets/img/elPatitoFeo.jpeg'
  ...
</script>

<template>
  ...
  <img :src="imgUrl" height="100px" alt="El Patito Feo">
  ...
</template>
```

NOTA: Si usamos _webpack_ en lugar de _Vite_, en lugar de importarlas usaremos en su atributo `src` la función `require` con la URL de la imagen:
```html
  <img :src="require('../assets/img/elPatitoFeo.jpeg')" height="100px" alt="El Patito Feo">
```

Con _Vite_ también podemos importarlas usando `import.meta.url` (más información en la [documentación de Vite](https://vitejs.dev/guide/assets.html#new-url-url-import-meta-url)):
```html
<script setup>
import { ref } from 'vue'

const imgUrl = ref(new URL('./assets/elPatitoFeo.png', import.meta.url).href)
</script>

<template>
  ...
  <img :src="imgUrl" height="100px" alt="El Patito Feo">
  ...
</template>
```

Esto nos permite también importar las imágenes dinámicamente:
```html
<script setup>
import { ref } from 'vue'

function getImageUrl(name) {
  return new URL(`./dir/${name}`, import.meta.url).href
}
</script>

<template>
  ...
  <img :src="getImageUrl(imgName)" height="100px">
  ...
</template>
```

Esto sirve para imágenes que están en nuestro proyecto pero cuyo nombre no sabemos hasta que se ejecuta la aplicación (por ejemplo si en la base de datos sólo guardamos el nombre del fichero).

Las imágenes que nos devuelve una API normalmente vienen como una URL completa, y en ese caso no hay que importar nada: basta con enlazar la URL con `:src`:
```html
<img :src="producto.imagen" :alt="producto.nombre">
```

## Transiciones
Vue permite animar la entrada y salida de un elemento del DOM (por ejemplo al mostrarlo u ocultarlo con _v-if_ o _v-show_) envolviéndolo en el componente **`<Transition>`**. Vue añade al elemento distintas clases CSS en cada momento de la transición (_v-enter-from_, _v-enter-active_, _v-leave-to_, ...) y nosotros sólo tenemos que poner el código CSS correspondiente:
```vue
<script setup>
import { ref } from 'vue'

const show = ref(true)
</script>

<template>
  <button @click="show = !show">Mostrar/ocultar</button>
  <Transition>
    <p v-if="show">Hola</p>
  </Transition>
</template>

<style>
.v-enter-active,
.v-leave-active {
  transition: opacity 0.5s ease;
}

.v-enter-from,
.v-leave-to {
  opacity: 0;
}
</style>
```

Para animar los elementos de una lista generada con _v-for_ tenemos el componente **`<TransitionGroup>`**. Podemos encontrar más información en la [documentación oficial de Vue](https://vuejs.org/guide/built-ins/transition.html).

## Entornos
En Vue tenemos normalmente 3 entornos o _modos_, el de **development**, el de **test** y el de **production**. Las variables de entorno las guardaremos en uno de los siguientes ficheros:
- **.env**: se cargan en todos los modos
- **.env.local**: se cargan en todos los modos pero son ignoradas por git
- **.env.[modo]**: se cargan sólo en el modo indicado 
- **.env.[modo].local**: ídem pero son ignordas por git

En contenido de estos ficheros son variables en forma `clave=valor`:
```javascript
// fichero .env
TITULO=Mi proyecto
VITE_API=https://localhost/api
```

Si el nombre de la variable comienza por `VITE_` será accesible desde el código a través de `import.meta.env.nombreVariable`:
```javascript
// <script> de componente
console.log(import.meta.env.VITE_API);
```

Podemos saber en qué entorno se está ejecutando la aplicación consultando el valor de la variable `import.meta.env.MODE`.

Si no estamos usando _Vite_ sino _webpack_ el nombre de las variables debe comenzar por `VUE_APP_` y será accesible desde el código con `process.env.nombreVariable`:
```javascript
// <script> de componente
console.log(process.env.VUE_APP_API);
```

## Guards del router
Son _hooks_ que podemos controlar en distintos momentos de la navegación, algunos desde el componente y otros desde el _router_. Podemos ponerlos para todas las rutas, para una ruta en concreto o en el componente.

La mayoría reciben 2 parámetros:
- **to**: ruta a la que se va a saltar
- **from**: ruta de la que se viene

Lo que devuelva la función decide qué pasa con la navegación:
- si no devuelve nada (o devuelve _true_) la navegación continúa
- si devuelve **false** se cancela la navegación y nos quedamos en la ruta actual
- si devuelve una **ruta** (un _string_ como `'/login'` o un objeto como `{ name: 'login' }`) se redirige a esa ruta

NOTA: en versiones anteriores de _vue-router_ los _guards_ recibían un tercer parámetro, **next**, una función a la que había que llamar siempre para que continuara la navegación. Todavía se puede usar pero es más fácil equivocarse (si en algún caso no se llama la navegación se queda colgada) así que es mejor devolver un valor.

En el router tenemos estos _guards_:
- **router.beforeEach(to, from)**: se ejecuta de manera global antes de que vaya a cambiarse la ruta. (Es como el portero de un edificio)
- **router.afterEach(to, from)**: se ejecuta una vez cambiada la ruta (por eso lo que devuelva no afecta a la navegación, porque ya ha acabado)
- **beforeEnter(to, from)**: se pone como propiedad de una ruta específica y se ejecuta antes de entrar a ella. (Es como el portero de una sóla puerta)

Para aplicarlos en nuestro router lo hacemos al crearlo en el fichero _router/index.js_:
```javascript
import { createRouter, createWebHistory } from 'vue-router'
import HomeView from '../views/HomeView.vue'

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes: [
    {
      path: '/',
      component: HomeView,
      beforeEnter: (to, from) => {
        console.log('Vengo de ' + from.fullPath + ' y voy a ' + to.fullPath)
      },
    },
    ...
  ]
})

router.beforeEach((to, from) => {
  console.log('Vengo de ' + from.fullPath + ' y voy a ' + to.fullPath)
})

export default router
```

_beforeEnter_ se suele utilizar para proteger rutas específicas, por ejemplo:
```javascript
beforeEnter: (to, from) => {
  if (!isAdmin()) return '/login'
}
```

Un ejemplo típico de uso de _beforeEach_ es la autenticación global o el control de roles:
```javascript
router.beforeEach((to, from) => {
  if (to.meta.requiresAuth && !auth.isAuthenticated) {
    return '/login'
  }
})
```

En un componente con `<script setup>` también podemos definir _guards_ con estas funciones de _vue-router_:
- **onBeforeRouteUpdate((to, from) => {...})**: se ejecuta cuando cambia la ruta pero se sigue mostrando el mismo componente, por ejemplo al pasar de _/user/1_ a _/user/2_
- **onBeforeRouteLeave((to, from) => {...})**: se ejecuta antes de salir de la ruta del componente. Se usa por ejemplo para avisar al usuario si tiene cambios sin guardar:

```vue
<script setup>
import { ref } from 'vue'
import { onBeforeRouteLeave } from 'vue-router'

const hayCambios = ref(false)

onBeforeRouteLeave((to, from) => {
  if (hayCambios.value && !confirm('Hay cambios sin guardar. ¿Quieres salir?')) {
    return false
  }
})
</script>
```

Existe también un _guard_ **beforeRouteEnter** que se ejecuta antes de crear el componente, pero no tiene equivalente en la _Composition API_ (normalmente lo que haríamos en él lo podemos hacer en el _beforeEnter_ de la ruta).

Podemos encontrar más información en la [documentación de vue-router](https://router.vuejs.org/guide/advanced/navigation-guards.html).
