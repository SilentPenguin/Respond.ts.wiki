The `queue` subset behaves in a similar manner to group, however each element is sent as a new message, rather than all items being grouped together.

### Queue By

```typescript
queue.by<TKey>(func: IConverter<T, TKey>): IQuery<T>
```

Queues items of an IQuery until the value selected by func changes, then all previously received values are sent at once.

```typescript
Respond.to.sender(sender)
       .queue.by(value => value < 3)
       .with.receiver(receiver);
sender(1);
sender(2);
sender(3); //receiver is called with receiver(1) then receiver(2)
```

### Queue Of

```typescript
queue.of(count: number): IQuery<T>
```

Queues items. The queue is flushed once `count` items have been received.

```typescript
Respond.to.sender(sender).queue.of(2).with.receiver(receiver);
sender(1);
sender(2); //receiver is called with receiver(1) then receiver(2)
```

### Queue For

```typescript
queue.for(time: number): IQuery<T>
```

Queues items. The queue is flushed once `time` milliseconds have elapsed without receiving a message.

```typescript
Respond.to.sender(sender).group.for(100).with.receiver(receiver);
sender(1);
sender(2); //receiver is called with receiver(1) then receiver(2) if no other calls are made to sender;
```

### Group When

```typescript
queue.when<TKey>(sender: ISender<TKey>): IQuery<T>
```

Queues all messages until the value for sender changes. When the value of sender changes, the queue is flushed, with the key matching the new value of the sender. If the value returned by trigger is undefined, the queue is flushed.

```typescript
Respond.to.sender(sender).queue.when(trigger).with.receiver(receiver);
sender(1);
sender(2);
trigger(3); //receiver is called with receiver(1) then receiver(2)
```