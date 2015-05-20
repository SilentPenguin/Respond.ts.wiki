### Receiver

```typescript
@receiver
```

The receiver decorator marks a member as a receiver.

When calling a receiver, it will behave as a normal function. When calling a receiver from a [sender](./Sender) via a [connection](./IConnection), the return value of the receiver will be discarded.

Receivers cannot be attached as senders, if you need a receiver that also sends, consider using a @messenger instead.

```typescript
class MyClass {
    @sender
    sender(value: number): number {
        return number + 1;
    }
    
    @receiver
    receiver(value: number) {
        console.log("received " + value);
    }
    
    constructor() {
        Listen.to.sender(this.sender).with.receiver(this.receiver);
        this.sender(4); //will trigger this.receiver, logging "received 5"
    }
}