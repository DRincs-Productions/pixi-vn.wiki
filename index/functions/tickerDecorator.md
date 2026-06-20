[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / tickerDecorator

# Function: tickerDecorator()

> **tickerDecorator**(`name?`): (`target`) => `void`

Defined in: [src/canvas/tickers/decorators/RegisteredTickers.ts:32](https://github.com/DRincs-Productions/pixi-vn/blob/7ee33ff7070f223cf2f8dba4fdd65ca469cc8bef/src/canvas/tickers/decorators/RegisteredTickers.ts#L32)

Is a decorator that register a ticker in the game.
Is a required decorator for use the ticker in the game.
Thanks to this decoration the game has the possibility of updating the tickers to the latest modification and saving the game.

## Parameters

### name?

`string`

is th identifier of the label, by default is the name of the class

## Returns

(`target`) => `void`
