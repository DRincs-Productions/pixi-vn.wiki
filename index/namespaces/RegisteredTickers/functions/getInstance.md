[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [RegisteredTickers](../index.md) / getInstance

# Function: getInstance()

> **getInstance**\<`TArgs`\>(`tickerId`, `args`, `options?`): [`Ticker`](../../../interfaces/Ticker.md)\<`TArgs`\> \| `undefined`

Defined in: [src/tickers/decorators/RegisteredTickers.ts:107](https://github.com/DRincs-Productions/pixi-vn/blob/43f6f577a2dc95416c95d399f3371b5dbd45ca70/src/tickers/decorators/RegisteredTickers.ts#L107)

Get a ticker instance by the id.

## Type Parameters

### TArgs

`TArgs` *extends* [`TickerArgs`](../../../interfaces/TickerArgs.md)

## Parameters

### tickerId

`string`

The id of the ticker.

### args

`TArgs`

The arguments that you want to pass to the ticker.

### options?

#### canvasElementAliases?

`string`[]

#### duration?

`number`

#### id?

`string`

#### priority?

`UPDATE_PRIORITY`

## Returns

[`Ticker`](../../../interfaces/Ticker.md)\<`TArgs`\> \| `undefined`

The instance of the ticker
