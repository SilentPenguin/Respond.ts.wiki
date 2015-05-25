The `minimum` subset returns the smallest values in a stream.

### Minimum

```typescript
minimum(); IQuery<T>
```

Sends a value only if the value in the stream is smaller, or equal to a given value previously received in the stream.

```typescript
Respond.to.sender(sender).minimum().with.receiver(receiver);
sender(2); //receiver is called with receiver(2)
sender(1); //receiver is now called with receiver(1)
sender(2); //receiver is not called
sender(1); //receiver is called again with receiver(1)
```


### Minimum By

```typescript
minimum.by<TKey>(func: IConverter<T, TKey>); IQuery<T>
```

Sends a value only if the value in the stream is smaller, or equal to a given value previously received in the stream. The value returned by func is used for the comparison.

```typescript
Respond.to.sender(sender).minimum.by(value => value % 2).with.receiver(receiver);
sender(1); //receiver is called with receiver(1)
sender(2); //receiver is now called with receiver(2)
sender(1); //receiver is not called
sender(2); //receiver is called again with receiver(2)