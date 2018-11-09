# `Gate<Props>`

_Gate_ is a hook to React rendering.

It allows you to send props back to effector context (store).<br>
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

### Gate Methods

- [`childGate(childName?)`](#childGate)

### Gate Properties

- [`isOpen`](#isOpen)
- [`isTerminated`](#isTerminated)
- [`open`](#open)
- [`close`](#close)
- [`status`](#status)
- [`destructor`](#destructor)
- [`current`](#current)
- [`state`](#state)

## Gate Methods

### <a id='childGate'></a>[`childGate(childName?)`](#childGate)

Returns child gate which won't render if parent gate is closed

#### Returns

(`Gate<Next>`): Child gate

<hr>

## Gate Properties

### <a id='isOpen'></a>[`isOpen`](#isOpen)

<hr>