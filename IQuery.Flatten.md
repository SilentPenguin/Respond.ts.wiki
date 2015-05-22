### Flatten

```typescript
flatten<TOut>(func?: IConverter<T, TOut[]>): IQuery<TOut>
```

For each item in the result returned by the converter, a new message is sent.
If a converter is not provided, each value is used instead.

```typescript
Respond.to.sender(sender).flatten(value => value.items).with.receiver(receiver);
sender({items: [2, 1]}); //receiver called as receiver(2), then receiver(1)
```