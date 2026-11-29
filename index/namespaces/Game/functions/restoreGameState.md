[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [Game](../index.md) / restoreGameState

# Function: restoreGameState()

> **restoreGameState**(`data`): `Promise`\<`void`\>

Defined in: [src/index.ts:399](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/index.ts#L399)

Load the save data.
Handlers registered with [addOnRestoreGameState](addOnRestoreGameState.md) run before and/or after the built-in
restoration, according to their `timing`.

## Parameters

### data

[`GameState`](../../../interfaces/GameState.md)

The save data object to restore the game state from.

## Returns

`Promise`\<`void`\>
