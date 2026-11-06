[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [Game](../index.md) / restoreGameState

# Function: restoreGameState()

> **restoreGameState**(`data`): `Promise`\<`void`\>

Defined in: [src/index.ts:394](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/index.ts#L394)

Load the save data.
Handlers registered with [addOnRestoreGameState](addOnRestoreGameState.md) run before and/or after the built-in
restoration, according to their `timing`.

## Parameters

### data

[`GameState`](../../../interfaces/GameState.md)

The save data object to restore the game state from.

## Returns

`Promise`\<`void`\>
