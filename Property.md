```typescript
@property
```

The property decorator marks a member as a property. Properties behave as both receivers and senders. They will subscribe, which will assign a value to them, and they will publish, which will trigger other fields to publish

When assigning to a property, the connections will always be called.
