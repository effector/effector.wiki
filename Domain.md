# `Domain`

*Domain* is a namespace for your events, stores and effects.

Domain can subscribe to event, effect, store or nested domain creation with `onCreateEvent`, `onCreateStore`, `onCreateEffect`, `onCreateDomain` methods.

It is useful for logging or other side effects.

```typescript
class Domain {
  onCreateEvent(hook: (newEvent: Event<unknown>) => any): Subscription;
  onCreateEffect(
    hook: (newEffect: Effect<unknown, unknown, unknown>) => any,
  ): Subscription;
  onCreateStore(hook: (newStore: Store<unknown>) => any): Subscription;
  onCreateDomain(hook: (newDomain: Domain) => any): Subscription;
  event<Payload>(name?: string): Event<Payload>;
  effect<Params, Done, Fail>(name?: string): Effect<Params, Done, Fail>;
  store<State>(defaultState: State): Store<State>;
  domain(name?: string): Domain;
}
```

### Domain Methods

- [`onCreateEvent(hook)`](#onCreateEvent)
- [`onCreateEffect(hook)`](#onCreateEffect)
- [`onCreateStore(hook)`](#onCreateStore)
- [`onCreateDomain(hook)`](#onCreateDomain)
- [`event(name?)`](#event)
- [`effect(name?)`](#effect)
- [`store(defaultState)`](#store)
- [`domain(name?)`](#domain)

## Domain Methods

### <a id='onCreateEvent'></a>[`onCreateEvent(hook)`](#onCreateEvent)

#### Returns

(Subscription): Unsubscribe function

<hr>

### <a id='onCreateEffect'></a>[`onCreateEffect(hook)`](#onCreateEffect)

#### Returns

(Subscription): Unsubscribe function

<hr>

### <a id='onCreateStore'></a>[`onCreateStore(hook)`](#onCreateStore)

#### Returns

(Subscription): Unsubscribe function

<hr>

### <a id='onCreateDomain'></a>[`onCreateDomain(hook)`](#onCreateDomain)

#### Returns

(Subscription): Unsubscribe function

<hr>