# `createComponent(store, render)`

Creates store-based React component.

See [documentation](https://effector.now.sh/en/api/effector-react/createComponent).

```typescript
function createComponent<Props, State>(
 store: Store<State>,
 renderProp: (props: Props, state: State) => React.Node,
): React.ComponentType<Props>
```

#### Example

```javascript
import {createStore, createEvent} from 'effector'
import {createComponent} from 'effector-react'

const counter = createStore(0)
const incr = createEvent('increment')

counter.on(incr, (n) => n + 1)

const MyCounter = createComponent(counter, (props, state) => (
  <div>
    Counter: {state}
    <button onClick={incr}>increment</button>
  </div>
))
```