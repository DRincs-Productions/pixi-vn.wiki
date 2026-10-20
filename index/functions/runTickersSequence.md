[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / runTickersSequence

# Function: runTickersSequence()

> **runTickersSequence**\<`TArgs`\>(`alias`, `key`): `void`

Defined in: [src/tickers/index.ts:120](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/tickers/index.ts#L120)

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
