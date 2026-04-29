[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../index.md) / [index](../../../index.md) / [Game](../index.md) / addOnError

# Function: addOnError()

> **addOnError**(`value`): () => `void`

Defined in: [src/index.ts:363](https://github.com/DRincs-Productions/pixi-vn/blob/ed26ba365faaaa79122cf1967226d30e2adc2ddb/src/index.ts#L363)

Register an error handler. Multiple handlers can be registered; they
will be executed in registration order.

## Parameters

### value

[`OnErrorHandler`](../../../type-aliases/OnErrorHandler.md)

## Returns

() => `void`

## Example

```typescript
// Register a synchronous error handler
Game.addOnError((error, props) => {
   props.notify("An error occurred")
   // send a notification to GlitchTip, Sentry, etc...
})

// Register an asynchronous error handler
Game.addOnError(async (error, props) => {
   await logErrorToServer(error)
   props.notify("An error occurred")
})

// Register an error handler with step restoration/rollback
Game.addOnError(async (error, props) => {
   // Restore the game state to the previous step
   await stepHistory.back(props)
   props.notify("An error occurred, returning to previous step")
})
```
