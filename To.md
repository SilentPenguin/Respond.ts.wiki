### Respond To Sender
```Typescript
Respond.to.sender<T extends Function>(sender: ISender<T>): ISenderQuery<T>
```
Creates an [`ISenderQuery`](./ISenderQuery). A sender query allows you to then create or destroy a connection.