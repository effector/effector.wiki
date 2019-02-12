# `Store<State>`

*Store* is an object that holds the state tree.
There can be multiple stores.

```typescript
class Store<State> {
  reset(trigger: Event<any> | Effect<any, any, any> | Store<any>): this;
  getState(): State;
  map<T>(fn: (_: State) => T): Store<T>;
  on<E>(
    trigger: Event<E> | Effect<E, any, any> | Store<E>,
    handler: (state: State, payload: E) => State | void,
  ): this;
  off(trigger: Event<any> | Effect<any, any, any> | Store<any>): void;
  watch<E>(
    watcher: (state: State, payload: E, type: string) => any,
  ): Subscription;
  watch<E>(
    trigger: Event<E> | Effect<E, any, any> | Store<E>,
    watcher: (state: State, payload: E, type: string) => any,
  ): Subscription;
  thru<U>(fn: (store: Store<State>) => U): U;
  shortName: string;
  defaultState: State;
}
```

### Store Methods

- [`reset(trigger)`](#reset)
- [`getState()`](#getState)
- [`map(fn)`](#map)
- [`on(trigger, handler)`](#on)
- [`off(trigger)`](#off)
- [`watch(trigger, watcher) | watch(watcher)`](#watch)
- [`thru(fn)`](#thru)

### Store Properties

- [`shortName`](#shortName)
- [`defaultState`](#defaultState)

## Store Methods

### <a id='reset'></a>[`reset(eventOrStore)`](#reset)

Resets store state when event occurs

#### Returns

(Store): Current store

<hr>

### <a id='getState'></a>[`getState()`](#getState)

Returns current state of store

#### Returns

(State): Current state of store

<hr>

### <a id='map'></a>[`map(fn)`](#map)

#### Returns

(Store): New store

<hr>

### <a id='on'></a>[`on(trigger, handler)`](#on)

#### Returns

(Store): Current store

<hr>

### <a id='off'></a>[`off(trigger)`](#off)

#### Returns

(Store): Current store

<hr>

### <a id='watch'></a>[`watch(trigger, watcher) | watch(watcher)`](#watch)

#### Returns

(Subscription): Unsubscribe function

<hr>

### <a id='thru'></a>[`thru(fn)`](#thru)

#### Returns

(any)

<hr>