The take subset includes several methods for including only specific sender messages. These methods acts as the counterpart of skip.

### Take

```typescript
take(count: number): IQuery<T>
```

Takes a given number of messages. Stops calling the receiver after the given number of sender messages has passed.

```typescript
Respond.to.sender(sender).take(2).with.receiver(receiver);
sender(1); //receiver called with sender(1)
sender(2); //receiver called with sender(2)
sender(3); //receiver no longer called
```

### Take If

```typescript
take.if(func: IFilter<T>): IQuery<T>
```

Includes sender messages that match the given filter.


```typescript
Respond.to.sender(sender).take.if(value => value == 3).with.receiver(receiver);
sender(1); //receiver not called yet
sender(2); //receiver still not called
sender(3); //receiver now called with sender(3)
sender(4); //receiver not called again
```

### Take If Not

```typescript
take.if.not(func: IFilter<T>): IQuery<T>
skip.if(func: IFilter<T>): IQuery<T>
```

Includes sender messages that do not match the given filter.

```typescript
Respond.to.sender(sender).take.if.not(value => value == 3).with.receiver(receiver);
sender(1); //receiver is not called
sender(2); //receiver is not called
sender(3); //receiver called with: receiver(3)
sender(4); //receiver is not called
```

### Take While

```typescript
take.while(func: IFilter<T>): IQuery<T>
take.until.not(func: IFilter<T>): IQuery<T>
```

Includes messages while the given filter is met. Once the condition is not met, the connection will be unsubscribed.

```typescript
Respond.to.sender(sender).take.while(value => value != 3).with.receiver(receiver);
sender(1); //receiver called with sender(1)
sender(2); //receiver called with sender(1)
sender(3); //receiver not called any more
sender(4); //receiver still not called
```

### Take Until

```typescript
take.until(func: IFilter<T>): IQuery<T>
take.while.not(func: IFilter<T>): IQuery<T>
```

Includes sender messages until the given filter is met. Once the condition is met, the connection will be unsubscribed.

```typescript
Respond.to.sender(sender).take.until(value => value == 2).with.receiver(receiver);
sender(1); //receiver called with sender(1)
sender(2); //receiver not called any more
sender(3); //receiver still not called
```