[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../index.md) / [index](../../../index.md) / [RegisteredTickers](../index.md) / add

# Function: add()

> **add**(`target`, `name?`): `void`

Defined in: [src/canvas/tickers/decorators/RegisteredTickers.ts:54](https://github.com/DRincs-Productions/pixi-vn/blob/ed26ba365faaaa79122cf1967226d30e2adc2ddb/src/canvas/tickers/decorators/RegisteredTickers.ts#L54)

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
