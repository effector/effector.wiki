# `useGate(GateComponent, props)`

See [documentation](https://effector.now.sh/en/api/effector-react/useGate).

```ts
function useGate<Props>(GateComponent: Gate<Props>, props: Props): void
```

#### Examples

```js
import {createGate, useGate} from 'effector-react'

const Page = createGate('page')
Page.state.watch(({match}) => {
  console.log(match)
})
const Home = props => {
  useGate(Page, props)
  return <section>Home</section>
}
<Route component={Home} />
```