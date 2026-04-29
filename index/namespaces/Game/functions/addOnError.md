[**@drincs/pixi-vn**](../../../../README.md)

***

[@drincs/pixi-vn](../../../../README.md) / [index](../../../README.md) / [Game](../README.md) / addOnError

# Function: addOnError()

> **addOnError**(`value`): () => `void`

Defined in: [src/index.ts:363](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/index.ts#L363)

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
