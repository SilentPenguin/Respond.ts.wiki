The `with` subset subscribes receivers to a sender.

### With Receiver

```Typescript
Respond.to.sender<T>(sender: ISender<T>).with.receiver(receiver: IReceiver<T>) => any) : void;
```

Creates an connection between `sender` and `receiver`. This connection will be activated whenever `sender` is called. If the connection already exists, it will be returned instead.

The return type of `sender` must match the argument accepted by `receiver`.

```Typescript
class MyClass {
    @sender
    sender(value: any): any { return any; }
    @receiver
    receiver(value: any){ }
    constructor() {
        Respond.to.sender(this.sender).with.receiver(this.receiver);
    }
}
```

### With Function

```Typescript
Respond.to.sender<T>(sender: ISender<T>).with.function(func: (value: T) => any): void;
```

Uses a function as a receiver instead of a method.

The return type of `sender` must match the argument accepted by `receiver`.

```Typescript
class MyClass {
    @sender
    sender(value: any): any{ return value + 1; }
}

function MyReceiver(value: any) { }

var instance = new MyClass();
Respond.to.sender(instance.sender).with.function(MyReceiver);
```