# `Effect<Params, Done, Fail>`

```typescript
class Future<Params, Done, Fail> extends Promise<Done> {
  args: Params;
  anyway(): Promise<void>;
  cache(): Done | void;
}

class Effect<Params, Done, Fail = Error> {
  (payload: Params): Future<Params, Done, Fail>;
  done: Event<{params: Params, result: Done}>;
  fail: Event<{params: Params, error: Fail}>;
  use: {
    (asyncFunction: (params: Params) => Promise<Done> | Done): this,
    getCurrent(): (params: Params) => Promise<Done>,
  };
  watch(watcher: (payload: Params) => any): Subscription;
  prepend<Before>(fn: (_: Before) => Params): Event<Before>;
}
```

### Effect Methods

- [`watch(watcher)`](#watch)
- [`prepend(fn)`](#prepend)
- [`use(fn)`](#use)

### Effect Properties

- [`done`](#done)
- [`fail`](#fail)

## Effect Methods

### <a id='watch'></a>[`watch(watcher)`](#watch)

#### Returns

(Subscription): Unsubscribe function

<hr>

### <a id='prepend'></a>[`prepend(fn)`](#prepend)

#### Returns

(Event): New event

<hr>