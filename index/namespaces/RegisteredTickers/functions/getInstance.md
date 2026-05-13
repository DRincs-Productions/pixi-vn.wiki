[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [RegisteredTickers](../index.md) / getInstance

# Function: getInstance()

> **getInstance**\<`TArgs`\>(`tickerId`, `args`, `options?`): [`Ticker`](../../../interfaces/Ticker.md)\<`TArgs`\> \| `undefined`

Defined in: [src/canvas/tickers/decorators/RegisteredTickers.ts:107](https://github.com/DRincs-Productions/pixi-vn/blob/13d0bb23333eae9222039d18dd7c402a0e08b2a9/src/canvas/tickers/decorators/RegisteredTickers.ts#L107)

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

[`UPDATE_PRIORITY`](../../../../pixi-js/enumerations/UPDATE_PRIORITY.md)

## Returns

[`Ticker`](../../../interfaces/Ticker.md)\<`TArgs`\> \| `undefined`

The instance of the ticker
