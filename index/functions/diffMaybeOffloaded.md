[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / diffMaybeOffloaded

# Function: diffMaybeOffloaded()

> **diffMaybeOffloaded**(`before`, `after`): `Promise`\<`Difference`[]\>

Defined in: [src/worker/offload.ts:32](https://github.com/DRincs-Productions/pixi-vn/blob/43f6f577a2dc95416c95d399f3371b5dbd45ca70/src/worker/offload.ts#L32)

Computes the difference between `before` and `after`, via the registered game worker if
available, falling back to the main thread otherwise. Mirrors
[restoreDiffMaybeOffloaded](restoreDiffMaybeOffloaded.md) - same worker, opposite direction.

## Parameters

### before

`object`

### after

`object`

## Returns

`Promise`\<`Difference`[]\>
