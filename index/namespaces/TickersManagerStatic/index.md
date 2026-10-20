[**@drincs/pixi-vn**](../../../index.md)

***

[@drincs/pixi-vn](../../../modules.md) / [index](../../index.md) / TickersManagerStatic

# TickersManagerStatic

Static, module-scoped ticker bookkeeping - moved out of `CanvasManagerStatic` (formerly
`CanvasManagerStatic`'s "Edit Tickers Methods" section) so the `tickers` module can own its own
state without importing `@drincs/pixi-vn/canvas`.

## Variables

- [\_currentTickers](variables/currentTickers.md)
- [\_currentTickersSequence](variables/currentTickersSequence.md)
- [\_currentTickersTimeouts](variables/currentTickersTimeouts.md)
- [\_tickersToCompleteOnStepEnd](variables/tickersToCompleteOnStepEnd.md)

## Functions

- [addTickerTimeoutInfo](functions/addTickerTimeoutInfo.md)
- [currentTickersSequence](functions/currentTickersSequence.md)
- [currentTickersWithoutCreatedBySteps](functions/currentTickersWithoutCreatedBySteps.md)
- [generateTickerId](functions/generateTickerId.md)
- [removeTickerTimeout](functions/removeTickerTimeout.md)
- [removeTickerTimeoutInfo](functions/removeTickerTimeoutInfo.md)
- [removeTickerTimeoutsByAlias](functions/removeTickerTimeoutsByAlias.md)
