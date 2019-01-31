# `createApi(store, api)`

`createApi` is short-hand for creating events attached to store

```ts
function createApi<
  S,
  Api extends {[name: string]: (store: S, e: any) => S}
>(
  store: Store<S>,
  api: Api,
): {
  [K in keyof Api]: Api[K] extends (store: S, e: infer E) => S ? Event<E> : any
}
```

#### Examples

```js
// Create store
const form = createStore({firstName: '', lastName: ''}) // <-- Default state

// Attach events to store and create them
const {updateFirstName, updateLastName} = createApi(form, {
  updateFirstName(state, firstName) {
    return {...state, firstName}
  },
  updateLastName(state, lastName) {
    return {...state, lastName}
  }
})

updateFirstName('john')
updateLastName('doe')
```