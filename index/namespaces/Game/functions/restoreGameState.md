[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [Game](../index.md) / restoreGameState

# Function: restoreGameState()

> **restoreGameState**(`data`): `Promise`\<`void`\>

Defined in: [src/index.ts:399](https://github.com/DRincs-Productions/pixi-vn/blob/b450af27061cfdc46ff9f240d5c5b0f6bbcd6ee0/src/index.ts#L399)

Load the save data.
Handlers registered with [addOnRestoreGameState](addOnRestoreGameState.md) run before and/or after the built-in
restoration, according to their `timing`.

## Parameters

### data

[`GameState`](../../../interfaces/GameState.md)

The save data object to restore the game state from.

## Returns

`Promise`\<`void`\>
