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
const playerPosition = createStore({x: 0, y: 0}) // <-- Default state


// Attach events to store and create them
const api = createApi(playerPosition, {
  moveLeft: ({x, y}, n) => ({x, y: y + n}),
  moveRight: ({x, y}, n) => ({x, y: y - n}),
})

api.moveLeft(10)
api.moveRight(5)
```