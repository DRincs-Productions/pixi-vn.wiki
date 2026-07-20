[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [RegisteredTickers](../index.md) / getInstance

# Function: getInstance()

> **getInstance**\<`TArgs`\>(`tickerId`, `args`, `options?`): [`Ticker`](../../../interfaces/Ticker.md)\<`TArgs`\> \| `undefined`

Defined in: [src/canvas/tickers/decorators/RegisteredTickers.ts:107](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/canvas/tickers/decorators/RegisteredTickers.ts#L107)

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
