[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [RegisteredTickers](../index.md) / add

# Function: add()

> **add**(`target`, `name?`): `void`

Defined in: [src/canvas/tickers/decorators/RegisteredTickers.ts:54](https://github.com/DRincs-Productions/pixi-vn/blob/4b8909bd13b1cc1fa7efb0238c44a5af3767e61f/src/canvas/tickers/decorators/RegisteredTickers.ts#L54)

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
