# `createEffect(name?)`

Effect is a container for async function

```ts
function createEffect<Params, Done, Fail>(effectName?: string): Effect<Params, Done, Fail>;
```

#### Examples

```js
const getUser = domain.effect('get user')
  .use((params) => {
    return fetch(`https://example.com/get-user/${params.id}`)
      .then(res => res.json())
  })

const users = createStore([]) // <-- Default state
  // add reducer for getUser.done event (fires when promise resolved)
  .on(getUser.done, (state, {result: user, params}) => [...state, user])

// subscribe to promise resolve
getUser.done.watch(({result, params}) => {
  console.log(params) // {id: 1}
  console.log(result) // resolved value
})

// subscribe to promise reject (or throw)
getUser.fail.watch(({error, params}) => {
  console.error(params) // {id: 1}
  console.error(error) // rejected value
})

// you can replace function anytime
getUser.use(() => promiseMock)

// call effect with your params
getUser({id: 1})

const data = await getUser({id: 2}) // handle promise
```