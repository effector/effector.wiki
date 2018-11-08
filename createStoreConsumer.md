# `createStoreConsumer(store)`

Creates render-prop store consumer.

### Example

```js
import {createStore} from 'effector'
import {createStoreConsumer} from 'effector-react'

const firstName = createStore('Alan')

const FirstName = createStoreConsumer(firstName)

const App = () => (
  <Layout>
    <Header>
      <FirstName>{name => <h1>{name}</h1>}</FirstName>
    </Header>
  </Layout>
)
```