# `Event<Payload>`

_Event_ is an intention to change state.

```typescript
class Event<Payload> {
  (payload: Payload): Payload;
  watch(watcher: (payload: Payload) => any): Subscription;
  map<T>(fn: (_: Payload) => T): Event<T>;
  filter<T>(fn: (_: Payload) => T | void): Event<T>;
  prepend<Before>(fn: (_: Before) => Payload): Event<Before>;
}
```

### Event Methods

- [`watch(watcher)`](#watch)
- [`map(fn)`](#map)
- [`filter(fn)`](#filter)
- [`prepend(fn)`](#prepend)

## Event Methods

### <a id='watch'></a>[`watch(watcher)`](#watch)

#### Returns

(Subscription): Unsubscribe function

<hr>

### <a id='map'></a>[`map(fn)`](#map)

#### Returns

(Event): New event

<hr>

### <a id='filter'></a>[`filter(fn)`](#filter)

#### Returns

(Event): New event

<hr>

### <a id='prepend'></a>[`prepend(fn)`](#prepend)

#### Returns

(Event): New event

<hr>