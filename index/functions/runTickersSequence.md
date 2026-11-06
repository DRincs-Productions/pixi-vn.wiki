[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / runTickersSequence

# Function: runTickersSequence()

> **runTickersSequence**\<`TArgs`\>(`alias`, `key`): `void`

Defined in: [src/tickers/index.ts:120](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/tickers/index.ts#L120)

Runs (or resumes) a single step of a ticker sequence. Exported (beyond the [tickers](../variables/tickers.md) public
surface) because `CanvasManager.restore()` reconstructs sequences from serialized save data at a
lower level than addSequence operates at.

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
