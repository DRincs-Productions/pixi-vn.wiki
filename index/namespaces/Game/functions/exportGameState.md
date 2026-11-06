[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [Game](../index.md) / exportGameState

# Function: exportGameState()

> **exportGameState**(): `Promise`\<[`GameState`](../../../interfaces/GameState.md)\>

Defined in: [src/index.ts:368](https://github.com/DRincs-Productions/pixi-vn/blob/0aa04f4766a2fbdd0413f263bd6b541baffd35d0/src/index.ts#L368)

Get all the game data. It can be used to save the game.
Handlers registered with [addOnExportGameState](addOnExportGameState.md) run on the result before it is returned.

## Returns

`Promise`\<[`GameState`](../../../interfaces/GameState.md)\>

The game data
