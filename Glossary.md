# Glossary

This is a glossary of the core terms in Effector, along with their type signatures. The types are documented using [Flow notation](http://flowtype.org/docs/quick-reference.html).

## Store

## Event

```js
declare export class Event<E> {
 (payload: E): E;
 watch(watcher: (payload: E) => any): Subscription;
 map<T>(fn: (_: E) => T): Event<T>;
 filter<T>(fn: (_: E) => T | void): Event<T>;
 prepend<Before>(fn: (_: Before) => E): Event<Before>;
 subscribe(subscriber: Subscriber<E>): Subscription;
 to<T>(store: Store<T>, reducer: (state: T, payload: E) => T): Subscription;
 to(store: Store<E>, _: void): Subscription;
 getType(): string;
 epic<T>(fn: (_: Stream<E>) => Stream<T>): Event<T>;
}
```

### Creator

```js
declare export function createEvent<E>(eventName?: string): Event<E>
```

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