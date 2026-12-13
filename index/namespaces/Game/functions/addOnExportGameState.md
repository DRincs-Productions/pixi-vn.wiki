[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [Game](../index.md) / addOnExportGameState

# Function: addOnExportGameState()

> **addOnExportGameState**(`handler`): () => `void`

Defined in: [src/index.ts:376](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/index.ts#L376)

Register a handler that runs every time [exportGameState](exportGameState.md) is called. It receives the
complete save-state object and can mutate it (add or update properties) before it is
returned. Handlers may be async; they are awaited sequentially in registration order, and
an error thrown by a handler is propagated to the [exportGameState](exportGameState.md) caller.

Combine it with TypeScript module augmentation of the `GameState` interface to type
the custom properties.

## Parameters

### handler

[`OnExportGameStateHandler`](../../../type-aliases/OnExportGameStateHandler.md)

The handler to register.

## Returns

A function that removes the handler (same as [removeOnExportGameState](removeOnExportGameState.md)).

() => `void`

## Example

```ts
declare module "@drincs/pixi-vn" {
    interface GameState {
        myLibraryData?: { score: number };
    }
}

Game.addOnExportGameState(async (state) => {
    state.myLibraryData = { score: await getScore() };
});
```
