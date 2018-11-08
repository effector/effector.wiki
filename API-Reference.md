# API Reference

## effector

### Top-Level Exports 

- `combine(...stores, f)`
- [`createDomain(name?)`](https://github.com/zerobias/effector/wiki/Glossary#domain)
- [`createEvent(name?)`](https://github.com/zerobias/effector/wiki/Glossary#event)
- [`createEffect(name?)`](https://github.com/zerobias/effector/wiki/Glossary#effect)
- [`createStore(defaultState)`](https://github.com/zerobias/effector/wiki/Glossary#store))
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