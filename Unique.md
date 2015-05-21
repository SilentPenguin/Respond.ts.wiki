the ```unique``` subset contains a couple of methods intended to filter out similar sender messages.

### Unique

```typescript
unique(): IQuery<T>
```

Ensures that every message sent is unique. The connected receiver will not see the same message twice. This effectively the same as calling .unique.by(item => item).

```typescript
Respond.to.sender(sender).unique().with.receiver(receiver);
sender(1) //receiver called with: receiver(1);
sender(1) //receiver not called
sender(2) //receiver called with: receiver(2);
sender(1) //receiver not called
```

### Unique By

```typescript
unique.by<TKey>(func: IConverter<T, TKey>): IQuery<T>
```

Allows the selection of a key to use with unique, where only the first item to match the given key converter is sent to the receiver.

```typescript
Respond.to.sender(sender).unique.by(value => value % 2).with.receiver(receiver);
sender(1) //receiver called with: receiver(1);
sender(2) //receiver called with: receiver(2);
sender(3) //receiver not called
sender(4) //receiver not called
```