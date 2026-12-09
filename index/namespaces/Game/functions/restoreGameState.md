[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [Game](../index.md) / restoreGameState

# Function: restoreGameState()

> **restoreGameState**(`data`): `Promise`\<`void`\>

Defined in: [src/index.ts:596](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/index.ts#L596)

Load the save data.
Handlers registered with [addOnRestoreGameState](addOnRestoreGameState.md) run before and/or after the built-in
restoration, according to their `timing`.

## Parameters

### data

[`GameState`](../../../interfaces/GameState.md)

The save data object to restore the game state from.

## Returns

`Promise`\<`void`\>
