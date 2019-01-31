# `createEvent(name?)`

```ts
function createEvent<E>(eventName?: string): Event<E>;
```

#### Examples

```js
const event = createEvent() // unnamed event
const onMessage = createEvent('message')

const socket = new WebSocket('wss://example.com:4000')
socket.onmessage = (msg) => onMessage(msg)

const data = onMessage.map(msg => msg.data).map(JSON.parse)

// Handle side effects
data.watch(console.log)
```