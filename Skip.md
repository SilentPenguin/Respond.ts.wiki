The ```skip``` subset includes several methods for ignoring sender messages. These methods acts as the counterpart of ```take```.

### Skip

```typescript
skip(count: number): IQuery<T>
```

skips over a given number of messages, only calling the receiver after the given number of sender messages has passed.

```typescript
Respond.to.sender(sender).skip(2).with.receiver(receiver);
sender(1); //receiver not called yet
sender(2); //receiver still not called
sender(3); //receiver now called with sender(3)
```

### Skip If

```typescript
skip.if(func: IFilter<T>): IQuery<T>
```

Excludes sender messages that match the given filter.


```typescript
Respond.to.sender(sender).skip.if(value => value == 3).with.receiver(receiver);
sender(1); //receiver called with: receiver(1)
sender(2); //receiver called with: receiver(2)
sender(3); //receiver is not called
sender(4); //receiver called with: receiver(4)
```

### Skip If Not

```typescript
skip.if.not(func: IFilter<T>): IQuery<T>
take.if(func: IFilter<T>): IQuery<T>
```

Excludes sender messages that do not match the given filter.

```typescript
Respond.to.sender(sender).skip.if.not(value => value == 3).with.receiver(receiver);
sender(1); //receiver not called yet
sender(2); //receiver still not called
sender(3); //receiver now called with sender(3)
sender(4); //receiver not called again
```

### Skip While

```typescript
skip.while(func: IFilter<T>): IQuery<T>
skip.until.not(func: IFilter<T>): IQuery<T>
```

Excludes messages from the given query set while the given filter is met.

```typescript
Respond.to.sender(sender).skip.while(value => value != 3).with.receiver(receiver);
sender(1); //receiver not called yet
sender(2); //receiver still not called
sender(3); //receiver now called with sender(3)
sender(4); //receiver now called with sender(4)
```

### Skip Until

```typescript
skip.until(func: IFilter<T>): IQuery<T>
skip.while.not(func: IFilter<T>): IQuery<T>
```

Excludes items from the given query set until the given filter is met.

```typescript
Respond.to.sender(sender).skip.until(value => value == 2).with.receiver(receiver);
sender(1); //receiver not called yet
sender(2); //receiver now called with sender(2)
sender(3); //receiver now called with sender(3)
sender(4); //receiver now called with sender(4)
```