[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / tickerDecorator

# Function: tickerDecorator()

> **tickerDecorator**(`name?`): (`target`) => `void`

Defined in: [src/canvas/tickers/decorators/RegisteredTickers.ts:32](https://github.com/DRincs-Productions/pixi-vn/blob/42740243bb158d7dd90787eac6f766a8866b6d14/src/canvas/tickers/decorators/RegisteredTickers.ts#L32)

Is a decorator that register a ticker in the game.
Is a required decorator for use the ticker in the game.
Thanks to this decoration the game has the possibility of updating the tickers to the latest modification and saving the game.

## Parameters

### name?

`string`

is th identifier of the label, by default is the name of the class

## Returns

(`target`) => `void`
