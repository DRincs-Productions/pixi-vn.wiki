[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / OnRestoreGameStateHandler

# Type Alias: OnRestoreGameStateHandler

> **OnRestoreGameStateHandler** = (`state`) => `void` \| `Promise`\<`void`\>

Defined in: [src/interfaces/GameStateHandlers.ts:15](https://github.com/DRincs-Productions/pixi-vn/blob/0076fe81aecc7b42558398e9407df9c016a655a5/src/interfaces/GameStateHandlers.ts#L15)

Handler registered with `Game.addOnRestoreGameState`. It receives the exact save-state object
passed to `Game.restoreGameState`, so an external library can read back the data it added
during export.

## Parameters

### state

[`GameState`](../interfaces/GameState.md)

## Returns

`void` \| `Promise`\<`void`\>
