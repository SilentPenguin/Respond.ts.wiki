### Messenger

```typescript
@messenger
```

The messenger decorator marks a member as a messenger. Messengers behave as both receivers and senders.

When calling a messenger, the messenger body will be called. Any connected messengers and [receivers](./Receiver) will also be called with the return value of the messenger.

```typescript
class MyClass {
    @sender
    sender() : number {
        return 1;
    }
    
    @messenger
    messenger(value: number): number {
        console.log("logs first: " + value);
        return value + 1;
    }

    @receiver
    receiver(value: number) {
        console.log("logs second: " + value);
    }
    
    constructor() {
        Respond.to.sender(this.sender).with.receiver(this.messenger);
        Respond.to.sender(this.messenger).with.receiver(this.receiver);
        this.sender(); //will trigger this.messenger and then this.receiver
    }
}