# `forward({from, to})`

Sends data from one entity to another

```ts
function forward({from, to}: {
  from: Event<any> | Store<any>,
  to: Event<any> | Store<any> | Effect<any, any, any>,
})
```

#### Examples

```js
import {forward, createEvent, createStore} from 'effector'
const event = createEvent()
const store = createStore('proxy')

forward({
  from: event,
  to: store,
})

event(1)
event(1)

// output: 1
store.watch(console.log)
```