The `with` subset subscribes receivers to a sender.

### With Receiver

```Typescript
Respond.to.sender<T>(sender: ISender<T>).with.receiver(receiver: IReceiver<T>) => any) : void;
```

Creates an connection between `sender` and `receiver`. This connection will be activated whenever `sender` is called.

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


### With Property

```Typescript
Respond.to.sender<T>(sender: ISender<T>).with.property(property: T): void;
```

Uses a property as a receiver instead of a method.

The return type of `sender` must match the type of `receiver`.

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
```