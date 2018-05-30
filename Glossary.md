# Glossary

This is a glossary of the core terms in Effector, along with their type signatures. The types are documented using [Flow notation](http://flowtype.org/docs/quick-reference.html).

## Store

## Event

## Effect

## Domain

```js
declare export class Domain {
 event<Payload>(name?: string): Event<Payload>;
 effect<Params, Done, Fail>(name?: string): Effect<Params, Done, Fail>;
 store<State>(defaultState: State): Store<State>;
 domain(name?: string): Domain;
}
```

- [`event(name)`]() is the function that creates Event described above.
- [`effect(name)`]() is the function that creates Effect described above.
- [`store(defaultState)`]() is the function that creates Store described above.
- [`domain(name)`]() creates nested domain.

## Reducer