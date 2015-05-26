The ```as``` subset converts from one type of object to another mid connection.

### As

```as<TOut>(func: IConverter<T, TOut>) : IQuery<TOut>```

Converts a single iteration object from one type to another. This can involve either selection of a property on the item or construction of a new item. Whatever the converter returns will be used as the new IQuery. Since `func` is just a function with a single input, and a single output, `func` can be a lambda, method, anon function, or a messenger. If a messenger is used, any connections made to that messenger will be called.

```typescript
Respond.to.sender(sender).as(item => item.toString()).with.receiver(receiver);
sender(1); //receiver will be called with: receiver('1')
```