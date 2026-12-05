# Vue-router

- [Vue-router](#vue-router)
  - [Introducción](#introducción)
  - [Instalación](#instalación)
    - [Añadir vue-router a un proyecto ya creado](#añadir-vue-router-a-un-proyecto-ya-creado)
  - [Crear las rutas](#crear-las-rutas)
    - [Opciones de cada ruta](#opciones-de-cada-ruta)
  - [Crear un menú](#crear-un-menú)
  - [Saltar a una ruta](#saltar-a-una-ruta)
  - [Rutas dinámicas](#rutas-dinámicas)
    - [Paso de parámetros a una ruta dinámica](#paso-de-parámetros-a-una-ruta-dinámica)
  - [El objeto _route_](#el-objeto-route)
  - [Ruta no encontrada: 404 Not found](#ruta-no-encontrada-404-not-found)
  - [Redireccionamiento](#redireccionamiento)
  - [Cambio de parámetros en una ruta](#cambio-de-parámetros-en-una-ruta)
  - [Vistas con nombre y subvistas](#vistas-con-nombre-y-subvistas)
  - [Aplicación de ejemplo](#aplicación-de-ejemplo)
    - [router/index.js](#routerindexjs)
    - [App.vue](#appvue)
    - [components/TodoItem.vue](#componentstodoitemvue)
    - [views/ViewItem.vue](#viewsviewitemvue)

## Introducción

Como comentamos al principio Vue nos va a permitir crear SPA (_Single Page Applications_) lo que significa que sólo se cargará una pagina: _index.html_. Sin embargo nuestra aplicación estará dividida en diferentes vistas que el usuario percibirá como si fueran páginas diferentes y el encargado de gestionar la navegación entre estas vistas/páginas es **vue-router** que es otra de las librerías del "ecosistema" de Vue (en este caso realizada por los desarrolladores de Vue).

En resumen, en nuestra aplicación (normalmente en el _App.vue_) tendremos una etiqueta `<router-view>` y lo que hará _vue-router_ es cargar en esa etiqueta el componente que corresponda en función de la ruta que haya en la barra de direcciones del navegador. Por ejemplo si la URL es **/products** podría cargar un componente llamado _ProductsTable_ (que mostrará una tabla con todos los productos de la aplicación) y si la URL es **/newprod** podría cargar un componente llamado _ProductForm_ con un formulario para añadir un nuevo producto.

Lo que hacemos para configurar _vue-router_ es definir rutas que _mapean_ componentes de nuestra aplicación a rutas URL de forma que cuando se pone determinada ruta en el navegador se carga en nuestra página el componente indicado. También permite tener subrutas que mapeen subcomponentes dentro de otros.

## Instalación

La forma más sencilla es escoger la opción de _Vue-router_ al crear nuestro proyecto _Vue_. En ese caso no es necesario hacer nada porque se instala y configura todo automáticamente.

### Añadir vue-router a un proyecto ya creado

Si queremos añadirlo a un proyecto ya creado previamente tendremos que instalarlo y configurarlo manualmente nosotros.

Los pasos son:

1. se instala el paquete **vue-router** como dependencia de producción:

```bash
npm install -S vue-router
```

2. se crea el fichero de rutas, por ejemplo en **/src/router/index.js**. Aquí se define para cada ruta de nuestra aplicación el componente que debe cargarse. Su contenido es

```javascript
import { createRouter, createWebHistory } from "vue-router";
import HomeView from "../views/HomeView.vue";

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes: [
    {
      path: "/",
      name: "home",
      component: HomeView,
    },
    {
      path: "/about",
      name: "about",
      // route level code-splitting
      // this generates a separate chunk (About.[hash].js) for this route
      // which is lazy-loaded when the route is visited.
      component: () => import("../views/AboutView.vue"),
    },
  ],
});

export default router;
```

- se importa dicho fichero en el **main.js** para que el almacén esté disponible para todos los componentes:

```javascript
import { createApp } from "vue";
import App from "./App.vue";
import router from "./router"; // <---

const app = createApp(App);
app.use(router);
app.mount("#app");
```

- en el _scaffolding_ del proyecto es recomendable crear una nueva carpeta _views_ donde guardar las distintas vistas de nuestra aplicación, que son componentes que renderizan una "_página_" de la aplicación (es decir, nuestros componentes ahora se dividen en 2 tipos: los que renderizan una "página", que irán a _Views_ y los que son parte de una página, que irán a _Components_). En el ejemplo del fichero de rutas anterior tenemos 2 vistas: _HomeView.vue_ y _AboutView.vue_.

## Crear las rutas
Las rutas de nuestra aplicación las definiremos en un fichero Javascript (por defecto **_/src/router/index.js_**). Allí creamos la instancia para nuestras rutas (el objeto que exportamos) y la configuramos. También debemos importar todos los componentes que definamos en el router:

```javascript
import { createWebHistory, createRouter } from 'vue-router'

// Importamos los componentes que se carguen en alguna ruta
import AppHome from './components/AppHome.vue'
import AppAbout from './components/AppAbout.vue'
import UsersTable from './components/UsersTable.vue'
import UserForm from './components/UserForm.vue'
import UserEdit from './components/UserEdit.vue'

const routes = [
  {
    path: '/',
    name: 'home',
    component: AppHome
  },{
    path: '/about',
    name: 'about',
    component: AppAbout
  },{
    path: '/users',
    component: UsersTable
  },{
    path: '/new',
    component: UserForm
  }
];

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes
})

export default router
```

Cada vez que cambie la URL en el navegador no cambiará todo el layout sino que sólo se cargará en la etiqueta

```html
<router-view></router-view>
```

el componente indicado para esa ruta. Dicha etiqueta estará normalmente en el fichero _App.vue_.

El modo _'history'_ de nuestro router indica que use rutas "amigables" y que no incluyan la # (piensa que en realidad no se están cargando diferentes páginas sino partes de una única página ya que es una SPA). Esta es la opción que escogeremos siempre en las aplicaciones SPA, pero cuando la publiquemos en producción habrá que configurar el servidor web (Apache, Nginx, ...) para que ante cualquier URL que no corresponda a un fichero existente devuelva el _index.html_. Si no, al recargar la página o entrar directamente en una URL como `/products` el servidor buscará ese fichero, no lo encontrará y devolverá un error 404. En desarrollo no tenemos este problema porque el servidor de _Vite_ ya lo hace (podéis ver cómo configurar los distintos servidores en la [documentación de vue-router](https://router.vuejs.org/guide/essentials/history-mode.html#Example-Server-Configurations)). La alternativa sería usar `createWebHashHistory()` pero en ese caso las rutas en vez de ser algo como `http://localhost:8080/products` serían `http://localhost:8080/#products`.

### Opciones de cada ruta

Para cada ruta que queramos mapear hay que definir:

- **path**: la url que hará que se cargue el componente
- **component**: el componente que se cargará donde se encuentre la etiqueta **\<router-view>** en el HTML

Además de esas propiedades podemos indicar:

- **name**: le damos a la ruta un nombre que luego podemos usar para referirnos a ella
- **props**: se usa en rutas dinámicas (lo veremos después) e indica que el componente recibirá el parámetro de la ruta en sus _props_. Si no se incluye esta opción el componente tendrá que acceder al parámetro _id_ desde `route.params.id`

## Crear un menú

Seguramente querremos un menú en nuestra SPA que nos permita ir a las diferentes rutas (que provocarán que se carguen los componentes). Para ello usaremos la etiqueta **\<router-link>**. Ejemplo:

```html
<router-link to="/">Home</router-link>
<router-link to="/about">Acerca de...</router-link>
```

Cuando accedemos a una ruta su elemento \<router-link> adquiere la clase _.router-link-active_.

Si le hemos puesto la propiedad _name_ a una ruta podemos hacer un enlace a ella con

```html
<router-link :to="{name: 'nombre_de_la_ruta'}">Home</router-link>
```

Fijaos que hemos de _bindear_ el atributo `to` porque ya no le pasamos texto sino una variable.

## Saltar a una ruta

Al hacer `.use(router)` en el fichero _main.js_ estamos declarando esa variable (_router_) en la instancia principal de la aplicación por lo que estará disponible para todos los componentes. 

La forma de acceder a ella es importar la función `useRouter` desde _vue-router_ y usarla para obtener el router:
```javascript
import { useRouter } from 'vue-router';
const router = useRouter();
```

Y ya la tenemos disponible en la variable `router`.

El código para cambiar la ruta desde Javascript es

```javascript
router.push(ruta);
```

Tenemos varios métodos para navegar por código:
- **`.push(newUrl)`**: salta a la ruta _newUrl_ y la añade al historial
- **`.replace(newURL)`**: salta a la nueva ruta pero reemplaza en el historial la ruta actual por esta
- **`.go(num)`**: permite saltar el num. de páginas indicadas adelante (ej. _router.go(1)_) o atrás (_router.go(-1)_) por el historial

Estos métodos son equivalentes a los métodos _history.push()_, _history.replace()_ y _history.go()_ de Javascript.

Además `push()` y `replace()` devuelven una promesa que se resuelve cuando ha terminado la navegación, así que podemos esperar a que acabe con `await`. Si la navegación no se ha podido hacer (por ejemplo porque un _guard_ la ha cancelado) la promesa se resuelve con un objeto que describe el fallo y si todo ha ido bien se resuelve con _undefined_:

```javascript
const failure = await router.push('/about');
if (failure) {
  // no se ha cambiado de ruta
}
```

En _Options API_ no es necesario el _useRouter_ sino que se accede directamente desde `this.$router`:

```javascript
this.$router.push('/about');
```

## Rutas dinámicas
Hemos visto que cada ruta mapea un componente. Sin embargo muchas veces necesitaremos que una misma ruta cargue un componente pero con datos diferentes. Por ejemplo si tenemos un componente para editar usuarios (llamado _UserEdit.vue_) necesitaremos que se cargue ese mismo componente pero con los datos del usuario 1, o del usuario 2, etc. Para ello usaremos rutas dinámicas que incluyen parámetros. Por ejemplo:
```javascript
const routes = [
...
  {
    path: '/new',
    name: 'newUser',
    component: UserForm
  },{
    path: '/edit/:id',
    name: 'editUser',
    component: UserForm,
    props: true
  }
];
```

En este caso la ruta _/edit/:id_ es dinámica porque incluye un parámetro llamado _id_ (el carácter `:` indica que es un parámetro). Esa ruta coincidirá con cualquier URL que comience por _`/edit/`_ y tenga algo más. Lo que haya tras la última _`/`_ lo asignará el _router_ a una variable llamada _id_ (el nombre que pongamos tras el carácter `:`). Por ejemplo si la URL es `/edit/5` el parámetro _id_ tendrá el valor `5` y si la URL es `/edit/23` el parámetro _id_ tendrá el valor `23`.

Ambas rutas cargarán el mismo componente _UserForm.vue_ pero en el segundo caso el componente recibirá un parámetro _id_ con el valor que haya en la URL. Para acceder a ese parámetro en el componente se utiliza erl objeto _route_ (ver más adelante) que obtendremos con `useRoute()` (OJO: no confundir con _router_ que es el objeto que gestiona las rutas):
```javascript
import { useRoute } from 'vue-router';
const route = useRoute();
```

Y el valor del parámetro _id_ estará en `route.params.id`. Una vez obtenido el valor del parámetro ya podemos usarlo para cargar los datos del usuario que corresponda.

Fijaos que en la definición de la ruta hemos puesto la opción `props: true`. Esto hace que el parámetro _id_ no sólo esté disponible en `route.params.id` sino que además el componente lo recibirá como una _prop_:
```javascript
const props = defineProps({
  id: {
    type: String,
    required: false
  }
});
```

De esta forma el componente podrá acceder al parámetro _id_ desde `props.id` sin necesidad de importar el _useRoute_ y acceder a `route.params.id`. Es una forma más cómoda de acceder al parámetro. 

### Paso de parámetros a una ruta dinámica
Al saltar a una ruta dinámica con _router.push()_ podemos pasar el valor del parámetro de 2 maneras:
- como parte de la URL:
  ```javascript
  router.push('/edit/5');
  ```

- como un objeto con el nombre de la ruta y los parámetros:
  ```javascript
  router.push({ name: 'editUser', params: { id: 5 } });
  ```

Se puede pasar más de un parámetro pero para que los pueda recibir el componente hay que definirlos todos en la ruta. Por ejemplo para hacer un `router.push({ name: 'books', params: { autor: 12, tema: 4 }})`

la ruta en el _router_ debería contener ambas variables:

```javascript
path: "/books/author/:autor/topic/:tema";
```

Podemos pasar también un objeto como parámetro pero antes debemos convertirlo a texto con `JSON.stringify()`. Sin embargo no es muy conveniente porque la URL quedaría demasiado larga y "sucia".

También se puede pasar una _query_ en lugar de parámetros. Por ejemplo
```javascript
router.push({ path: "/register", query: { plan: "private" } });
```

salta a la URL `/register?plan=private`. En el componente que se carga obtenemos la query pasada con `route.query` (obtenemos un objeto, en el ejemplo `{ plan: 'private' }`).

**IMPORTANTE**: Tened en cuenta que lo que se pasa como parámetro o consulta aparecerá en la URL por lo que no debemos enviar información sensible y no se recomienda enviar algo muy largo (como un objeto o array) para evitar que la URL quede "sucia".

Tambien es posible (aunque no es normal) pasar un parámetro desde una opción de menú a una ruta dinámica. Por ejemplo para editar el usuario 5 haríamos un elemento del menú así:
```html
<router-link :to="{name: 'editUser', params: {id: 5}}">
  Editar usuario 5
</router-link>
```

En este caso es necesario que la ruta dinámica tenga un _name_.

## El objeto _route_
Es un objeto que contiene información de la ruta actual (no confundir con _router_). 

La forma de acceder a él es importando la función `useRoute` desde _vue-router_ y usarla para obtener el route:
```javascript
import { useRoute } from 'vue-router';

const route = useRoute();
```

Y ya la tenemos disponible en la variable `route`.

Algunas de sus propiedades son:
- **params**: el objeto con los parámetros pasados a la ruta (puede haber más de uno)
- **query**: si hubiera alguna consulta en la ruta (tras '?') se obtiene aquí un objeto con ellas
- **path**: la ruta pasada (sin servidor ni querys, por ejemplo de `http://localhost:3000/users?company=5` devolvería '/users')
- **fullPath**: la ruta pasada (con las querys, por ejemplo de `http://localhost:3000/users?company=5` devolvería '/users?company=5')

En _Options API_ no se necesita el _useRoute_ sino que se accede directamente desde `this.$route`, ejemplo `this.$route.params.id`.

## Ruta no encontrada: 404 Not found
Si en nuestra aplicación cargamos una ruta que no coincide con ninguna de las definidas en el _router_ no se cargará ningún componente en el _RouterView_.

Una mejora de esto es crear una vista con lo que queramos mostrar ('404 - La página no existe' o algo similar) y hacer una ruta que cargue dicho componente.

Si llamamos a esa vista `PathNotFound.vue` la ruta a crear sería:

```javascript
{
  path: '/:pathMatch(.*)*',
  component: PathNotFound
},
```

Esta ruta hay que ponerla la última ya que coincidirá con cualquier URL (usa una expresión regular y la dice que la ruta coincida con '\*').

## Redireccionamiento
En el _router_ puedo también poner una ruta que haga una redirección a otra en lugar de cargar un componente.

```javascript
{
  path: '/a',
  redirect: '/b'
},
```

Lo que hace es que si se pone una URL `/a` la cambia automáticamente a `/b` y se buscará una ruta que coincida con esa.

También podemos poner _alias_ a una ruta de forma que se cargue un componente tanto si la URL es una como otra (en este caso no se cambiaría la URL):

```javascript
{
  path: '/a',
  component: A,
  alias: '/b'
},
```

Podés obtener más información en la [documentación de Vue-router](https://router.vuejs.org/guide/essentials/redirect-and-alias.html).

## Cambio de parámetros en una ruta
Si cambiamos a la misma ruta pero con distintos parámetros Vue reutiliza la instancia del componente y no vuelve a lanzar sus _hooks_ (created, mounted, ...). Esto hará que no se ejecute el código que tengamos allí. Por ejemplo supongamos que en una ruta '/edit/5' al cargar el componente se pide el registro 5 y se muestra en la página. Si a continuación cargamos la ruta '/edit/8' seguiremos viendo los datos del registro 5.

Podemos solucionar esto de 2 formas, ambas en el componente.

Podemos usar el _guard_ de componente `onBeforeRouteUpdate`, que se ejecuta cuando cambia la ruta pero se sigue mostrando el mismo componente, y realizar allí la carga de los datos:

```javascript
import { onBeforeRouteUpdate } from 'vue-router';

onBeforeRouteUpdate(async (to, from) => {
    // Código que responde al cambio. En 'to' tenemos la ruta nueva y en 'from' la anterior
    // Aquí cargamos los nuevos datos usando to.params.id (route.params.id aún tiene el valor anterior)
});
```

También podemos usar un _watcher_ para detectar el cambio en la ruta:

```javascript
import { watch } from 'vue';
watch(
    () => route.params.id,
    (newId, oldId) => {
        // Aquí cargamos los nuevos datos
    }
);
```

O en la _Options API_ usaríamos la propiedad _watch_ del componente:
```javascript
export default {
  watch: {
      '$route' (to, from) {
          // Aquí cargamos los nuevos datos
      }
  }
  ...
}
```

Cada vez que cambie el parámetro _id_ de la ruta se ejecutará ese código y recibirá en el parámetro _newId_ el nuevo valor y en _oldId_ el anterior. Fijaos que observamos `() => route.params.id` y no `() => route`: el objeto _route_ es siempre el mismo (lo que cambian son sus propiedades) así que un _watcher_ sobre él no se ejecutaría nunca. Veremos los _watchers_ más adelante o podéi consultar la [documentación de Vue](https://vuejs.org/guide/essentials/watchers.html).

## Vistas con nombre y subvistas
Podemos cargar más de un componente usando varias etiquetas `<router-view>`. Por ejemplo si nestra página constará de 3 componentes (uno en la cabecera, otro el principal y otro en un _aside_) pondremos en el HTML:

```html
<router-view class="cabecera" name="top"></router-view>
<router-view class="main"></router-view>
<router-view class="aside" name="aside"></router-view>
```

Para que se carguen los 3 componentes lo debemos indicar al definir las rutas:

```javascript
{
    path: '/',
    components: {
        default: CompMain,		// CompMain se cargará en el <router-view> sin nombre
        top: CompCabecera,
        aside: CompAside
    }
}
```

También un componente puede incluir su propia etiqueta `<router-view>` que cargue dentro de él un subcomponente en función de una subruta (son las **rutas anidadas**). Por ejemplo tenemos una ruta _/user/:id_ que carga un componente _User_ con el nombre y la imagen del usuario y debajo cargará, en función de la ruta:

- _/user/:id_: debajo cargará el componente con el home del usuario
- _/user/:id/profile_: debajo cargará el componente con el perfil del usuario
- _/user/:id/posts_: debajo cargará el componente con los posts del usuario

Definiremos la ruta con la propiedad **children**, que es un array de rutas como el principal. Fijaos que las rutas hijas no empiezan por `/` porque se añaden a la ruta del padre:

```javascript
{
  path: '/user/:id',
  component: User,
  children: [
    { path: '', component: UserHome },          // /user/:id
    { path: 'profile', component: UserProfile }, // /user/:id/profile
    { path: 'posts', component: UserPosts }      // /user/:id/posts
  ]
}
```

Y en el _template_ del componente _User_ pondremos el `<router-view>` donde se cargarán los componentes de las rutas hijas:
```html
<template>
  <h2>{ { user.name }}</h2>
  <img :src="user.photo" :alt="user.name">
  <router-view></router-view>
</template>
```

Podemos consultar toda la información referente al router de Vue en [https://router.vuejs.org/](https://router.vuejs.org/).

## Aplicación de ejemplo
Vamos a hacer que nuestra aplicación de la lista de tareas use _vue-router_ para tener varias vistas: una con la lista de tareas, otra con un formulario para añadir nuevas tareas, otra con información sobre cada tarea (añadiremos en _TodoItem.vue_ un botón de 'Ver') y una con información acerca de nosotros. Además crearemos un menú para navegar entre las diferentes vistas.

Podéis ver el código completo de la aplicación en este [repositorio de GitHub](https://github.com/juanseguravasco/vue-todo-list/tree/6-vue-router).

### router/index.js
```javascript
import { createRouter, createWebHistory } from 'vue-router'
import AddItem from "../views/AddItem.vue";
import TodoList from "../views/TodoList.vue";
import AppAbout from "../views/AppAbout.vue";
import ViewItem from "../views/ViewItem.vue";

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes: [
    {
      path: '/',
      name: 'home',
      component: TodoList,
    },
    {
      path: '/add',
      name: 'new-task',
      component: AddItem,
    },
    {
      path: '/view/:id',
      name: 'view-task',
      component: ViewItem,
    },
    {
      path: '/about',
      name: 'about',
      component: AppAbout,
    },
  ],
})

export default router
```

Definimos las rutas para las 4 vistas que tendrá nuestra aplicación. La ruta dinámica _/view/:id_ cargará el componente _ViewItem_  en cualquier ruta que comience por _/view/_ y le pasará a dicho componente un parámetro llamado _id_.

### App.vue
```vue
<template>
  <div>
    <header>
      <nav>
        <router-link to="/">Inicio</router-link>
        |
        <router-link to="/add">Añadir Tarea</router-link>
        |
        <router-link to="/about">Acerca de</router-link>
        |
      </nav>
    </header>
    <h1>Gestión de las cosas a hacer este año:</h1>
    <router-view></router-view>
  </div>
</template>
```

Ya no hay sección de _script_ porque no necesitamos código en este componente. En el _template_ hemos creado un menú con enlaces a las diferentes rutas y hemos puesto la etiqueta `<router-view>` donde se cargarán los componentes correspondientes a cada ruta.

### components/TodoItem.vue
Sólo creamos un nuevo botón para ver los detalles de la tarea que llama a _viewTodo_ cuyo código es:

```javascript
const router = useRouter();
const viewTodo = () => {
  router.push(`/view/${props.item.id}`);
};
```

### views/ViewItem.vue
```vue
<script setup>
import { useRoute } from "vue-router";
import { ref, computed, onMounted } from "vue";
import { store } from "../store/index.js";

const route = useRoute();
// computed para que se actualice si cambia el parámetro de la ruta
// y Number porque los parámetros son siempre strings y los id de json-server son números
const id = computed(() => Number(route.params.id));

const todo = computed(() => store.getTodoById(id.value));

const loading = ref(false);
onMounted(async () => {
  // si se entra directamente por la URL el store aún no tiene las tareas
  if (store.state.todos.length === 0) {
    loading.value = true;
    try {
      await store.fetchTodosAction();
    } catch (error) {
      alert("Error fetching todos: " + error.message);
    } finally {
      loading.value = false;
    }
  }
});
</script>

<template>
  <div>
    <p v-if="loading">Cargando...</p>
    <div v-else-if="todo">
      <h2>Tarea { { id }}</h2>
      <p><strong>Título: </strong>{ { todo.title }}</p>
      <p><strong>Hecha: </strong>{ { todo.done ? "Sí" : "No" }}</p>
    </div>
    <p v-else>No existe la tarea { { id }}</p>
  </div>
</template>
```

Obtiene el parámetro _id_ de la ruta usando `route.params.id` y usa ese valor para obtener la tarea del almacén y mostrar sus datos, como vemos en las _Dev Tools_:

![Vue Dev Tools mostrando la vista de una tarea](./img/devTools_TodoItem.png)

Hay que tener en cuenta 3 cosas que harían que una versión más sencilla de este componente fallara:
- los parámetros de la ruta son siempre _strings_ pero _json-server_ devuelve los _id_ como números, así que si buscamos la tarea comparando con `===` sin convertirlo no la encontraríamos (`'3' === 3` es _false_) y al hacer `todo.title` se produciría un error
- si se entra directamente escribiendo la URL (o se recarga la página) no se ha pasado por _TodoList_ así que el _store_ estará vacío y hay que cargar las tareas
- si guardáramos el _id_ en una constante (`const id = route.params.id`) no cambiaría al pasar de `/view/1` a `/view/2`, que es el problema que vimos en el apartado [Cambio de parámetros en una ruta](#cambio-de-parámetros-en-una-ruta). Por eso lo obtenemos con un _computed_

En el _store_ hemos añadido el método _getTodoById(id)_ que devuelve la tarea con el id indicado:
```javascript
  getTodoById(id) {
    if (this.debug) console.log("getTodoById triggered with id ", id);
    return this.state.todos.find((todo) => todo.id === id);
  },
```

aunque también podríamos haber buscado la tarea haciendo una petición al servidor para asegurarnos de mostrar su valor actual, por si otro usuario lo hubiera cambiado.
