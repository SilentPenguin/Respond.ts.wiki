## Using Respond.ts

### Including

To access Respond.ts, you just need to include [Respond.ts](/SilentPenguin/Respond.ts/blob/master/Respond.ts/Respond.ts) somewhere into your project.

Then you can easily import it into your typescript code as required, and reference it in your pages in the normal way.

### Getting Started

Respond.ts is mainly used by attaching decorators to your own class methods. The two main decorators are [@sender](./Sender), and [@receiver](./Receiver). These mark your class methods as senders and receivers, so that when you call a sender, any receivers connected to that sender will also be called, with the return value of the sender.

There is also a [@messenger](./Messenger) decorator, which allows the member to serve as both a sender and a receiver.

When building your own class, it might look something like this: 

```typescript
class InputHandler {
    @sender
    keyPress(key: number): string{
        return LookupKey(key);
    }
    @receiver
    handleKeyPress(key: string){
        console.log(key + " was pressed");
    }
}
```

Your Class can then be instantiated, and any senders and receivers can be connected up.

```typescript
var handler = new InputHandler();
Respond.to.sender(handler.keyPress).with.receiver(handler.handleKeyPress);
```

Once everything is connected up, calls to `handler.keyPress(key: number)` will then trigger a corresponding call in `handler.handleKeyPress(key: string)`.

Adding queries into the mixture can produce a wide variety of results. The code below calls myReceiver with the value of myOtherSender for the first four calls to mySender that are false.

```typescript
var handler = new InputHandler();
Respond.to.sender(mySender)
       .pair.with(myOtherSender).if(pair => pair.source == false)
       .as(pair => pair.target)
       .take(4)
       .with.receiver(myReceiver);
```

Throughout the documentation, examples are given for functions, and the result of a query is shown with the resulting calls to the receiver.

## How Respond.ts Works

Respond.ts uses decorators to create getter properties. The getter is put in place of your own method. The getter when called then provides a context for `this`. When you call `instance.sender` or `instance.receiver` on a bound method the getter assigned by the decorator is then used to wrap the current `this` context of the getter with the prototype method. The linking functionality is then applied in place of the getter.
