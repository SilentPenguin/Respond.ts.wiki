The `to` object contains various functions which can be used to begin building chains of functions.

### Respond To Sender
```Typescript
Respond.to.sender<T extends Function>(sender: ISender<T>): IQuery<T>
```
Creates an [`IQuery`](./IQuery). giving you access to a whole multitude of functions

### Respond To Interval
```Typescript
Respond.to.interval(ms: number): IQuery<T>
```
Creates a sender which will trigger every `ms` milliseconds. The value output is the actual time since the interval was created.

```typescript
Respond.to.interval(1000).with.receiver(time => console.log(time));
```

### Respond To Property
```Typescript
Respond.to.property(property: any): IQuery<T>
```
Creates a stream which will publish whenever the property is assigned. The Property must be marked with the [`@property`](./Property) decorator.

```typescript
Respond.to.property(myObject.myProperty).with.receiver(setValue => console.log(setValue));
```