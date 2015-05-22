The ```Zip``` subset pairs two streams together, alternately.

### Zip With

```typescript
zip.with<TWith>(sender: ISender<TWith>): IQuery<IPairing<T, TWith>>
```

Pairs each call of one sender, with another sender. These calls can be performed out of order. When both senders have provided a value, a pair will be sent. For a new pair to be sent, both callers must be triggered.

If you require both senders to be called for a pair to be created, please refer to [zip](./Zip)

```typescript
Respond.to.sender(senderOne).zip.with(senderTwo).with.receiver(receiver);
senderOne(3); //receiver has yet to be called
senderOne(4); //receiver still not called
senderTwo(5); //receiver called with pair { source: 4, target: 5}
senderOne(6); //receiver not called again
senderTwo(5); //receiver called with pair { source: 6, target: 5}
```

### Zip With If

```typescript
zip.with<TWith>(sender ISender<TWith>).if(func: IFilter<IPairing<T, TWith>>): IQuery<IPairing<T, TWith>>
```

Performs the same action as zip, however the pair is tested using the filter before being sent. The receiver will be called once both pairs are valid.


```typescript
Respond.to.sender(senderOne).pair.with(senderTwo).if(pair => source != 4).with.receiver(receiver);
senderOne(3); //receiver not called
senderOne(4); //receiver has yet to be called
senderTwo(5); //receiver still not called
senderOne(6); //receiver called with pair { source: 6, target: 5}
senderOne(4); //receiver still not called
senderTwo(7); //receiver still not going to be called
senderOne(5); //receiver called with pair { source: 5, target: 7}
```