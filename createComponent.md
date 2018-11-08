# `createComponent(store, render)`

```typescript
function createComponent<Props, State>(
 store: Store<State>,
 renderProp: (props: Props, state: State) => React.Node,
): React.ComponentType<Props>
```