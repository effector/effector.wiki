# API Reference

## effector

### Top-Level Exports 

- `combine(...stores, f)`
- `createDomain(name?)`
- `createEvent(name?)`
- `createEffect(name?)`
- `createStore(defaultState)`
- `createStoreObject({storeA, storeB})`
- `createApi(store, api)`
- `restore(event, defaultState)`
- `restore(effect, defaultState)`
- `restore(obj)`

## effector-react

### Top-Level Exports

- `createStoreConsumer(store)`
- `createComponent(store, comp: (Props, State) => React.Node)`
- `createGate(name?)`