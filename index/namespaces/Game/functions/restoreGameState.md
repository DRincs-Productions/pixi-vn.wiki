[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [Game](../index.md) / restoreGameState

# Function: restoreGameState()

Load the save data. If `navigate` is not provided, the function registered with [Game.onNavigate](onNavigate.md)
(or the one passed to [Game.init](init.md)) will be used.

## Param

The save data

## Param

Optional navigation function.

## Call Signature

> **restoreGameState**(`data`): `Promise`\<`void`\>

Defined in: [src/index.ts:247](https://github.com/DRincs-Productions/pixi-vn/blob/1244ac092e06db2eea6c8d6fd31eb6102fbfa582/src/index.ts#L247)

Load the save data

### Parameters

#### data

[`GameState`](../../../interfaces/GameState.md)

The save data

### Returns

`Promise`\<`void`\>

## Call Signature

> **restoreGameState**(`data`, `navigate`): `Promise`\<`void`\>

Defined in: [src/index.ts:253](https://github.com/DRincs-Productions/pixi-vn/blob/1244ac092e06db2eea6c8d6fd31eb6102fbfa582/src/index.ts#L253)

### Parameters

#### data

[`GameState`](../../../interfaces/GameState.md)

The save data

#### navigate

(`path`) => `void` \| `Promise`\<`void`\>

Navigation function to use for this restore call.

### Returns

`Promise`\<`void`\>

### Deprecated

Use `restoreGameState(data)` (without the `navigate` argument) and configure navigation via `Game.init({ navigate })` or `Game.onNavigate(...)`.
