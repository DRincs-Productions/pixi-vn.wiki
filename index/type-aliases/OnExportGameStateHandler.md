[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / OnExportGameStateHandler

# Type Alias: OnExportGameStateHandler

> **OnExportGameStateHandler** = (`state`) => `void` \| `Promise`\<`void`\>

Defined in: [src/interfaces/GameStateHandlers.ts:8](https://github.com/DRincs-Productions/pixi-vn/blob/0aa04f4766a2fbdd0413f263bd6b541baffd35d0/src/interfaces/GameStateHandlers.ts#L8)

Handler registered with `Game.addOnExportGameState`. It receives the complete save-state object
built by `Game.exportGameState` and can mutate it (e.g. add custom properties declared through
[GameState](../interfaces/GameState.md) module augmentation) before it is returned to the caller.

## Parameters

### state

[`GameState`](../interfaces/GameState.md)

## Returns

`void` \| `Promise`\<`void`\>
