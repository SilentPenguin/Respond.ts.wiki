the `count` subset counts the number of items that have passed through the stream.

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