# API Reference

## effector

### Top-Level Exports 

- [`createDomain(name?)`](https://github.com/zerobias/effector/wiki/createDomain)
- [`createEvent(name?)`](https://github.com/zerobias/effector/wiki/createEvent)
- [`createEffect(name?)`](https://github.com/zerobias/effector/wiki/createEffect)
- [`createStore(defaultState)`](https://github.com/zerobias/effector/wiki/createStore)
- [`combine(...stores, f)`](https://github.com/zerobias/effector/wiki/combine)
- [`createStoreObject({storeA, storeB})`](https://github.com/zerobias/effector/wiki/createStoreObject)
- [`createApi(store, api)`](https://github.com/zerobias/effector/wiki/createApi)
- [`restore(event, defaultState)`](https://github.com/zerobias/effector/wiki/restore)
- [`restore(effect, defaultState)`](https://github.com/zerobias/effector/wiki/restore)
- [`restore(obj)`](https://github.com/zerobias/effector/wiki/restore)
- [`forward({from, to})`](https://github.com/zerobias/effector/wiki/forward)
- [`fromObservable(observable)`](https://github.com/zerobias/effector/wiki/fromObservable)

### Store API

- [`Store<State>`](https://github.com/zerobias/effector/wiki/Store)

### Event API

- [`Event<Payload>`](https://github.com/zerobias/effector/wiki/Event)

### Effect API

- [`Effect<Payload, Done, Fail>`](https://github.com/zerobias/effector/wiki/Effect)

### Domain API

- [`Domain`](https://github.com/zerobias/effector/wiki/Domain)

## effector-react

### Top-Level Exports

- [`createStoreConsumer(store)`](https://github.com/zerobias/effector/wiki/createStoreConsumer)
- [`createComponent(store, render)`](https://github.com/zerobias/effector/wiki/createComponent)
- [`createGate(name?)`](https://github.com/zerobias/effector/wiki/createGate)
- [`useGate(GateComponent, props)`](https://github.com/zerobias/effector/wiki/useGate)
- [`useStore(store)`](https://github.com/zerobias/effector/wiki/useStore)

### Gate API

- [`Gate<Props>`](https://github.com/zerobias/effector/wiki/Gate)