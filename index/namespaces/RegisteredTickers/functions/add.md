[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [RegisteredTickers](../index.md) / add

# Function: add()

> **add**(`target`, `name?`): `void`

Defined in: [src/tickers/decorators/RegisteredTickers.ts:54](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/tickers/decorators/RegisteredTickers.ts#L54)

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
