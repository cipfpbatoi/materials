# APIs HTML5: Drag And Drop. Local Storage. Geolocalización. Mapas con Leaflet y Google Maps
- [APIs HTML5: Drag And Drop. Local Storage. Geolocalización. Mapas con Leaflet y Google Maps](#apis-html5-drag-and-drop-local-storage-geolocalización-mapas-con-leaflet-y-google-maps)
  - [Introducción](#introducción)
  - [HTML Drag And Drop API](#html-drag-and-drop-api)
    - [Eventos](#eventos)
    - [Pasos básicos](#pasos-básicos)
    - [Cosas a tener en cuenta](#cosas-a-tener-en-cuenta)
  - [Almacenamiento en el cliente: API Storage](#almacenamiento-en-el-cliente-api-storage)
    - [A tener en cuenta](#a-tener-en-cuenta)
    - [Storage vs cookies](#storage-vs-cookies)
    - [Cookies](#cookies)
  - [Geolocation API](#geolocation-api)
  - [Mapas con Leaflet y OpenStreetMap](#mapas-con-leaflet-y-openstreetmap)
    - [Leaflet en un proyecto de Vite](#leaflet-en-un-proyecto-de-vite)
    - [Mapa con nuestra posición](#mapa-con-nuestra-posición)
  - [Google Maps API](#google-maps-api)

## Introducción
En este tema veremos diferentes APIs incluidas en HTML5 (como la de Local Storage) y cómo incluir mapas en nuestras páginas con la librería Leaflet o con la API de Google Maps.

HTML5 incluye un buen número de APIs que facilitan el trabajo con cosas complejas, como
* APIs para manejo de audio y vídeo
* APIs para manejo de formularios
* API de dibujo canvas (en el módulo de DIW)

Aquí veremos Drag & Drop, Storage y Geolocation. Hay muchas más (History, Web Workers, File, Notifications, ...) que podéis consultar en la [lista de Web APIs de MDN](https://developer.mozilla.org/es/docs/Web/API).

## HTML Drag And Drop API
Permite arrastrar y soltar elementos en una página web. Se puede arrastrar cualquier nodo del DOM: una imagen, un enlace, un texto seleccionado o cualquier otro elemento. Por defecto, las imágenes, los enlaces y el texto seleccionado ya se pueden arrastrar. Para poder arrastrar otro elemento hay que ponerle el atributo **`draggable="true"`**, ya sea en el HTML o desde JS (`elemento.draggable = true`). Con `draggable="false"` impedimos que se arrastre aunque por defecto se pudiera.

NOTA: si hacemos _draggable_ un elemento, por ejemplo un párrafo, ya no se puede seleccionar su texto con el ratón, porque al pinchar y arrastrar se mueve en vez de seleccionarse.

En un arrastre hay 2 papeles:
- el **elemento que se arrastra** (_origen_)
- el **elemento sobre el que se suelta** (_destino_)

Para que el destino sepa qué le han soltado se usa la propiedad **`dataTransfer`** del evento. Es un "contenedor" que se llena al empezar el arrastre y se lee al soltar.

### Eventos

| Se produce en... | Evento | Cuándo |
|---|---|---|
| origen | `dragstart` | Al empezar a arrastrar |
| origen | `drag` | Continuamente mientras se arrastra |
| origen | `dragend` | Al acabar el arrastre, **se haya soltado donde se haya soltado** (o se haya cancelado con `Esc`) |
| destino | `dragenter` | Cuando el elemento arrastrado entra en él |
| destino | `dragover` | Continuamente mientras el elemento arrastrado está encima (cada pocos cientos de ms) |
| destino | `dragleave` | Cuando el elemento arrastrado sale de él |
| destino | `drop` | Cuando se suelta sobre él, **sólo si es un destino válido** |

### Pasos básicos
Vamos a ver un ejemplo en el que podemos arrastrar una imagen a cualquiera de las 2 zonas:
```html
<img id="logo" src="logo.png" alt="Logo">
<div class="drop">
  <p>Puedes soltar aquí la imagen</p>
</div>
<div class="drop">
  <p>Y también aquí</p>
</div>
```

1. **Al empezar a arrastrar** (evento [`dragstart`](https://developer.mozilla.org/es/docs/Web/API/HTMLElement/dragstart_event) del origen) guardamos en el `dataTransfer` lo que necesitará el destino para saber qué le han soltado. Se guarda con **`.setData(tipo, valor)`**. El tipo normalmente es `'text/plain'` y el valor suele ser el `id` del elemento:
```javascript
document.getElementById('logo').addEventListener('dragstart', (event) => {
  event.dataTransfer.setData('text/plain', event.target.id)   // guardamos 'logo'
})
```
Si no guardamos nada, el navegador guarda automáticamente el `src` de una imagen o el `href` de un enlace.

2. **Mientras está encima de un destino** (evento [`dragover`](https://developer.mozilla.org/es/docs/Web/API/HTMLElement/dragover_event)). Por defecto los navegadores **no permiten soltar** en ningún elemento. Para que un elemento sea un destino válido hay que cancelar ese comportamiento con `preventDefault()`. Si no lo hacemos, al soltar no se producirá el evento `drop`:
```javascript
document.querySelectorAll('.drop').forEach((zona) => {
  zona.addEventListener('dragover', (event) => {
    event.preventDefault()
  })
})
```

3. **Al soltar** (evento [`drop`](https://developer.mozilla.org/es/docs/Web/API/HTMLElement/drop_event) del destino) también hay que llamar a `preventDefault()`. Si no, el navegador hará su acción por defecto: por ejemplo, abrir la imagen o el enlace soltado. Después leemos los datos con **`.getData(tipo)`** y hacemos lo que corresponda. Normalmente, añadir el elemento arrastrado como hijo del destino:
```javascript
document.querySelectorAll('.drop').forEach((zona) => {
  zona.addEventListener('drop', (event) => {
    event.preventDefault()
    const id = event.dataTransfer.getData('text/plain')     // obtenemos 'logo'
    const elemento = document.getElementById(id)
    if (elemento) {                        // puede que nos suelten otra cosa
      event.currentTarget.append(elemento)
    }
  })
})
```

<iframe src="./demos/api-draganddrop.html" title="Drag and drop" style="width:100%; height:140px; border:1px solid #ddd; border-radius:8px;" loading="lazy"></iframe>

<p><a href="/materials/daw/dwc/01-js/demos/api-draganddrop.html">Abre el ejemplo en una pestaña nueva</a>.</p>

### Cosas a tener en cuenta
- **`event.target` no es la zona**. Es el elemento concreto que hay bajo el ratón: el `<p>` de dentro de la zona o incluso la propia imagen si ya estaba en ella. Si hiciéramos `event.target.append(...)`, la imagen acabaría dentro del `<p>`, o se produciría un error al intentar meterla dentro de sí misma. Debemos usar **`event.currentTarget`** (el elemento que tiene el escuchador) o `event.target.closest('.drop')`.
- **Comprobad lo que os sueltan**. Se puede soltar cualquier cosa sobre un destino válido: un fichero del escritorio, un texto seleccionado en otra ventana... En esos casos `getData('text/plain')` no devuelve lo que esperamos y `getElementById` devuelve `null`.
- **`getData()` sólo funciona en el `drop`**. Por seguridad, en `dragenter`, `dragover` o `dragleave` el `dataTransfer` no deja leer los datos (sólo sus tipos). Si para decidir si un destino es válido necesitamos saber qué se está arrastrando, lo decidiremos en el `dragstart`. Allí podemos guardar el elemento en una variable o, mejor, poner una clase a los destinos válidos y comprobarla en el `dragover`:
```javascript
zona.addEventListener('dragover', (event) => {
  if (event.currentTarget.classList.contains('dropable')) {
    event.preventDefault()
  }
})
```
- **Feedback visual**. Lo normal es marcar con clases CSS el elemento que se arrastra y los destinos válidos. Esas clases se ponen en el `dragstart` y se quitan en el `dragend`, que siempre se produce. Pero cuidado: `dragend` se produce en el elemento origen. Si en el `drop` lo habéis borrado del DOM (por ejemplo, porque volvéis a pintar la lista), el evento no llegará a ningún escuchador que tengáis en un elemento padre.
- **`dragenter` y `dragleave` también se producen al pasar por los hijos** del destino. Al pasar del destino a un hijo suyo se produce `dragleave` en el destino, aunque sigamos dentro. Si usamos estos eventos para resaltar la zona, comprobaremos si realmente hemos salido con `!zona.contains(event.relatedTarget)`.
- **Delegación de eventos**. Si los elementos arrastrables se crean y se borran (por ejemplo, al volver a pintar una lista), es más sencillo poner los escuchadores en un contenedor que no cambia. Todos estos eventos se propagan hacia arriba.
- **`effectAllowed` y `dropEffect`**. Indican si la operación es de mover, copiar o enlazar (`'move'`, `'copy'`, `'link'`) y cambian el cursor que se muestra. Se ponen en el `dragstart` (`effectAllowed`) y en el `dragover` (`dropEffect`).
- **Pantallas táctiles**. Esta API está pensada para el ratón y en muchos navegadores móviles no funciona o funciona mal. Si se necesita en móvil, se suele usar una librería como [SortableJS](https://sortablejs.github.io/Sortable/).

Podéis ver más información en [MDN: HTML Drag and Drop API](https://developer.mozilla.org/es/docs/Web/API/HTML_Drag_and_Drop_API).

> EJERCICIO: haced el ejercicio del tablero de tareas que tenéis en Aules.

## Almacenamiento en el cliente: API Storage
Antes de HTML5 la única manera que tenían los programadores de guardar algo en el navegador del cliente (como sus preferencias, su idioma predeterminado para nuestra web, etc) era utilizando _cookies_. Las cookies tienen muchas limitaciones y es engorroso trabajar con ellas.

HTML5 incorpora la [API de Storage](https://developer.mozilla.org/es/docs/Web/API/Web_Storage_API/Using_the_Web_Storage_API) para subsanar esto. Para guardar grandes cantidades de datos estructurados existe otra API más avanzada, [IndexedDB](https://developer.mozilla.org/es/docs/Web/API/IndexedDB_API), que soportan todos los navegadores actuales.

El funcionamiento de la API Storage es muy sencillo: dentro del objeto _window_ tenemos los objetos **localStorage** y **sessionStorage**, donde podemos almacenar información en el espacio de almacenamiento local (unos 5 MB por origen, según el navegador; mucho más de lo que teníamos con las cookies). La diferencia entre ellos es:
* lo almacenado en **_localStorage_** nunca expira: permanece allí hasta que lo borremos (nosotros o el usuario) y se comparte entre todas las pestañas del mismo origen
* lo almacenado en **_sessionStorage_** es de cada pestaña: se mantiene si recargamos la página, pero se elimina al cerrar la pestaña

Todos los navegadores actuales soportan esta API.

Tanto _localStorage_ como _sessionStorage_ son como un objeto global al que tengo acceso desde el código. Lo que puedo hacer con ellos es:
* **Guardar** un dato: `localStorage.setItem('dato', 'valor')`
* **Recuperar** un dato: `const miDato = localStorage.getItem('dato')`. Si no existe devuelve `null`
* **Borrar** datos: `localStorage.removeItem('dato')` para borrar 'dato'. Si quiero borrar TODO lo que tengo `localStorage.clear()`
* Saber **cuántos** datos tenemos: `localStorage.length`

También funciona `localStorage.dato = 'valor'`, pero es mejor usar los métodos: así no hay conflictos con nombres como `length` o `clear`.

**Sólo se pueden guardar cadenas de texto**. Si guardamos un número se convierte a cadena (`setItem('edad', 5)` y luego `getItem('edad')` devuelve `'5'`). Si queremos guardar un objeto o un array hay que convertirlo a una cadena JSON:
```javascript
localStorage.setItem('dato', JSON.stringify(miObjeto))
const miObjeto = JSON.parse(localStorage.getItem('dato'))
```

Cada vez que cambia la información del _localStorage_ se produce un evento **storage**, pero **sólo en las otras pestañas o ventanas** del mismo origen, no en la que ha hecho el cambio. Sirve, por ejemplo, para que una pestaña actualice su información si otra cambia algún dato:
```javascript
window.addEventListener('storage', (event) => {
  // event.key: el dato que ha cambiado
  // event.oldValue y event.newValue: su valor anterior y el nuevo
  actualizaDatos()
})
```

> EJERCICIO: comprueba qué tienes almacenado en el localStorage y el sessionStorage de tu navegador (en las herramientas de desarrollador, pestaña _Aplicación_ o _Almacenamiento_). Guarda y recupera algunas variables. Luego cierra la pestaña y vuelve a abrir la página. ¿Están las variables guardadas en localStorage? ¿Y las de sessionStorage? ¿Y si sólo recargas la página?

Puedes ver un ejemplo [en este vídeo](https://www.youtube.com/watch?v=ASQQUSFtr8g&list=PLI7nHlOIIPOJtTDs1HVJABswW-xJcA7_o&index=65) de cómo almacenar en el _Storage_ datos del usuario.

### A tener en cuenta
_localStorage_, _sessionStorage_ y _cookies_ almacenan información en un navegador específico del cliente, y por tanto:
* No podemos asegurar que permanece ahí
* Puede ser borrada/manipulada, así que hay que comprobar lo que leemos (por ejemplo, `JSON.parse` dará error si alguien ha modificado el dato y ya no es JSON válido)
* Puede ser leída por cualquier script de la página, por lo que NO es adecuada para almacenar información sensible (contraseñas, tokens...) pero sí para preferencias del usuario, marcadores de juegos, etc

Podríamos usar _localStorage_ para almacenar localmente los datos con los que trabaja una aplicación web. Así conseguiríamos minimizar los accesos al servidor y que la velocidad de la aplicación sea mucho mayor al trabajar con datos locales. Pero periódicamente debemos sincronizar la información con el servidor.

### Storage vs cookies
Ventajas de localStorage:
* Unos 5 MB de almacenamiento frente a unos 4 KB por cookie
* Todas las cookies del dominio se envían al servidor con cada petición al mismo, lo que aumenta el tráfico innecesariamente
* Es mucho más fácil de usar

Ventajas de las cookies:
* Se envían al servidor con cada petición, así que el servidor puede leerlas (por eso se usan para las sesiones)
* El servidor puede crear cookies con el atributo `HttpOnly`, que no se pueden leer desde JavaScript. Eso las protege si un atacante consigue inyectar código en la página (_XSS_, _Cross-Site Scripting_). Las cookies que creamos nosotros con `document.cookie` **no** tienen esa protección

### Cookies
Son pequeñas cadenas de texto que el navegador guarda asociadas a un dominio. Tienen las siguientes limitaciones (pueden variar algo según el navegador):
* Máximo unos 4 KB por cookie
* Un número máximo de cookies por dominio (en torno a 150-180 en los navegadores actuales). Si se supera, se borran las más antiguas

Cada cookie almacena los siguientes datos:
* Nombre de la cookie (obligatorio)
* Valor de la misma
* _expires_: fecha en que se borrará. Si no se pone, es una _cookie de sesión_ y se borra al cerrar el navegador
* _max-age_: en lugar de _expires_ podemos indicar aquí los segundos que durará la cookie antes de expirar
* _path_: ruta desde dónde es accesible (/: todo el dominio, /xxx: esa carpeta y subcarpetas). Si no se pone nada sólo lo será desde la carpeta actual
* _domain_: dominio desde el que es accesible. Si no ponemos nada sólo lo será desde este dominio exacto. Si lo ponemos, también desde sus subdominios
* _secure_: si aparece indica que sólo se enviará esta cookie con https
* _samesite_: si se envía la cookie en peticiones que vienen de otras webs (`Strict`, `Lax` o `None`). Por defecto los navegadores usan `Lax`

Un ejemplo de cookie sería:

```
username=John%20Doe; max-age=86400; path=/; samesite=lax
```

El valor no puede contener espacios, `;` ni `,`, por eso se codifica con `encodeURIComponent()` (el espacio se convierte en `%20`).

Se puede acceder a las cookies desde **document.cookie**. Al leerlo obtenemos una cadena con todas las cookies de la página separadas por `'; '` (sólo nombre y valor, ej. `'username=John%20Doe; tema=oscuro'`). Al asignarle algo **no se borran las demás**: se crea o modifica sólo esa cookie. Para trabajar con ellas conviene que creemos funciones para guardar, leer o borrar cookies, por ejemplo:

* Crear una nueva cookie

```javascript
function setCookie(name, value, { maxAge, path = '/', secure } = {}) {
  document.cookie = name + '=' + encodeURIComponent(value) +
    (maxAge !== undefined ? '; max-age=' + maxAge : '') +
    '; path=' + path +
    (secure ? '; secure' : '') +
    '; samesite=lax'
}

setCookie('username', 'John Doe', { maxAge: 60 * 60 * 24 })   // dura 1 día
```

* Leer una cookie

```javascript
function getCookie(name) {
  const cookie = document.cookie
    .split('; ')
    .find((c) => c.startsWith(name + '='))
  return cookie ? decodeURIComponent(cookie.substring(name.length + 1)) : null
}
```

Fijaos en que no basta con buscar `name + '='` en toda la cadena con `indexOf`: si buscamos la cookie `name` encontraríamos también `username=...`.

* Borrar una cookie (se pone con duración 0 y con el mismo _path_ con el que se creó)

```javascript
function delCookie(name, path = '/') {
  document.cookie = name + '=; max-age=0; path=' + path
}
```

Podéis ver en [este vídeo](https://www.youtube.com/watch?v=k7pteU48rpc&list=PLI7nHlOIIPOJtTDs1HVJABswW-xJcA7_o&index=62) un ejemplo de cómo trabajar con cookies, aunque como ya hemos dicho lo recomendable es trabajar con _Storage_.

## Geolocation API
Esta API permite a la aplicación web acceder a la localización del usuario si éste da su permiso. Los navegadores **sólo permiten usarla en páginas seguras** (https o `localhost`).

Podemos acceder a esta API mediante el objeto **geolocation** de _navigator_. Para saber si nuestro navegador soporta o no la API podemos hacer:

```javascript
if ('geolocation' in navigator)   // devuelve true si está soportado
```

Para obtener la posición este objeto proporciona el método **navigator.geolocation.getCurrentPosition()** que hace una petición **asíncrona**. Cuando se reciba la posición se ejecutará la función _callback_ que pasemos como parámetro y que recibirá las coordenadas de la localización. Podemos pasar otra como segundo parámetro que se ejecutará si se produce algún error y que recibirá un objeto con la propiedad _code_ que indica el error producido. Ej.:

```javascript
navigator.geolocation.getCurrentPosition(
  (position) => {
    pintaPosicion(position.coords.latitude, position.coords.longitude)
  },
  (error) => {
    let msg
    switch (error.code) {
      case error.PERMISSION_DENIED: // El usuario no autoriza al navegador a acceder a la localización
        msg = 'El usuario ha denegado la petición de geolocalización'
        break
      case error.POSITION_UNAVAILABLE: // No se puede obtener la localización
        msg = 'La información de localización no está disponible'
        break
      case error.TIMEOUT: // Ha expirado el tiempo para obtener la localización
        msg = 'Ha expirado el tiempo para obtener la localización'
        break
      default:
        msg = 'Se ha producido un error desconocido'
    }
    muestraError(msg)
  }
)
```

Este método usa _callbacks_ y no devuelve una promesa, así que no podemos usar `await` directamente. Si queremos hacerlo, podemos "envolverlo" en una promesa:

```javascript
function getPosition(options) {
  return new Promise((resolve, reject) => {
    navigator.geolocation.getCurrentPosition(resolve, reject, options)
  })
}

try {
  const position = await getPosition()
  pintaPosicion(position.coords.latitude, position.coords.longitude)
} catch (error) {
  muestraError(error.message)
}
```

Si queremos ir obteniendo continuamente la posición podemos usar el método **.watchPosition()** que tiene los mismos parámetros y funciona igual pero se ejecuta repetidamente cada vez que cambia la posición. Este método devuelve un identificador para que lo podamos detener cuando queramos con **.clearWatch(ident)**. Ej.:

```javascript
const watchIdent = navigator.geolocation.watchPosition(
  (position) => pintaPosicion(position.coords.latitude, position.coords.longitude),
  (error) => muestraError(error.message)
)
...
// Cuando queremos dejar de obtener la posición haremos
navigator.geolocation.clearWatch(watchIdent)
```

Las principales propiedades del objeto de localización (algunas sólo estarán disponibles cuando usemos un GPS, si no valdrán `null`) son:
- coords.latitude: latitud
- coords.longitude: longitud
- coords.accuracy: precisión (en metros)
- coords.altitude: altitud (en metros, sobre el nivel del mar)
- coords.altitudeAccuracy: precisión de la altitud
- coords.heading: orientación (en grados)
- coords.speed: velocidad (en metros/segundo)
- timestamp: momento en que se obtuvo la posición (en milisegundos desde 1970, como `Date.now()`)

Podemos pasarle como tercer parámetro a `getCurrentPosition` o `watchPosition` un objeto con una o más de estas propiedades:
- enableHighAccuracy: true/false que indica si el dispositivo debe usar todo lo posible para obtener la posición con mayor precisión (por defecto `false` porque consume más batería y tiempo)
- timeout: milisegundos a esperar para obtener la posición antes de lanzar un error (por defecto `Infinity`, espera indefinidamente)
- maximumAge: milisegundos que puede tener como máximo una posición guardada en caché para devolverla en vez de pedir una nueva (por defecto `0`, siempre pide una nueva)

Podemos obtener más información de esta API en [MDN web docs](https://developer.mozilla.org/es/docs/Web/API/Geolocation_API).

## Mapas con Leaflet y OpenStreetMap
[Leaflet](https://leafletjs.com/) es una librería de código abierto para mostrar mapas interactivos. No dibuja los mapas: los pide a un servidor de **teselas** (_tiles_), que son imágenes cuadradas del mapa para cada zona y nivel de zoom. Lo más habitual es usar las de [OpenStreetMap](https://www.openstreetmap.org/), un mapa libre hecho por voluntarios. Ninguno de los dos necesita clave ni registro.

Lo más sencillo es cargar la librería desde un CDN. Necesitamos su CSS (si no, el mapa se ve descolocado) y su JS:
```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/leaflet@1.9.4/dist/leaflet.css"
  integrity="sha256-p4NxAoJBhIIN+hmNHrzRCf9tD/miZyoHS5obTRR9BMY=" crossorigin="anonymous">
<script src="https://cdn.jsdelivr.net/npm/leaflet@1.9.4/dist/leaflet.js"
  integrity="sha256-20nQCchB9co0qIjJZRGuk2/Z9VM+kNiyxNV1lvTlZBo=" crossorigin="anonymous"></script>
```
(el atributo _integrity_ hace que el navegador compruebe que el fichero descargado es exactamente el esperado y no ha sido modificado)

La librería crea el objeto global **`L`**. Para mostrar un mapa necesitamos un `div` **con altura** en el CSS (si no, no se verá nada) y hacer 3 cosas:
1. Crear el mapa con **`L.map(idDelDiv)`** e indicarle el centro y el zoom con **`.setView([latitud, longitud], zoom)`**. El zoom va de 0 (el mundo entero) a 19 (calles)
2. Añadirle una capa de teselas con **`L.tileLayer(url, opciones)`**. En la URL, `{z}` es el zoom y `{x}` e `{y}` la posición de la tesela. Es **obligatorio** mostrar la atribución a OpenStreetMap
3. Añadir los marcadores que queramos con **`L.marker([latitud, longitud])`**. Con `.bindPopup(texto)` le asociamos un mensaje que se muestra al pulsar sobre el marcador

```html
<div id="map"></div>
```
```css
#map {
  height: 400px;
}
```
```javascript
const batoi = [38.6909085, -0.4963]

const map = L.map('map').setView(batoi, 15)

L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', {
  maxZoom: 19,
  attribution: '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a>',
}).addTo(map)

L.marker(batoi).addTo(map).bindPopup('CIP FP Batoi').openPopup()
```

Fijaos en que en Leaflet las coordenadas son un array `[latitud, longitud]`, mientras que en Google Maps son un objeto `{ lat, lng }`.

El mapa también produce eventos. Por ejemplo, para poner un marcador donde el usuario pulse:
```javascript
map.on('click', (event) => {
  const { lat, lng } = event.latlng
  L.marker([lat, lng]).addTo(map).bindPopup(`${lat.toFixed(5)}, ${lng.toFixed(5)}`)
})
```

Con los marcadores podemos usar, entre otros, `marker.setLatLng([lat, lng])` para moverlo y `marker.remove()` para quitarlo del mapa. También podemos dibujar líneas (`L.polyline`), círculos (`L.circle`) o polígonos (`L.polygon`). Tenéis todos los métodos en la [documentación de Leaflet](https://leafletjs.com/reference.html).

Las teselas de OpenStreetMap son gratuitas pero tienen una [política de uso](https://operations.osmfoundation.org/policies/tiles/): hay que mostrar la atribución y no se pueden descargar de forma masiva. Para una práctica no hay ningún problema, pero si una aplicación va a tener mucho tráfico hay que usar otro proveedor de teselas.

> NOTA: la versión estable de Leaflet es la 1.9.4, que es la que usamos aquí. La versión 2.0 está en beta y cambia la forma de crear los objetos: por ejemplo, `new LeafletMap('map')` en vez de `L.map('map')`. Si encontráis ejemplos, o la IA os genera código, con esa sintaxis, es de la versión 2.0 y no funcionará con la 1.9.4.

### Leaflet en un proyecto de Vite
En un proyecto de Vite instalamos la librería con `npm install leaflet` y la importamos junto con su CSS:
```javascript
import L from 'leaflet'
import 'leaflet/dist/leaflet.css'
```

Pero cuidado: **el icono por defecto de los marcadores se ve en desarrollo (`npm run dev`) pero aparece roto al hacer `npm run build`**, porque Leaflet intenta averiguar la ruta de las imágenes a partir de su CSS y Vite la cambia al empaquetarlo. Para solucionarlo importamos nosotros las imágenes y le decimos a Leaflet que use ese icono para todos los marcadores:
```javascript
import iconUrl from 'leaflet/dist/images/marker-icon.png'
import iconRetinaUrl from 'leaflet/dist/images/marker-icon-2x.png'
import shadowUrl from 'leaflet/dist/images/marker-shadow.png'

L.Marker.prototype.options.icon = L.icon({
  iconUrl,
  iconRetinaUrl,
  shadowUrl,
  iconSize: [25, 41],
  iconAnchor: [12, 41],
  popupAnchor: [1, -34],
  shadowSize: [41, 41],
})
```
Es un buen ejemplo de por qué hay que probar también la versión de producción y no sólo la de desarrollo.

### Mapa con nuestra posición
Combinando lo anterior con la API de geolocalización (y la función `getPosition` que hemos visto antes) podemos centrar el mapa en la posición del usuario. Mientras tanto mostramos una posición por defecto, por si tarda o no da permiso:
```javascript
const map = L.map('map').setView([38.6909085, -0.4963], 13)
L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', {
  maxZoom: 19,
  attribution: '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a>',
}).addTo(map)

try {
  const position = await getPosition({ timeout: 10000 })
  const { latitude, longitude, accuracy } = position.coords
  map.setView([latitude, longitude], 16)
  L.marker([latitude, longitude]).addTo(map).bindPopup('Estás aquí').openPopup()
  L.circle([latitude, longitude], { radius: accuracy }).addTo(map)   // zona de precisión
} catch (error) {
  muestraError(error.message)
}
```

> EJERCICIO: haz una página que muestre un mapa centrado en tu posición. Cada vez que el usuario pulse sobre el mapa se añadirá un marcador y se guardará en el localStorage, de forma que al recargar la página vuelvan a aparecer todos. Al pulsar sobre un marcador se mostrará un popup con un botón para borrarlo.

## Google Maps API
Para poder utilizar la API **es obligatorio tener una API KEY** de Google. Si cargamos la librería sin ella, el mapa aparece oscurecido con la marca de agua _"for development purposes only"_ y en la consola veremos el error `MissingKeyMapError`. Hay 2 formas de conseguirla:
* Una [**Maps Demo Key**](https://developers.google.com/maps/demo-key): gratuita y sin dar datos de facturación. Sirve para pintar mapas, poner marcadores y gestionar sus eventos, que es lo que haremos aquí. Tiene un límite de uso diario (si se alcanza deja de funcionar hasta el día siguiente, sin coste) y sólo es para pruebas, no para producción. **Hay que pedirla con una cuenta personal de Google (@gmail.com)**: las cuentas de Google Workspace, como las del centro, no sirven
* Una [API key normal](https://developers.google.com/maps/documentation/javascript/get-api-key): hay que crear un proyecto en Google Cloud con una cuenta de facturación (hay que dar una tarjeta). Es la que se usa en una aplicación real

La clave se ve en el código de la página, así que conviene restringirla para que sólo funcione desde nuestro dominio.

> Si no queréis o no podéis crear la cuenta, usad [Leaflet con OpenStreetMap](#mapas-con-leaflet-y-openstreetmap), que no necesita clave.

Una vez hecho, para incluir un mapa en nuestra web debemos cargar la librería. Para ello incluiremos en nuestro HTML el script:

```html
<script async
  src="https://maps.googleapis.com/maps/api/js?key=ESCRIBE_AQUI_TU_API_KEY&loading=async&callback=initMap">
</script>
```
(el parámetro _callback_ indica la función que se llamará cuando la librería esté cargada. Debe ser una función global: si nuestro código es un módulo, como en un proyecto de Vite, tendremos que hacer `window.initMap = initMap`)

Ahora incluir un mapa es tan sencillo como cargar las librerías que necesitemos con `google.maps.importLibrary()` y crear un nuevo objeto de tipo _Map_ que recibe el elemento DOM donde se pintará (un div normalmente) y un objeto con los parámetros del mapa (como mínimo su centro y el zoom).

Para añadir un marcador creamos una instancia de _AdvancedMarkerElement_ a la que le pasamos al menos la posición y el mapa en que se creará. Estos marcadores necesitan que el mapa tenga un _mapId_ (para pruebas sirve `'DEMO_MAP_ID'`). La antigua clase _google.maps.Marker_ está obsoleta y no hay que usarla:

```javascript
async function initMap() {
  const [{ Map }, { AdvancedMarkerElement }] = await Promise.all([
    google.maps.importLibrary('maps'),
    google.maps.importLibrary('marker'),
  ])
  const batoi = { lat: 38.6909085, lng: -0.4963 }

  const map = new Map(document.getElementById('map'), {
    center: batoi,
    zoom: 12,
    mapId: 'DEMO_MAP_ID',
  })

  new AdvancedMarkerElement({
    position: batoi,
    map: map,
    title: 'CIP FP Batoi',
  })
}
```

El `div` del mapa debe tener una altura en el CSS, si no el mapa no se verá.

Podemos obtener más información de esta API en [Google Maps Platform](https://developers.google.com/maps/documentation/javascript/overview).
