```typescript
interface IQuery<T>
```

`IQuery<T>` allows for the creation, or destruction of connections between senders and receivers, as well as a host of routing actions

### Actions

| Property                 | Description                                                            |
|--------------------------|------------------------------------------------------------------------|
| [`as`](./IQuery.As)      | Converts from one sender type to another.                              |
| [`count`](./IQuery.Count) | Counts the messages received.                                         |
| [`flatten`](./IQuery.Flatten) | Converts an array element into messages.                          |
| [`group`](./IQuery.Group) | Groups a sender's output, by another sender's output.                 |
| [`maximum`](./IQuery.Maximum) | Returns the largest value received so far.                        |
| [`minimum`](./IQuery.Minimum) | Returns the lowest value received so far.                         |
| [`mix`](./IQuery.Mix)    | Combines two senders into one.                                         |
| [`pair`](./IQuery.Pair)  | Pairs two sender results, The receiver will be called every time a sender is called. |
| [`queue`](./IQuery.Queue) | Buffers a sender, to be released later.                               |
| [`skip`](./IQuery.Skip)  | Skips over items, the receiver will not be called for skipped items.   |
| [`take`](./IQuery.Take)  | Takes specific items, the receiver will ignore other items.            |
| [`unique`](./IQuery.Unique) | only triggers the receiver if the value received is new.            |
| [`with`](./IQuery.With)  | Connects a receiver to the stream.                                     |
| [`withhold`](./IQuery.With) | Removes connections between a sender and a receiver.                |
| [`zip`](./IQuery.Zip)    | Pairs items from two senders. The receiver will only be called each time both senders provide a value. |