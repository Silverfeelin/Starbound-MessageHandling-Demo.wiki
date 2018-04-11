To send messages to yourself or other entities, use `world.sendEntityMessage`. These messages are asynchronous, meaning the result of the message will be available at a later time.

As per the documentation, messages shouldn't be sent on init as things are still being initialized at that point.

The function takes 2 up to an indefinite amount of arguments:

```lua
world.sendEntityMessage(entityId, messageType, ...)
```

* **entityId**

The entity id. For example, `entity.id()` or `player.id()` for your own entity. You should have a look at the `world.entityQuery` documentation if you don't know how to find other entities.

You can also use the UUID of the entity.

* **messageType**

The message to send. This message should match the one set up in [[Receiving Messages]].

* **args**

Zero or more arguments can be added to pass to the message handler.

This can be any serializable data, such as strings and numbers. Tables are also supported as long as they don't contain any non-serializable data such as functions.

```lua
world.sendEntityMessage(entityId, messageType, "foo")
world.sendEntityMessage(entityId, messageType, "foo", "bar")
world.sendEntityMessage(entityId, messageType, { foo = "bar" })
```

* **return value**

The function returns an `RpcPromise` object that can be used to receive the response at a later time. Because the message is asynchronous, simply checking the result after sending the message won't work.

You can use a [PromiseKeeper](Promise-Keeper), or [keep track of the promises yourself](RpcPromise).

If your message doesn't expect a response, you may still want to use the promise to ensure the message has been handled. If you don't care about this, you can ignore the return value.
