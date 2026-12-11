[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [Game](../index.md) / addOnExportGameStepState

# Function: addOnExportGameStepState()

> **addOnExportGameStepState**(`handler`): () => `void`

Defined in: [src/index.ts:486](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/index.ts#L486)

Register a handler that runs every time the state of a step is recorded in the go-back
history. It receives the step state and can add properties to it: they are then rewound by
`stepHistory.back` like the storage, and passed back to the handlers registered with
[addOnRestoreGameStepState](addOnRestoreGameStepState.md). Use it for state kept outside Pixi'VN's modules that must
follow the narration; to also save it, register an [addOnExportGameState](addOnExportGameState.md) handler too.

Write a copy of the data (e.g. with `createExportableElement`): step states are kept and
diffed by the history, so they must not share references with live data. Handlers may be
async and run in registration order.

Combine it with TypeScript module augmentation of the `GameStepStateData` interface to type
the custom properties.

## Parameters

### handler

[`OnExportGameStepStateHandler`](../../../type-aliases/OnExportGameStepStateHandler.md)

The handler to register.

## Returns

A function that removes the handler (same as [removeOnExportGameStepState](removeOnExportGameStepState.md)).

() => `void`

## Example

```ts
declare module "@drincs/pixi-vn" {
    interface GameStepStateData {
        myLibraryData?: { score: number };
    }
}

Game.addOnExportGameStepState((state) => {
    state.myLibraryData = createExportableElement(myLibrary.getData());
});
```
