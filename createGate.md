# `createGate(name?)`

```typescript
function createGate<Props>(name?: string): Gate<Props>
```

```typescript
class Gate<Props = {}> extends React.Component<Props, any> {
 isOpen: boolean,
 isTerminated: boolean,
 open: Event<void>,
 close: Event<void>,
 status: Store<boolean>,
 destructor: Event<void>,
 current: Props,
 state: Store<Props>,
 childGate<Next>(childName?: string): Gate<Next>,
}
```