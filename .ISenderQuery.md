```typescript
interface ISenderQuery<T>
```

`ISenderQuery<T>` allows for the creation, or destruction of connections between senders and receivers

### Actions

| Property                 | Description                    |
|--------------------------|--------------------------------|
| [`with`](./With)         | constructs new connections.    |
| [`withhold`](./Withhold) | destroys previous connections. |