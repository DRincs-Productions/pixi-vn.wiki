[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / runTickersSequence

# Function: runTickersSequence()

> **runTickersSequence**\<`TArgs`\>(`alias`, `key`): `void`

Defined in: [src/tickers/index.ts:95](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/tickers/index.ts#L95)

Runs (or resumes) a single step of a ticker sequence. Ticker sequences can no longer be created
through the public API (`tickers.addSequence` was removed in v1.10.0), but saves can still contain
them: exported (beyond the [tickers](../variables/tickers.md) public surface) because `CanvasManager.restore()`
reconstructs them from the serialized `tickersSteps` save data.

## Type Parameters

### TArgs

`TArgs` *extends* [`TickerArgs`](../interfaces/TickerArgs.md)

## Parameters

### alias

`string`

### key

`string`

## Returns

`void`
