# Glossary

This is a glossary of the core terms in Effector, along with their type signatures. The types are documented using [Flow notation](http://flowtype.org/docs/quick-reference.html).

## Event

```js
function createEvent<E>(eventName?: string): Event<E>;
```

- [`createEvent(eventName)`]() creates event in root domain

```js
type Event<E> = {
 (payload: E): E;
 watch(watcher: (payload: E) => any): Subscription;
 filter<T>(fn: (_: E) => T | void): Event<T>;
 prepend<Before>(fn: (_: Before) => E): Event<Before>;
 subscribe(subscriber: Subscriber<E>): Subscription;
 to<T>(store: Store<T>, reducer: (state: T, payload: E) => T): Subscription;
 to(store: Store<E>): Subscription;
 getType(): string;
}
```

- [`(payload)`]() calls `Event` with payload
- [`watch(watcher)`]() listens to this event and calls [`watcher`](#watcher)
- [`filter(fn)`]()
- [`prepend(fn)`]()
- [`subscribe(subscriber)`]()
- [`to(store, reducer)`]()
- [`to(store)`]()
- [`getType()`]()

## Effect

```js
function createEffect<Params, Done, Fail>(
 effectName?: string,
): Effect<Params, Done, Fail>;
```

- [`createEffect(effectName)`]() creates effect in root domain

```js
type Effect<Params, Done, Fail = Error> = {
 (
  payload: Params,
 ): {
  done(): Promise<{params: Params, result: Done}>,
  fail(): Promise<{params: Params, error: Fail}>,
  promise(): Promise<Done>,
 };
 done: Event<{params: Params, result: Done}>;
 fail: Event<{params: Params, error: Fail}>;
 use: {
  (asyncFunction: (params: Params) => Promise<Done>): void,
  getCurrent(): (params: Params) => Promise<Done>,
 };
 watch(watcher: (payload: Params) => any): Subscription;
 prepend<Before>(fn: (_: Before) => Params): Event<Before>;
 subscribe(subscriber: Subscriber<Params>): Subscription;
 to<T>(
  store: Store<T>,
  reducer: (state: T, payload: Params) => T
 ): Subscription;
 to(store: Store<Params>): Subscription;
 getType(): string;
}
```

- [`(payload)`]() calls `Effect` with payload
  - [`done()`]() returns promise with `done` event (doesn't resolve if effect have `fail` state)
  - [`fail()`]() returns promise with `fail` event (doesn't resolve if effect have `done` state)
  - [`promise()`]() returns promise with both `done` (as resolved promise) and `fail` (as rejected promise) events
- [`use(asyncFunction)`]()
- [`watch(watcher)`]() listens to this effect and calls [`watcher`](#watcher)
- [`prepend(fn)`]()
- [`subscribe(subscriber)`]()
- [`to(store, reducer)`]()
- [`to(store)`]()
- [`getType()`]()

## Store

```js
function createStore<State>(defaultState: State): Store<State>;

function createStoreObject<
 State: {[key: string]: Store<any> | any},
>(
 obj: State,
): Store<
 $ObjMap<
  State,
  <S>(field: Store<S> | S) => S,
 >,
>
```

- [`createStore(defaultStore)`]() creates new store
- [`createStoreObject(obj)`]() combines multiple stores into one

```js
type Store<State> = {
 reset(event: Event<any> | Effect<any, any, any>): this;
 getState(): State;
 withProps<Props, R>(
  fn: (state: State, props: Props) => R,
 ): (props: Props) => R;
 map<T>(fn: (_: State) => T): Store<T>;
 on<E>(
  event: Event<E> | Effect<E, any, any>,
  handler: (state: State, payload: E) => State | void,
 ): this;
 watch<E>(
  watcher: (state: State, payload: E, type: string) => any,
  _: void,
 ): Subscription;
 watch<E>(
  event: Event<E> | Effect<E, any, any>,
  watcher: (state: State, payload: E, type: string) => any,
 ): Subscription;
 thru<U>(fn: (store: Store<State>) => U): U;
 displayName?: string;
}
```

- [`reset(event)`]()
- [`getState()`]()
- [`withProps(fn)`]()
- [`map(fn)`]()
- [`on(event, handler)`]()
- [`watch(event, watcher)`]()
- [`thru(fn)`]()
- [`displayName`]()

## Domain

```js
function createDomain(domainName?: string): Domain;
```

- [`createDomain(domainName)`]() creates new domain

```js
type Domain = {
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

```js
type StoreReducer<State, E> = (state: S, payload: E) => State | void
type EventOrEffectReducer<T, E> = (state: T, payload: E) => T
```

## Watcher

```js
type EventOrEffectWatcher<Params> = (payload: Params) => any
type StoreWatcher<State, E> = (state: State, payload: E, type: string) => any
```

## Subscription

```js
type Subscription = {
 (): void,
 unsubscribe(): void,
}
```