[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / removeTicker

# Function: removeTicker()

> **removeTicker**(`tickerId`, `options?`): `void`

Defined in: [src/tickers/index.ts:334](https://github.com/DRincs-Productions/pixi-vn/blob/febe30b69b05960b9b53c55c6afceea002ea5c27/src/tickers/index.ts#L334)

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
