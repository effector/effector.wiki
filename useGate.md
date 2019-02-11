# `useGate(GateComponent, props)`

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