[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [RegisteredTickers](../index.md) / add

# Function: add()

> **add**(`target`, `name?`): `void`

Defined in: [src/canvas/tickers/decorators/RegisteredTickers.ts:54](https://github.com/DRincs-Productions/pixi-vn/blob/97863093a2c176f328ffd99a01983ca2060a1fb2/src/canvas/tickers/decorators/RegisteredTickers.ts#L54)

Register a ticker in the game.

## Parameters

### target

(`args`, `options?`) => [`Ticker`](../../../interfaces/Ticker.md)\<`any`\>

The class of the ticker.

### name?

`string`

Name of the ticker, by default it will use the class name. If the name is already registered, it will show a warning

## Returns

`void`
