# Autenticación en Vue 3
- [Autenticación en Vue 3](#autenticación-en-vue-3)
  - [Introducción](#introducción)
  - [Arquitectura recomendada](#arquitectura-recomendada)
  - [Store de autenticación](#store-de-autenticación)
  - [Servicio API con Axios e interceptores](#servicio-api-con-axios-e-interceptores)
    - [Interceptor de _request_](#interceptor-de-request)
    - [Interceptor de _response_](#interceptor-de-response)
    - [Importaciones circulares](#importaciones-circulares)
  - [Protección de rutas con Router](#protección-de-rutas-con-router)
  - [Vista Login](#vista-login)
  - [Expiración del Token (JWT)](#expiración-del-token-jwt)
    - [Opción recomendada (simple)](#opción-recomendada-simple)
    - [Opción avanzada: comprobar expiración manualmente](#opción-avanzada-comprobar-expiración-manualmente)
  - [Refresh Token](#refresh-token)
    - [¿Qué es un Refresh Token?](#qué-es-un-refresh-token)
    - [Flujo completo](#flujo-completo)
    - [Ejemplo básico de refresh en interceptor](#ejemplo-básico-de-refresh-en-interceptor)
  - [Resumen](#resumen)

## Introducción

La autenticación basada en tokens funciona de la siguiente manera:

1. El usuario envía sus credenciales (email y password).
2. El servidor responde con un **JWT (JSON Web Token)**.
3. El frontend:
   - Guarda el token en el **store (Pinia)**.
   - Lo guarda en **localStorage** para mantener sesión tras recargar.
4. En cada petición HTTP se envía el token en la cabecera:

```
Authorization: Bearer <token>
```

Si el servidor responde `401 Unauthorized`, significa que el token no es válido o ha expirado y el usuario debe autenticarse de nuevo.

## Arquitectura recomendada

```
src/
 ├── stores/
 │     └── auth.js
 ├── services/
 │     └── api.js
 ├── router/
 │     └── index.js
 └── views/
       └── Login.vue
```

Separar responsabilidades evita código desordenado y difícil de mantener.

## Store de autenticación

Fichero `stores/auth.js`

```js
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'
import api from '@/services/api'

export const useAuthStore = defineStore('auth', () => {

  const token = ref(localStorage.getItem('token') || null)

  const isAuthenticated = computed(() => !!token.value)

  async function login(credentials) {
    const response = await api.post('/login', credentials)

    token.value = response.data.token
    localStorage.setItem('token', token.value)
  }

  function logout() {
    token.value = null
    localStorage.removeItem('token')
  }

  return {
    token,
    isAuthenticated,
    login,
    logout
  }
})
```

Aquí se centraliza el estado de la autenticación. En muchas ocasiones no nos interesará sólo el token sino un objeto _user_ con la información del usuario autenticado que nos devolverá el _backend_ tras autenticarse, por ejemplo:

```js
const user = ref({
  name: null, 
  token: localStorage.getItem('token'), 
  role: null,
})
```

La inicialización del token se hace leyendo el valor de `localStorage` para mantener la sesión tras recargar la página.

**OJO**: cualquier código Javascript que se ejecute en nuestra página puede leer el _localStorage_, así que si nuestra aplicación tiene una vulnerabilidad XSS (un atacante consigue inyectar código Javascript, por ejemplo con `v-html` sobre datos que ha escrito un usuario) podrá robar el token y hacerse pasar por el usuario. Por eso hay que evitar el XSS (Vue ya escapa todo lo que mostramos con `{ { }}`) y los tokens deben caducar pronto. La alternativa más segura es que el servidor guarde el token en una _cookie_ _HttpOnly_, que no es accesible desde Javascript.

El _computed_ que creamos permite siempre saber si el usuario está autenticado o no y al estar cacheado sólo se ejecutará de nuevo cuando el token cambie.

## Servicio API con Axios e interceptores

Fichero `services/api.js`

```js
import axios from 'axios'
import { useAuthStore } from '@/stores/auth'

const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL
})

export default api
```

### Interceptor de _request_

Añade automáticamente el token a todas las peticiones.

```js
api.interceptors.request.use((config) => {

  const authStore = useAuthStore()
  const token = authStore.token

  if (token) {
    config.headers.Authorization = `Bearer ${token}`
  }

  return config
})
```

### Interceptor de _response_

Detecta errores 401 y redirige al login.

```js
api.interceptors.response.use(
  response => response,
  async error => {

    if (error.response?.status === 401) {

      const authStore = useAuthStore()
      authStore.logout()

      // importamos el router aquí y no al principio del fichero (ver más abajo)
      const { default: router } = await import('@/router')
      router.replace({
        path: '/login',
        query: { redirect: router.currentRoute.value.fullPath }
      })
    }

    return Promise.reject(error)
  }
)
```

Si el backend devuelve `401`:
- Se elimina el token.
- Se redirige al login.
- Se guarda la ruta que el usuario intentaba visitar.

### Importaciones circulares
Fijaos que el _store_ importa `services/api.js`, el _router_ importa el _store_ y el interceptor de `api.js` necesita el _router_. Si en `api.js` importáramos el _router_ al principio del fichero (`import router from '@/router'`) tendríamos una **importación circular**: _router_ → _store_ → _api_ → _router_. Al cargarse los módulos uno de ellos se ejecutaría cuando el otro aún no está inicializado. Mientras lo importado sólo se use dentro de funciones suele funcionar, pero es frágil: en cuanto algún módulo use lo importado al cargarse (o cambie el orden de los _imports_) aparecen errores del tipo _Cannot access 'router' before initialization_ difíciles de entender.

Para evitarlo en el interceptor obtenemos el _router_ de forma perezosa con `await import('@/router')`, que sólo se ejecuta cuando hay un error 401 y para entonces todos los módulos ya están cargados. Con el _store_ no tenemos ese problema porque `useAuthStore()` sólo se llama dentro de las funciones de los interceptores, no al cargar el fichero.

## Protección de rutas con Router

Fichero `router/index.js`

```js
import { createRouter, createWebHistory } from 'vue-router'
import { useAuthStore } from '@/stores/auth'
import Login from '@/views/Login.vue'
import DatosView from '@/views/DatosView.vue'

const routes = [
  {
    path: '/login',
    component: Login
  },
  {
    path: '/datos',
    component: DatosView,
    meta: { requiresAuth: true }
  }
]

const router = createRouter({
  history: createWebHistory(),
  routes
})

router.beforeEach((to, from) => {

  const authStore = useAuthStore()

  if (to.meta.requiresAuth && !authStore.isAuthenticated) {
    return {
      path: '/login',
      query: { redirect: to.fullPath }
    }
  }

})

export default router
```

Además de simplemente proteger una ruta podemos indicar para qué roles se permite el acceso:

```js
...
{ path: '/datos', component: DatosView, meta: { requiresAuth: true, roles: ['admin','vendor'] } },
...

router.beforeEach((to, from) => {
  const authStore = useAuthStore()
  if (to.meta.requiresAuth && !authStore.isAuthenticated) {
    return {
      path: '/login',
      query: { redirect: to.fullPath }
    }
  }
  if (to.meta.roles?.length) {
    // suponemos que el store guarda el objeto user con su rol, como vimos antes
    const role = authStore.user?.role
    if (!role || !to.meta.roles.includes(role)) {
      return '/forbidden'
    }
  }
})
```

Si el _guard_ no devuelve nada se permite la navegación, así que no tenemos que preocuparnos de llamar a ninguna función en cada caso (con el antiguo parámetro `next` era fácil olvidar llamarlo en alguna rama y la navegación se quedaba colgada).

## Vista Login

Fichero `Login.vue`

```vue
<script setup>
import { ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { useAuthStore } from '@/stores/auth'

const email = ref('')
const password = ref('')
const error = ref(null)

const route = useRoute()
const router = useRouter()
const authStore = useAuthStore()

async function handleLogin() {
  try {
    await authStore.login({
      email: email.value,
      password: password.value
    })

    const redirectPath = route.query.redirect || '/'
    router.push(redirectPath)

  } catch (err) {
    error.value = 'Credenciales incorrectas'
  }
}
</script>

<template>
  <form @submit.prevent="handleLogin">
    <input v-model="email" placeholder="Email" />
    <input v-model="password" type="password" placeholder="Password" />
    <button>Login</button>
    <p v-if="error">{ { error }}</p>
  </form>
</template>
```

## Expiración del Token (JWT)

Un JWT incluye un campo `exp` que indica la fecha de expiración.

### Opción recomendada (simple)

No comprobar nada manualmente.

- El backend controla la expiración.
- Si el token expira → devuelve 401.
- El interceptor gestiona el logout automáticamente.


### Opción avanzada: comprobar expiración manualmente

```js
import { jwtDecode } from 'jwt-decode'

function isTokenExpired(token) {
  const decoded = jwtDecode(token)
  return decoded.exp * 1000 < Date.now()
}
```

Si está expirado:

```js
logout()
```

## Refresh Token

### ¿Qué es un Refresh Token?

En vez de obligar al usuario a loguearse cuando el token expira:

- **Access token** → corta duración (5-15 minutos)
- **Refresh token** → larga duración (días o semanas)

Cuando el access token expira:
1. Se envía el refresh token al servidor.
2. El servidor devuelve un nuevo access token.
3. La petición original se repite automáticamente.
4. El usuario no nota nada.

### Flujo completo

```
Login → accessToken + refreshToken
Peticiones → accessToken
Si 401 → intentar refresh
Si refresh OK → repetir petición
Si refresh falla → logout
```

### Ejemplo básico de refresh en interceptor

```js
let isRefreshing = false

api.interceptors.response.use(
  response => response,
  async error => {

    const authStore = useAuthStore()

    if (error.response?.status === 401 && !isRefreshing) {

      isRefreshing = true

      try {
        const response = await axios.post('/auth/refresh', {
          refreshToken: localStorage.getItem('refreshToken')
        })

        authStore.token = response.data.token
        localStorage.setItem('token', response.data.token)

        error.config.headers.Authorization = `Bearer ${response.data.token}`

        return api(error.config)

      } catch (err) {
        authStore.logout()
        const { default: router } = await import('@/router')
        router.push('/login')
      } finally {
        isRefreshing = false
      }
    }

    return Promise.reject(error)
  }
)
```

## Resumen

| Elemento | Función |
|----------|----------|
| Pinia | Estado global de autenticación |
| localStorage | Persistencia tras recarga |
| Axios request interceptor | Añade token automáticamente |
| Axios response interceptor | Detecta 401 |
| Router guard | Protege rutas |
| Refresh token | Renovación automática |
