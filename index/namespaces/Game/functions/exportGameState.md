[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [Game](../index.md) / exportGameState

# Function: exportGameState()

> **exportGameState**(): `Promise`\<[`GameState`](../../../interfaces/GameState.md)\>

Defined in: [src/index.ts:571](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/index.ts#L571)

Get all the game data. It can be used to save the game.
Handlers registered with [addOnExportGameState](addOnExportGameState.md) run on the result before it is returned.

## Returns

`Promise`\<[`GameState`](../../../interfaces/GameState.md)\>

The game data
