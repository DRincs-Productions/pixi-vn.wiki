[**@drincs/pixi-vn**](../../../../README.md)

***

[@drincs/pixi-vn](../../../../README.md) / [index](../../../README.md) / [Game](../README.md) / restoreGameState

# Function: restoreGameState()

Load the save data. If `navigate` is not provided, the function registered with [Game.onNavigate](onNavigate.md)
(or the one passed to [Game.init](init.md)) will be used.

## Param

The save data

## Param

Optional navigation function.

## Call Signature

> **restoreGameState**(`data`): `Promise`\<`void`\>

Defined in: [src/index.ts:248](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/index.ts#L248)

Load the save data

### Parameters

#### data

[`GameState`](../../../interfaces/GameState.md)

The save data

### Returns

`Promise`\<`void`\>

## Call Signature

> **restoreGameState**(`data`, `navigate`): `Promise`\<`void`\>

Defined in: [src/index.ts:254](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/index.ts#L254)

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
