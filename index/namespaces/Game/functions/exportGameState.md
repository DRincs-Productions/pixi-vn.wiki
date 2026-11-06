[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [Game](../index.md) / exportGameState

# Function: exportGameState()

> **exportGameState**(): `Promise`\<[`GameState`](../../../interfaces/GameState.md)\>

Defined in: [src/index.ts:368](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/index.ts#L368)

Get all the game data. It can be used to save the game.
Handlers registered with [addOnExportGameState](addOnExportGameState.md) run on the result before it is returned.

## Returns

`Promise`\<[`GameState`](../../../interfaces/GameState.md)\>

The game data
