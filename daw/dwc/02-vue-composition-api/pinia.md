# Pinia
Tabla de contenidos
- [Pinia](#pinia)
  - [Introducción](#introducción)
  - [Instalar y configurar Pinia](#instalar-y-configurar-pinia)
  - [Crear un store](#crear-un-store)
  - [Usar Pinia en un componente](#usar-pinia-en-un-componente)
  - [state en formularios](#state-en-formularios)


## Introducción
Es un '_State Management Pattern_' basado en el patrón **Flux** que sirve para controlar el flujo de datos en una aplicación. Sustituye a la anterior librería usada en _Vue 2_ llamada _Vuex_.

Según la filosofía de _Vue_ cada componente es una unidad funcional que contiene 3 partes:
- **estado**: los datos o _source of truth_ que maneja en componente
- **vista**: la representación del _estado_ que se ve en la aplicación
- **acciones**: la forma en que el _estado_ puede cambiar para reaccionar a entradas del usuario en  la _vista_

Por ejemplo, el componente _contador_ sería:

```vue
<script setup>
import { ref } from 'vue'

// state
const count = ref(0)

// actions
const increment = () => {
  count.value++
}
</script>

<!-- view -->
<template>
  { { count }}
  <button @click="increment">Increment</button>
</template>
```

Esto es lo que se llama **_one-way data flow_**.

El problema lo tenemos cuando un componente necesita acceder a datos (_state_) de otro componente. 

En Vue la comunicación entre componentes padre-hijo se hace hacia abajo mediante `props` y hacia arriba emitiendo eventos (`emit`). Y vimos que si distintos componentes que no son padre-hijo tenían que compartir un mismo estado (acceder a los mismos datos) surgían problemas e intentamos solucionarlos con el patrón _store pattern_. Esto puede servir para pequeñas aplicaciones pero cuando crecen se hace difícil seguir los cambios. Para esos casos debemos usar _Pinia_, que proporciona un almacén de datos centralizado para todos los componentes de la aplicación y hace que los cambios en esos datos sean rastreables desde las _DevTools_. Aunque un componente puede modificar directamente los datos del almacén, por convención se cambian mediante sus acciones, de forma que todo el código que modifica el estado esté en un único sitio.

El uso de _Pinia_ es imprescindible en aplicaciones de tamaño medio o grande pero incluso para aplicaciones pequeñas nos ofrece ventajas frente a un _store pattern_ hecho por nosotros como soporte para las _DevTools_ y para _Server Side Rendering_ o uso de Typescript. 

Como ya dijimos, no debemos almacenar todos los datos en el _store centralizado_ sino sólo los que necesitan varios componentes (los datos privados de un componente deben permanecer en él).

## Instalar y configurar Pinia
La forma más sencilla de utilizar _Pinia_ es incluirla a la hora de crear nuestro proyecto cuando nos pregunta si queremos usarla. Esto hace que la instalación y configuración de la herramienta se haga automáticamente. 

Al entrar en nuestro nuevo proyecto vemos que dentro de `/src` se ha creado una carpeta llamada `stores/` donde crearemos los distintos almacenes de datos (podemos tener sólo uno o varios).

Para poder usar _Pinia_ en los distintos componentes vemos que en el fichero `main.js` se importa la función `createPinia()` y se indica que se use en la instancia de Vue:
```javascript
import { createApp } from 'vue'
import { createPinia } from 'pinia' // <---
import App from './App.vue'
import router from './router'

createApp(App).use(createPinia()).use(router).mount('#app')
```

Si queremos usar _Pinia_ en un proyecto existente donde no la seleccionamos al crear el proyecto deberemos instalar la librería como dependencia de producción y modificar el fichero `main.js` para que pueda usarse, como hemos visto arriba. Luego crearemos la carpeta `/src/stores/` y en ella los almacenes que queramos usar. 

## Crear un store
Ahora hay que crear el fichero del store. Podemos tener todos los datos en un único fichero o, si son muchos, hacer ficheros diferentes. Por ejemplo para el contador que vamos a usar de ejemplo crearemos su store en **/src/stores/counter.js**. 

Al crear un almacén pondremos en él todas las variables que vaya a usar más de un componente y los métodos para acceder a ellas y modificarlas. Por ejemplo, para compartir el contador haríamos:

```javascript
import { ref, computed } from 'vue'
import { defineStore } from 'pinia'

export const useCounterStore = defineStore('counter', () => {
  const count = ref(0)
  const binaryCount = computed(() => count.value.toString(2))
  function increment() {
    count.value++
  }
  function decrement() {
    count.value--
  }

  return { count, binaryCount, increment, decrement }
})
```

En este ejemplo hemos creado un almacén que tiene un dato (_count_), un dato calculado (_binaryCount_) que es el contador en binario y dos métodos para cambiar su valor (_increment_ y _decrement_). El primer parámetro de `defineStore` es el nombre con el que veremos el almacén desde las _DevTools_ (por si tenemos varios) y el segundo su función _setup_.

Desde la consola del navegador podemos usar las _DevTools_ para ver nuestro almacén. Para ello vamos a la pestaña de Vue y desde el _Inspector_ buscamos _Pinia_:

![DevTools - Pinia](./img/DevTools-Pinia.png)

Si al crear el proyecto hemos incorporado _Pinia_ nos ha creado un almacén de ejemplo como el anterior.

El _store_ puede acceder a variables globales como _router_ o _route_ si las necesita importándolas directamente:
```javascript
import { useRouter, useRoute } from 'vue-router'
import { ref, computed } from 'vue'
import { defineStore } from 'pinia'

export const useCounterStore = defineStore('counter', () => {
  const count = ref(0)
  const router = useRouter()
  const route = useRoute()
  ...
})
```
También puede importar otros _stores_ si necesita acceder a sus datos.

## Usar Pinia en un componente
Para usar el almacén en un componente debemos importarlo y crear una instancia del mismo. Esto se hace llamando a la función que hemos exportado al definir el almacén (en este caso `useCounterStore()`). Con eso ya podemos usar el almacén como si fuera local al componente. Por ejemplo, en un componente _Counter.vue_ haríamos:
```javascript
<script setup>
import { useCounterStore } from '../stores/counter.js'

const counterStore = useCounterStore()
</script>

<template>
  <div>
    <p>Count: { { counterStore.count }}</p>
    <p>Binary Count: { { counterStore.binaryCount }}</p>
    <button @click="counterStore.decrement">-</button>
    <button @click="counterStore.increment">+</button>
  </div>
</template>
```

Si no queremos acceder a todo el almacén sino sólo a algunas variables podemos usar la desestructuración pero no directamente (se perdería la reactividad) sino con `storeToRefs()`:
```javascript
<script setup>
import { useCounterStore } from '../stores/counter.js'
import { storeToRefs } from 'pinia'

const counterStore = useCounterStore()
const { count } = storeToRefs(counterStore)
const { increment, decrement } = counterStore
</script>

<template>
  <div>
    <p>Count: { { count }}</p>
    <button @click="decrement">-</button>
    <button @click="increment">+</button>
  </div>
</template>
```

Fijaos que ahora puedo acceder a `count` directamente sin usar `counterStore.count` porque lo he desestructurado.

Con las acciones no es necesario usar `storeToRefs()` porque no son reactivas.

## state en formularios
Si queremos usar un formulario para modificar un _state_ del _store_ podemos asociarlo al input con la directiva **v-model** (`v-model="counterStore.count"`) y funcionará, pero entonces el input estaría escribiendo directamente sobre el _state_ y nos saltaríamos la convención de cambiarlo mediante acciones.

Tenemos varias soluciones:
- lo más habitual en un formulario es trabajar sobre una **copia local** de los datos: el _v-model_ modifica la copia y al enviar el formulario llamamos a la acción del _store_ que guarda los cambios. Así además el usuario puede cancelar sin haber modificado nada en el _store_:
```javascript
const counterStore = useCounterStore()
const count = ref(counterStore.count)   // copia local que modifica el v-model

const save = () => {
  counterStore.setCount(count.value)    // acción del store (habría que añadirla) que cambia el state
}
```
- si queremos que cada cambio en el input se guarde en el _store_ al momento, podemos no usar el v-model sino descomponerlo en un _:value_ y un _@input_ que llame a la acción
- o podemos usar un _computed_ con un _getter_ que devuelva el _state_ y un _setter_ que llame a la acción, como vimos en el capítulo de [Profundizando en Vue](./profundizando.md#computed), y ponerle a él el _v-model_

Podéis obtener más información sobre _Pinia_ en la [documentación oficial](https://pinia.vuejs.org/).
