the `count` subset counts the number of items passed through the stream.

### Count

```typescript
count(): IQuery<number>
```

Counts the number of received messages, outputting the result.

```typescript
Respond.to.sender(sender).count().with.receiver(receiver)
sender(1); //receiver called with 1
sender(1); //receiver called with 2
sender(2); //receiver called with 3
```

### Count

```typescript
count(func: IFilter<T>): IQuery<number>
```

Counts the number of received messages which match the filter.

```typescript
Respond.to.sender(sender).count(value => value % 2).with.receiver(receiver)
sender(1); //receiver called with 1
sender(1); //receiver called with 2
sender(2); //receiver not called
sender(3); //receiver called with 3
```