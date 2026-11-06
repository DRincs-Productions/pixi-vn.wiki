[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / removeTicker

# Function: removeTicker()

> **removeTicker**(`tickerId`, `options?`): `void`

Defined in: [src/tickers/index.ts:334](https://github.com/DRincs-Productions/pixi-vn/blob/a271a0f2a35e2155f1180e6c0914dffe71bc855f/src/tickers/index.ts#L334)

Removes one or more tickers by id, with an extra `stopTicker` option beyond what
[tickers](../variables/tickers.md).remove exposes - kept as its own named export for `CanvasManager`'s deprecated
`removeTicker(tickerId, options)` flat method, which historically supported it.

## Parameters

### tickerId

`string` \| `string`[]

### options?

#### stopTicker?

`boolean`

## Returns

`void`
