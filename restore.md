# `restore`

Creates a [store](https://github.com/zerobias/effector/wiki/Glossary#store) from [event](https://github.com/zerobias/effector/wiki/Glossary#event), [effect](https://github.com/zerobias/effector/wiki/Glossary#effect) or object

```typescript
function restore<Done>(event: Effect<any, Done, any>, defaultState: Done): Store<Done>
function restore<E>(event: Event<E>, defaultState: E): Store<E>
function restore<State>(obj: State): {[K in State]: Store<State[K]>>}
```

#### Example

```js
const shape = restore({
  foo: 'foo',
  bar: 0,
})

shape.foo.getState()
// 'foo'
shape.bar.getState()
// 0
```