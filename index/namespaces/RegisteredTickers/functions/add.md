[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [RegisteredTickers](../index.md) / add

# Function: add()

> **add**(`target`, `name?`): `void`

Defined in: [src/tickers/decorators/RegisteredTickers.ts:54](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/tickers/decorators/RegisteredTickers.ts#L54)

Register a ticker in the game.

## Parameters

### target

new (`args`, `options?`) => [`Ticker`](../../../interfaces/Ticker.md)\<`any`\>

The class of the ticker.

### name?

`string`

Name of the ticker, by default it will use the class name. If the name is already registered, it will show a warning

## Returns

`void`
