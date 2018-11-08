# API Reference

## effector

### Top-Level Exports 

- `combine(...stores, f)`
- [`createDomain(name?)`](https://github.com/zerobias/effector/wiki/Glossary#domain)
- [`createEvent(name?)`](https://github.com/zerobias/effector/wiki/Glossary#event)
- [`createEffect(name?)`](https://github.com/zerobias/effector/wiki/Glossary#effect)
- [`createStore(defaultState)`](https://github.com/zerobias/effector/wiki/Glossary#store)
- `createStoreObject({storeA, storeB})`
- `createApi(store, api)`
- [`restore(event, defaultState)`](https://github.com/zerobias/effector/wiki/restore)
- [`restore(effect, defaultState)`](https://github.com/zerobias/effector/wiki/restore)
- [`restore(obj)`](https://github.com/zerobias/effector/wiki/restore)

## effector-react

### Top-Level Exports

- [`createStoreConsumer(store)`](https://github.com/zerobias/effector/wiki/createStoreConsumer)
- [`createComponent(store, render)`](https://github.com/zerobias/effector/wiki/createComponent)
- [`createGate(name?)`](https://github.com/zerobias/effector/wiki/createGate)

### Gate API

- [`Gate<Props>`](https://github.com/zerobias/effector/wiki/Gate)