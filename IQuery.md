```typescript
interface IQuery<T>
```

`IQuery<T>` allows for the creation, or destruction of connections between senders and receivers, as well as a host of routing actions

### Actions

| Property                 | Description                                                            |
|--------------------------|------------------------------------------------------------------------|
| [`as`](./As)             | Converts from one sender type to another.                              |
| [`mix`](./Mix)           | Combines two senders into one.                                         |
| [`pair`](./Pair)         | Pairs two sender results, The receiver will be called every time a sender is called.                    |
| [`skip`](./Skip)         | Skips over items, the receiver will not be called for skipped items.   |
| [`take`](./Take)         | Takes specific items, the receiver will ignore other items.            |
| [`unique`](./Unique)       | only triggers the receiver if the value received is new.               |
| [`with`](./With)         | Constructs new connections.                                            |
| [`zip`](./Zip)           | Pairs items from two senders. The receiver will only be called each time both senders provide a value. |
| [`withhold`](./Withhold) | Destroys previous connections.                                         |