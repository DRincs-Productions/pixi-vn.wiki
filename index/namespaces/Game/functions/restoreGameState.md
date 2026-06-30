[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [Game](../index.md) / restoreGameState

# Function: restoreGameState()

Load the save data. If `navigate` is not provided, the function registered with [Game.onNavigate](onNavigate.md)
(or the one passed to [Game.init](init.md)) will be used.

## Param

**data**

The save data

## Param

**navigate**

Optional navigation function.

## Call Signature

> **restoreGameState**(`data`): `Promise`\<`void`\>

Defined in: [src/index.ts:238](https://github.com/DRincs-Productions/pixi-vn/blob/c708d2205603d38b8ada39cda8d0abac41e9a67f/src/index.ts#L238)

Load the save data

### Parameters

#### data

[`GameState`](../../../interfaces/GameState.md)

The save data

### Returns

`Promise`\<`void`\>

## Call Signature

> **restoreGameState**(`data`, `navigate`): `Promise`\<`void`\>

Defined in: [src/index.ts:244](https://github.com/DRincs-Productions/pixi-vn/blob/c708d2205603d38b8ada39cda8d0abac41e9a67f/src/index.ts#L244)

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
