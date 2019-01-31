# `combine(...stores, f)`

Create a new store that emits the set of latest store values from all input stores

```typescript
function combine<State, A, B, ...>(
  a: Store<A>, 
  b: Store<B>, 
  ..., 
  f: (a: A, b: B, ...) => State
): Store<State>
```

#### Examples

```javascript
const balance = createStore(0)
const username = createStore('zerobias')

const greeting = combine(balance, username, (balance, username) => {
  return `Hello, ${username}. Your balance is ${balance}`
})

greeting.watch(data => console.log(data)) // Hello, zerobias. Your balance is 0
```

