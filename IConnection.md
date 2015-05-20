`IConnection<T>` represents the interface when a connection is created. You will not usually need to work with an `IConnection<T>` directly.

### Properties

| Property                 | Description                                      |
|--------------------------|--------------------------------------------------|
| `sender: ISender<T>`     | The sender function passed to this connection.   |
| `receiver: IReceiver<T>` | The receiver function passed to this connection. |

### Methods

| Property                   | Description                                      |
|----------------------------|--------------------------------------------------|
| `always(): void`           | Clears a previously attached condition.          |
| `when(condition: IFunction<T, Boolean>): void` | Attaches a condition to the connection, that will cause the receiver to only be triggered when the condition function returns true. |

### Example

```Typescript
class MyClass {
    @sender
    sender(obj: any): any { return obj; }
    @receiver
    receiver(obj: any): any { return obj; }
}

Respond.to.sender(instance.sender).with.receiver(instance.receiver).when(value => value.bar);
instance.sender({foo: false, bar: true}); //will trigger the receiver
instance.sender({foo: true, bar: false}); //won't trigger the receiver
```