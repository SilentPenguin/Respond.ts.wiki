The `group` subset contains means of grouping messages, to be returned at a future time

### Group By

```typescript
group.by<TKey>(func: IConverter<T, TKey>): IQuery<IGrouping<TKey, T>
```

Groups items of an IQuery into an [IGrouping](./IGrouping), where the key for that group is selected using a key selector. All messages received prior to the value of the key selector TKey changing are sent as a group.

```typescript
Respond.to.sender(sender)
       .group.by(value => value < 3)
       .with.receiver(receiver);
sender(1);
sender(2);
sender(3); //receiver is called with { key: true, values: [1, 2] }
```

### Group Of

```typescript
group.of(count: number): IQuery<IGrouping<number, T>
```

Groups items of an IQuery into an [IGrouping](./IGrouping), where the key for that group is the number of items in the group. The group is sent once `count` items have been received.

```typescript
Respond.to.sender(sender).group.of(2).with.receiver(receiver);
sender(1);
sender(2); //receiver is called with { key: 2, values: [1, 2] }
```

### Group For

```typescript
group.for(time: number): IQuery<IGrouping<number, T>
```

Groups items of an IQuery into an [IGrouping](./IGrouping), where the key time waited for the group to be created. The group is sent once `time` milliseconds have elapsed without receiving a message.

```typescript
Respond.to.sender(sender).group.for(100).with.receiver(receiver);
sender(1);
sender(2); //receiver is called with { key: 100, values: [1, 2] } if no other calls are made to sender;
```

### Group When

```typescript
group.when<TKey>(sender: ISender<TKey>): IQuery<IGrouping<TKey, T>
```

Groups items of an IQuery into an IGrouping, where the key for that group is selected using the sender. All messages received prior to the grouping sender being sent, are stored together. When the value of sender changes, a new group is sent to the next receivers, with the key matching the new value of the sender. If the value returned by trigger is undefined, the group is always sent.

```typescript
Respond.to.sender(sender).group.when(trigger).with.receiver(receiver);
sender(1);
sender(2);
trigger(3); //receiver is called with { key: 3, values: [1, 2] }
```