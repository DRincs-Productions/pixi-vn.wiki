[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / drainCompleteOnStepEndQueue

# Function: drainCompleteOnStepEndQueue()

> **drainCompleteOnStepEndQueue**(): `object`

Defined in: [src/tickers/index.ts:551](https://github.com/DRincs-Productions/pixi-vn/blob/a271a0f2a35e2155f1180e6c0914dffe71bc855f/src/tickers/index.ts#L551)

Drains the `completeOnStepEnd` queue, returning what was in it. Used by `canvas/index.ts`'s
pre-continue handler, which used to reach into `CanvasManagerStatic._tickersToCompleteOnStepEnd`
directly - draining through this function keeps that state fully encapsulated in this module.

## Returns

`object`

### stepAlias

> **stepAlias**: `object`[]

### tikersIds

> **tikersIds**: `object`[]
