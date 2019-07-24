# `createGate(name?)`

Creates a [Gate](https://github.com/zerobias/effector/wiki/Gate).

See [documentation](https://effector.now.sh/en/api/effector-react/createGate).

```typescript
function createGate<Props>(name?: string): Gate<Props>
```

#### Example

```javascript
const Gate = createGate('gate with props')
const App = () => (
  <section>
    <Gate foo="bar" />
  </section>,
)
ReactDOM.render(<App />, document.getElementById('app'))

Gate.state.getState()
// {foo: 'bar'}
Gate.current
// {foo: 'bar'}
```