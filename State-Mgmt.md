Easy to use, modular state management solution.  Both the successor to and the replacement for VueX.
### Define A Store Module
```js
import { defineStore } from 'pinia'

// useStore could be anything like useUser, useCart
// the first argument is a unique id of the store across your application
export const useStore = defineStore('main', {
  // other options...
})
```
 _Meanwhile in another file..._
### Load an instance of the store
```js
    import { useStore } from './stores/counter'
    const store = useStore()
```
### Preserving Reactivity
In order to extract properties from the store while keeping its reactivity, you need to use `storeToRefs()`
```js 
    import { storeToRefs } from 'pinia'
    const store = useStore()
    const { name, doubleCount } = storeToRefs(store) // `name` and `doubleCount` are reactive refs
    const { increment } = store // the increment action can be just extracted
```

