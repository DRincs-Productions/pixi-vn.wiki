[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / drainCompleteOnStepEndQueue

# Function: drainCompleteOnStepEndQueue()

> **drainCompleteOnStepEndQueue**(): `object`

Defined in: [src/tickers/index.ts:532](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/tickers/index.ts#L532)

Drains the `completeOnStepEnd` queue, returning what was in it. Used by `canvas/index.ts`'s
pre-continue handler, which used to reach into `CanvasManagerStatic._tickersToCompleteOnStepEnd`
directly - draining through this function keeps that state fully encapsulated in this module.

## Returns

`object`

### stepAlias

> **stepAlias**: `object`[]

### tikersIds

> **tikersIds**: `object`[]
