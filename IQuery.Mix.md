### Mix

```typescript
mix.with(sender: ISender<T>): IQuery<T>
```

The main stream will be merged with sender.

```typescript
Respond.to.sender(sender1).mix.with(sender2).with.receiver(receiver);
sender1(5); //receiver will be called with 5
sender2(4); //and then with 4
```