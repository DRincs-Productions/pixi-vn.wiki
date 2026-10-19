[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / drainCompleteOnStepEndQueue

# Function: drainCompleteOnStepEndQueue()

> **drainCompleteOnStepEndQueue**(): `object`

Defined in: [src/tickers/index.ts:551](https://github.com/DRincs-Productions/pixi-vn/blob/662a18eda36f740f0bb32fbcb4d8555e5b32342b/src/tickers/index.ts#L551)

Drains the `completeOnStepEnd` queue, returning what was in it. Used by `canvas/index.ts`'s
pre-continue handler, which used to reach into `CanvasManagerStatic._tickersToCompleteOnStepEnd`
directly - draining through this function keeps that state fully encapsulated in this module.

## Returns

`object`

### stepAlias

> **stepAlias**: `object`[]

### tikersIds

> **tikersIds**: `object`[]
