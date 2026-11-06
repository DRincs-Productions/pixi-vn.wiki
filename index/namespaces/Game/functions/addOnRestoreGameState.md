[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [Game](../index.md) / addOnRestoreGameState

# Function: addOnRestoreGameState()

> **addOnRestoreGameState**(`handler`, `options?`): () => `void`

Defined in: [src/index.ts:330](https://github.com/DRincs-Productions/pixi-vn/blob/f55707110b4a4bd56fb1c8547285a9aea26fda31/src/index.ts#L330)

Register a handler that runs every time [restoreGameState](restoreGameState.md) is called. It receives the
exact save-state object passed to [restoreGameState](restoreGameState.md), so an external library can read
back the data it added through [addOnExportGameState](addOnExportGameState.md). Handlers may be async; handlers
with the same timing are awaited sequentially in registration order, and an error thrown by
a handler is propagated to the [restoreGameState](restoreGameState.md) caller.

## Parameters

### handler

[`OnRestoreGameStateHandler`](../../../type-aliases/OnRestoreGameStateHandler.md)

The handler to register.

### options?

[`OnRestoreGameStateOptions`](../../../interfaces/OnRestoreGameStateOptions.md) = `{}`

`timing`: `"before"` (default) runs the handler before any built-in module is
restored; `"after"` runs it once the built-in restoration and navigation have completed.

## Returns

A function that removes the handler (same as [removeOnRestoreGameState](removeOnRestoreGameState.md)).

() => `void`

## Example

```ts
Game.addOnRestoreGameState((state) => {
    myLibrary.load(state.myLibraryData);
});
Game.addOnRestoreGameState(
    (state) => {
        myLibrary.refreshUi();
    },
    { timing: "after" },
);
```
