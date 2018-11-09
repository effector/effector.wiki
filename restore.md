# `restore`

Creates a [store](https://github.com/zerobias/effector/wiki/Glossary#store) from [event](https://github.com/zerobias/effector/wiki/Glossary#event), [effect](https://github.com/zerobias/effector/wiki/Glossary#effect) or object

```typescript
function restore<Done>(event: Effect<any, Done, any>, defaultState: Done): Store<Done>
function restore<E>(event: Event<E>, defaultState: E): Store<E>
function restore<State>(obj: State): {[K in State]: Store<State[K]>>}
```

#### Examples

```js
const obj = restore({
  foo: 'foo',
  bar: 0,
})

obj.foo.getState()
// 'foo'
obj.bar.getState()
// 0
```

```js
const event = createEvent('event')
const store = restoreEvent(event, 'default')

store.getState()
// 'default'

event('foo')

store.getState()
// 'foo'
```