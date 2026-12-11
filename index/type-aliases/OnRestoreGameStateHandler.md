[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / OnRestoreGameStateHandler

# Type Alias: OnRestoreGameStateHandler

> **OnRestoreGameStateHandler** = (`state`) => `void` \| `Promise`\<`void`\>

Defined in: [src/interfaces/GameStateHandlers.ts:16](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/interfaces/GameStateHandlers.ts#L16)

Handler registered with `Game.addOnRestoreGameState`. It receives the exact save-state object
passed to `Game.restoreGameState`, so an external library can read back the data it added
during export.

## Parameters

### state

[`GameState`](../interfaces/GameState.md)

## Returns

`void` \| `Promise`\<`void`\>
