[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / diffMaybeOffloaded

# Function: diffMaybeOffloaded()

> **diffMaybeOffloaded**(`before`, `after`): `Promise`\<`Difference`[]\>

Defined in: [src/worker/offload.ts:32](https://github.com/DRincs-Productions/pixi-vn/blob/f55707110b4a4bd56fb1c8547285a9aea26fda31/src/worker/offload.ts#L32)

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
