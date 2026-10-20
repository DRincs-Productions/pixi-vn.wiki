[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / tickerDecorator

# Function: tickerDecorator()

> **tickerDecorator**(`name?`): (`target`) => `void`

Defined in: [src/tickers/decorators/RegisteredTickers.ts:32](https://github.com/DRincs-Productions/pixi-vn/blob/febe30b69b05960b9b53c55c6afceea002ea5c27/src/tickers/decorators/RegisteredTickers.ts#L32)

Is a decorator that register a ticker in the game.
Is a required decorator for use the ticker in the game.
Thanks to this decoration the game has the possibility of updating the tickers to the latest modification and saving the game.

## Parameters

### name?

`string`

is th identifier of the label, by default is the name of the class

## Returns

(`target`) => `void`
