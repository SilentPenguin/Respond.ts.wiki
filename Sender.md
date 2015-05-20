### Sender

```typescript
@sender
```
The sender decorator marks a member as a sender.

When calling a sender, any connections will be triggered. The sender body will be called, and the return value of the sender is passed to the receiver.

Senders cannot be attached as receivers, if you need a sender that also receives, consider using a [@messenger](./Messenger) instead.

```typescript
class MyClass {
    @sender
    sender() {
        return 0;
    }
    
    @receiver
    firstReceiver(value: number) {
        console.log('logs second');
    }

    @receiver
    secondReceiver(value: number) {
        console.log('logs first');
    }
    
    constructor() {
        Listen.to.sender(this.sender).with.receiver(this.secondReceiver);
        Listen.to.sender(this.sender).with.receiver(this.firstReceiver);
        this.sender(); //will trigger this.secondReceiver and this.firstReceiver

    }
}