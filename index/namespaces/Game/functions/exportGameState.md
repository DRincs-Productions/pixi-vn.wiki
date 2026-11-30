[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [Game](../index.md) / exportGameState

# Function: exportGameState()

> **exportGameState**(): `Promise`\<[`GameState`](../../../interfaces/GameState.md)\>

Defined in: [src/index.ts:373](https://github.com/DRincs-Productions/pixi-vn/blob/b450af27061cfdc46ff9f240d5c5b0f6bbcd6ee0/src/index.ts#L373)

Get all the game data. It can be used to save the game.
Handlers registered with [addOnExportGameState](addOnExportGameState.md) run on the result before it is returned.

## Returns

`Promise`\<[`GameState`](../../../interfaces/GameState.md)\>

The game data
