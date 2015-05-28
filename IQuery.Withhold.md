The `withhold` subset removes subscriptions between receivers and senders.

### Withhold Receiver

```Typescript
Respond.to.sender<T>(sender: ISender<T>).withhold.receiver(receiver: IReceiver<T>) => any) : void;
```

Removes an connection between `sender` and `receiver`.

The return type of `sender` must match the argument accepted by `receiver`.

```Typescript
class MyClass {
    @sender
    sender(value: any): any { return any; }
    @receiver
    receiver(value: any){ }
    constructor() {
        Respond.to.sender(this.sender).with.receiver(this.receiver);
        Respond.to.sender(this.sender).withhold.receiver(this.receiver); //original connection removed
    }
}
```

### Withhold Function

```Typescript
Respond.to.sender<T>(sender: ISender<T>).withhold.function(func: (value: T) => any): void;
```

Uses a function as a receiver instead of a method.

```Typescript
class MyClass {
    @sender
    sender(value: any): any{ return value + 1; }
}

function MyReceiver(value: any) { }

var instance = new MyClass();
Respond.to.sender(instance.sender).with.function(MyReceiver);
Respond.to.sender(instance.sender).withhold.function(MyReceiver);
```

### Withhold Property

```Typescript
Respond.to.sender<T>(sender: ISender<T>).withhold.property(property: T): void;
```

Uses a property as a receiver instead of a method.

```Typescript
class MyClass {
    @property
    value: any;
    @sender
    sender(value: any): any{ return value + 1; }
}

function MyReceiver(value: any) { }

var instance = new MyClass();
Respond.to.sender(instance.sender).with.property(instance.value);
Respond.to.sender(instance.sender).withhold.property(instance.value);
```