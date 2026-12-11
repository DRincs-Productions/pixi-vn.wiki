[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [Game](../index.md) / restoreGameState

# Function: restoreGameState()

> **restoreGameState**(`data`): `Promise`\<`void`\>

Defined in: [src/index.ts:597](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/index.ts#L597)

Load the save data.
Handlers registered with [addOnRestoreGameState](addOnRestoreGameState.md) run before and/or after the built-in
restoration, according to their `timing`.

## Parameters

### data

[`GameState`](../../../interfaces/GameState.md)

The save data object to restore the game state from.

## Returns

`Promise`\<`void`\>
