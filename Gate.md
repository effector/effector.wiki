# `Gate<Props>`

_Gate_ is a hook to React rendering.

It allows you to send props back to effector context (store).
To create it use [`createGate`](https://github.com/zerobias/effector/wiki/createGate) function.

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