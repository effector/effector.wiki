# `restore`

Creates a [store](https://github.com/zerobias/effector/wiki/Glossary#store) from [event](https://github.com/zerobias/effector/wiki/Glossary#event), [effect](https://github.com/zerobias/effector/wiki/Glossary#effect) or object

```typescript
export function restore<Done>(event: Effect<any, Done, any>, defaultState: Done): Store<Done>
export function restore<E>(event: Event<E>, defaultState: E): Store<E>
export function restore<State>(obj: State): {[K in State]: Store<State[K]>>}
```