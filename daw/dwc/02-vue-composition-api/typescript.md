# Typescript
- [Typescript](#typescript)
  - [Introducción](#introducción)
  - [Typescript en Vue](#typescript-en-vue)
  - [Tipos de datos](#tipos-de-datos)
  - [Definir variables](#definir-variables)
    - [Crear _custom types_](#crear-custom-types)
    - [interfaces](#interfaces)
    - [Creación automática de interfaces](#creación-automática-de-interfaces)
  - [Tipado de _props_, _emits_, ...](#tipado-de-props-emits-)
  - [Tipos genéricos](#tipos-genéricos)
  - [Clases](#clases)
  - [Decoradores](#decoradores)

## Introducción
Es un lenguaje basado el Javascript al que le ha añadido definiciones de tipos estáticas y alguna característica más.

El hecho de que Javascript permite cambiar dinámicamente el tipo de datos de una variable da lugar a veces a resultados inesperados y dificulta la localización de errores derivados de un uso no adecuado de esto.

Typescript obliga a definir el tipo de datos de una variable e impide cambiarlo (como sucede en la mayoría de lenguajes de programación) lo que nos obliga a escribir un código más consistente. Esto es especialmente importante en proyectos grandes o en los que colaboran muchos programadores.

Podéis ampliar la información en la [documentación de Vue](https://vuejs.org/guide/typescript/overview) y en la [documentación oficial de Typescript](https://www.typescriptlang.org/docs/).

## Typescript en Vue
El soporte de Typescript en Vue 3 es total ya que este framework ha sido totalmente reescrito en este lenguaje. Cuando creamos un nuevo proyecto una de las opciones que podemos marcar es _Typescript_ con lo que ya tendremos todo preparado para utilizar este lenguaje en nuestro proyecto. Veremos que al crearse el proyecto el fichero `main.js` ahora se llama **`main.ts`**. Además se crea un nuevo fichero llamado `tsconfig.json` con configuraciones por defecto para Typescript.

Si queremos añadir Typescript a un proyecto ya existente no hace falta configurar _Vite_, que ya entiende ficheros _.ts_ y componentes con `lang="ts"`. Pero _Vite_ sólo elimina los tipos, no los comprueba, así que para que se comprueben debemos instalar las dependencias `typescript` y `vue-tsc` y añadir los ficheros `tsconfig*.json`. Lo más sencillo es crear un proyecto nuevo con `npm create vue@latest` marcando la opción de _Typescript_ y copiar de él esos ficheros, las dependencias y el script `build` del `package.json` (que ejecuta `vue-tsc` antes de compilar). A partir de ahí podemos ir pasando nuestros ficheros a _.ts_ poco a poco.

Para usar TS en un componente tenemos que indicarlo en la etiqueta `<script>`:
```vue
<script lang="ts">
  // código Typescript
</script>
```

No es necesario que todos los componentes estén en Typescript (o Javascript) sino que cada uno puede ser diferente.

## Tipos de datos
Los tipos de datos que podemos encontrar en Typescript son:
- `string`
- `number`
- `boolean`
- Arrays (`string[]`, `number[]`, ...)
- Tuplas (como un array con un número fijo de elementos, ej. `[string, number]`)
- `enum` (permite asignar nombres _amigables_ a conjuntos de números)
- Funciones
- `object`
- `any` (puede ser de cualquier tipo)
- `void` (se aplica a funciones que no devuelven nada)

Los tipos primitivos se escriben en minúscula (`string`, `number`, `boolean`). `String`, `Number` o `Boolean` en mayúscula son los objetos envoltorio de Javascript y no deben usarse como tipos.

## Definir variables
El tipo de datos de una variable lo indicamos al definirla con el caràcter `:` (dos puntos):
```typescript
let title: string = 'Aprende Typescript'
let numPages: number = 100
let isFree: boolean = true
```

También permite que una variable pueda tener más de un tipo de datos utilizando el operador `|` (OR):
```typescript
let id: boolean | number = false
id = 4567   // válido
```

En los arrays debemos indicar el tipo de datos de los elementos del array:
```typescript
let lenguajes: string[] = ['Typescript', 'Javascript', 'PHP']
let notes: number[] = [3, 4.5, 7, 4, 9]
```

Respecto a los objetos hay que definir el tipo de cada propiedad y a continuación asignarles su valor
```typescript
let student: {
  name: string;
  age: number;
  modules: string[];
} = {
  name: 'Peter Parker',
  age: 20,
  modules: ['DWEC', 'DWES', 'DAW']
}
```

Y en las funciones debemos indicar el tipo de datos de sus parámetros y de la propia función:
```typescript
let getFullName = (firstName: string, lastName: string): string => {
  return firstName + ' ' + lastName
}
```

### Crear _custom types_
Podemos definir nuestros propios tipos de datos. Por ejemplo crearemos un tipo para los valores permitidos para la clase de un botón:
```typescript
type buttonType = 'primary' | 'secondary' | 'success' | 'danger'

let myBtnStyle: buttonType = 'danger'
```

Si le asigno un valor que no es uno de los definidos en su tipo se producirá un error.
 
### interfaces
Una interface es la definición de los tipos de datos de un objeto, para evitar definirlo como hemos visto antes que es demasiado _verbose_. Por tanto es como definir un nuevo tipo de datos.
```typescript
type Module = 'DWEC' | 'DWES' |'DIW' |'DAW' | 'EIE' | 'Inglés'

interface Student {
  name: string;
  age: number;
  modules: Module[];   // o también modules: Array<Module>
}

const student: Student = {
  name: 'Peter Parker',
  age: 20,
  modules: ['DWEC', 'DWES', 'DAW']
}
```

Para centralizar la definición de tipos se suelen incluir todos los tipos e interfaces en un fichero que llamaremos `src/types.ts`, que exportará los tipos y/o interfaces que deban ser utilizados en otros ficheros:
```typescript
type Module = 'DWEC' | 'DWES' |'DIW' |'DAW' | 'EIE' | 'Inglés'

export interface Student {
  name: string;
  age: number;
  modules: Module[];
}
```

A veces definimos un objeto vacío pero que cuando tenga datos será de cierto tipo. Para que Typescript no piense que se trata de un objeto sin propiedades lo definiremos con `as`:
```typescript
let futureStudent = {} as Student
```

Esto nos permitirá hacer cosas como `futureStudent.name = 'Peter Parker'` sin que se produzcan errores de tipo. A esto se llama **_type assertions_**.

La extensión de Visual Studio Code para Vue, **Vue - Official**, nos informa al escribir código si un objeto tiene o no la propiedad que estamos escribiendo. Es muy recomendable instalarla cuando trabajamos con Typescript.

### Creación automática de interfaces
Tenemos utilidades que nos permiten generar automáticamente las interfaces de nuestra aplicación a partir de la documentación de la API o incluso a partir del fichero JSON de los datos. 

Un ejemplo es [Quicktype](https://quicktype.io/typescript) donde pegamos nuestros datos en formato JSON y genera automáticamente las interfaces y _types_ necesarios en _typescript_.

## Tipado de _props_, _emits_, ...

En Vue 3 con Javascript ya podíamos definir el tipo de las _props_ que pasamos a un componente. Con Typescript no es obligatorio hacerlo, pero sí muy recomendable porque así el editor nos avisará si le pasamos al componente una _prop_ que no existe o de un tipo incorrecto.

En un componente con `<script setup lang="ts">` el tipo de las _props_ y de los parámetros de los _emits_ se indica pasándolo como tipo genérico a `defineProps` y `defineEmits`:
```vue
<script setup lang="ts">
import type { Student } from '@/types'

const props = defineProps<{
  title: string
  id?: string | number    // con ? indicamos que no es obligatoria
  student: Student
}>()

const emit = defineEmits<{
  addTodo: [todoTitle: string]    // nombre del evento: [parámetros que se le pasan]
}>()

const onSubmit = () => {
  emit('addTodo', 'new To Do')
}
</script>
```

Si usamos la _Options API_ se hace dentro de `defineComponent`. Por ejemplo:

```typescript
export default defineComponent({
  props: {
    title: {
      type: String,
      required: true
    },
    id: [String, Number],
  }
})
```

Si se quiere aplicar un tipo propio a una variable pasada por _props_ debemos importar el _helper_ **_PropType_**:
```typescript
import { defineComponent, PropType } from 'vue'

export default defineComponent({
  props: {
    student: {
      type: Object as PropType<Student>,
      required: true
    },
    callback: Function as PropType<(id: number) => void>
  },
})
```

También debemos declarar el tipo del parámetro que se pasará en un _emit_:
```typescript
export default defineComponent({
  emits: {
    addTodo(payload: { todoTitle: string }) {
      // perform runtime validation
      return payload.todoTitle.length > 0
    }
  },
  methods: {
    onSubmit() {
      this.$emit('addTodo', {
        todoTitle: 'new To Do'
      })
    }
  }
})
```

En las funciones _computed_ normalmente no es necesario deckarar su tipo ya que este se infiere del valor retornado, aunque puede hacerse para mayor claridad:

```typescript
export default defineComponent({
  computed: {
    fullName(): string {
      return this.student.name + ' ' + this.student.lastName
    }
  }
})
```

También es conveniente indicar el tipo del objeto _event_ de los manejadores de eventos para evitar que sea de tipo _any_:
```typescript
export default defineComponent({
  methods: {
    handleClick(event: Event) { // o MouseEvent, KeyboardEvent, etc.
      console.log(event)
    }
  }
})
```

## Tipos genéricos
A veces nos gustaría que una función pudiera trabajar con distintos tipos de datos. Por ejemplo, una función para añadir un item a una lista podría ser:
```typescript
function addItemToNumberList(item: number, list: number[]): number[] {
    list.push(item)
  
    return list
}

const numberList = addItemToNumberList(123, [])
```

Si queremos  algo similar para listas de cadenas habría que crear otra función pero de tipo _string_. En lugar de eso podemos decir que el tipo de los parámetros y de la función sea genérico:
```typescript
function addItemToList<Type>(item: Type, list: Type[]): Type[] {
    list.push(item)
  
    return list
}

const numberList = addItemToList<number>(123, [])
const stringList = addItemToList<string>('manzanas', [])
```

## Clases
Son muy similares a las de otros lenguajes. Ejemplo:
```typescript
class Student {
    public name: string;    // atributo accesible desde fuera de la clase
    protected age: number;  // accesible desde clases que hereden de Student
    private nia: string;    // accesible sólo desde la clase Student

    constructor(name:string ,age:number, nia:string){
        this.name = name;
        this.age = age;
        this.nia = nia;
    }
    getName(){
       return this.name;
    }

    setName(name:string){
       this.name = name;
    }
    getAge(){
       return this.age;
    }

    setAge(age:number){
       this.age = age;
    }

    getNia(): string {
       return this.nia;
    }
}
```

Los _getters_ y _setters_ también pueden definirse con `get` y `set`. En ese caso el atributo debe tener un nombre diferente al del _getter_ (si no, `this.name` dentro de `get name()` se llamaría a sí mismo infinitamente). Lo habitual es usar un campo privado de Javascript (que empieza por `#`) o un nombre que empiece por `_`:
```typescript
class Student {
    #name: string;

    constructor(name: string) {
        this.#name = name;
    }

    get name(): string {
       return this.#name;
    }

    set name(name: string) {
       this.#name = name;
    }
}

const student = new Student('Peter')
student.name = 'Peter Parker'   // llama al set
console.log(student.name)       // llama al get
```

Sería conveniente definir una interfaz para el objeto Student:
```typescript
interface IStudent {
  name: string;
  age: number;
  nia: string

  greeting: () => void
}

class Student implements IStudent {
    name: string;
    age: number;
    nia: string;

    constructor(name:string ,age:number, nia:string){
        this.name = name;
        this.age = age;
        this.nia = nia;
    }
    ...

    greeting() {
      console.log('Hi ' + this.name)
    }
}
```

La interfaz obliga a las clases que la implementen a definir, al menos, todas las propiedades y todos los métodos de la interfaz.

## Decoradores
Otra utilidad importante de Typescript son los decoradores que permiten "decorar" una clase, un método o un atributo, es decir, personalizarlo para que haga algo ligeramente diferente a lo que hace el genérico. Un decorador es una función que se aplica poniendo su nombre precedido de `@` delante de lo que decora. Por ejemplo, un decorador que muestra por consola cada vez que se llama a un método:
```typescript
function log(method: any, context: ClassMethodDecoratorContext) {
  return function (this: any, ...args: any[]) {
    console.log(`Llamando a ${String(context.name)} con`, args)
    return method.call(this, ...args)
  }
}

class Calculadora {
  @log
  suma(a: number, b: number): number {
    return a + b
  }
}

new Calculadora().suma(2, 3)    // muestra "Llamando a suma con [2, 3]"
```

En Vue con la _Composition API_ no se usan, pero sí son muy utilizados en otros frameworks como _Angular_. Podéis ampliar la información en la [documentación de Typescript](https://www.typescriptlang.org/docs/handbook/decorators.html).
