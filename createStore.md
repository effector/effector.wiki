# `createStore(defaultState)`

```ts
function createStore<State>(defaultState: State): Store<State>
```

#### Examples

```js
const addTodo = createEvent()
const clearTodos = createEvent()
const todos = createStore([])

todos
  .on(addTodo, (state, todo) => [...state, todo])
  .reset(clearTodos)

const selectedTodos = todos.map(todos => todos.filter(todo => !!todo.selected))

todos.watch(state => console.log(state))
```