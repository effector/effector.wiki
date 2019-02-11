# `forward({from, to})`

```ts
function forward({from, to}: {
  from: Event<any> | Store<any>,
  to: Event<any> | Store<any> | Effect<any, any, any>,
})
```

```js
import {forward} from 'effector'
const unsubscribe = forward({
  from: Event | Store,
  to: Event | Store | Effect,
})
```