The ```pair``` subset groups two streams together.

### Pair With

```typescript
pair.with<TWith>(sender: ISender<TWith>): IQuery<IPairing<T, TWith>>
```

Pairs each call of one sender, with another sender. These calls can be performed out of order. When both senders have provided a value, a pair will be sent. Each subsequent time a sender is called, a new pair with that value, and the previous value of the paired sender, will be sent to the receiver.

If you require both senders to be called for a pair to be created, please refer to [zip](./IQuery.Zip)

```typescript
Respond.to.sender(senderOne).pair.with(senderTwo).with.receiver(receiver);
senderOne(3); //receiver has yet to be called
senderOne(4); //receiver still not called
senderTwo(5); //receiver called with pair { source: 4, target: 5}
senderOne(6); //receiver called with pair { source: 6, target: 5}
```

### Pair With If

```typescript
pair.with<TWith>(sender ISender<TWith>).if(func: IFilter<IPairing<T, TWith>>): IQuery<IPairing<T, TWith>>
```

Performs the same action as pairing, however the pair is tested using the filter before being included in the set.


```typescript
Respond.to.sender(senderOne).pair.with(senderTwo).if(pair => source != 4).with.receiver(receiver);
senderOne(3); //receiver has yet to be called
senderOne(4); //receiver still not called
senderTwo(5); //receiver not called anymore
senderOne(6); //receiver called with pair { source: 6, target: 5}
```