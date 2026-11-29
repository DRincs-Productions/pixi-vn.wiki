[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / OnRestoreGameStateHandler

# Type Alias: OnRestoreGameStateHandler

> **OnRestoreGameStateHandler** = (`state`) => `void` \| `Promise`\<`void`\>

Defined in: [src/interfaces/GameStateHandlers.ts:15](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/interfaces/GameStateHandlers.ts#L15)

Handler registered with `Game.addOnRestoreGameState`. It receives the exact save-state object
passed to `Game.restoreGameState`, so an external library can read back the data it added
during export.

## Parameters

### state

[`GameState`](../interfaces/GameState.md)

## Returns

`void` \| `Promise`\<`void`\>
