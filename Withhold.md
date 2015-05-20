### Withhold Receiver

```Typescript
Respond.to.sender<T>(sender: ISender<T>).withhold.receiver<T>(receiver: IReceiver<T>)
    : IConnection<T>;
```

Removes a previously created [```IConnection<T>```](./IConnection) between `sender` and `receiver`.

```Typescript
class MyClass {
    @sender
    sender(value: any){ }
    @receiver
    receiver(value: any){ console.log('never logs'); }
    constructor() {
        Listen.to.sender(this.sender).with.receiver(this.receiver);
        Listen.to.sender(this.sender).withhold.receiver(this.receiver);
        this.sender(); //receiver is not called
    }
}
```


### Withhold Function

```Typescript
Listen.to.sender<T extends Function>(sender: T).withhold.function(func: T) : IConnection<T>;
```

Removes a function connection.

```Typescript
class MyClass {
    @sender
    sender(value: any){ }
}

function receiver() { }

var instance = new MyClass();
Respond.to.sender(instance.sender).with.function(receiver);
Respond.to.sender(instance.sender).withhold.function(receiver);
        this.sender(); //receiver is not called
```
