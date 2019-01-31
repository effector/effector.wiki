# `createEffect(name?)`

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

const users = createStore([])
  .on(getUser.done, (state, {result: user, params}) => [...state, user])

getUser.done.watch(({result, params}) => {
  console.log(params) // {id: 1}
  console.log(result) // resolve promise
})

getUser.fail.watch(({error, params}) => {
  console.error(params) // {id: 1}
  console.error(error) // catch promise
})

getUser.use(() => promiseMock) // you can replace function anytime

getUser({id: 1})
```