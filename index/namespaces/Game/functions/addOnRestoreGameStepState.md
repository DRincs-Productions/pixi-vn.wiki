[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [Game](../index.md) / addOnRestoreGameStepState

# Function: addOnRestoreGameStepState()

> **addOnRestoreGameStepState**(`handler`, `options?`): () => `void`

Defined in: [src/index.ts:523](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/index.ts#L523)

Register a handler that runs every time going back (`stepHistory.back`) restores the state
of an earlier step. It receives that step state, so it can read back the data added by an
[addOnExportGameStepState](addOnExportGameStepState.md) handler. Keep a copy of what you read
(e.g. with `createExportableElement`): the step state stays in use by the history.

## Parameters

### handler

[`OnRestoreGameStepStateHandler`](../../../type-aliases/OnRestoreGameStepStateHandler.md)

The handler to register.

### options?

[`OnRestoreGameStateOptions`](../../../interfaces/OnRestoreGameStateOptions.md) = `{}`

`timing`: `"before"` (default) runs the handler before the storage, canvas
and sound are restored; `"after"` runs it once they are restored and navigation has completed.

## Returns

A function that removes the handler (same as [removeOnRestoreGameStepState](removeOnRestoreGameStepState.md)).

() => `void`

## Example

```ts
Game.addOnRestoreGameStepState((state) => {
    myLibrary.restore(createExportableElement(state.myLibraryData ?? myLibrary.defaults));
});
```
