[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / cloneMaybeOffloaded

# Function: cloneMaybeOffloaded()

> **cloneMaybeOffloaded**\<`T`\>(`value`): `Promise`\<`T`\>

Defined in: [src/worker/offload.ts:47](https://github.com/DRincs-Productions/pixi-vn/blob/4b8909bd13b1cc1fa7efb0238c44a5af3767e61f/src/worker/offload.ts#L47)

Deep-clones `value` (matching `createExportableElement`'s JSON-round-trip semantics), via the
registered game worker if available, falling back to the main thread otherwise.

## Type Parameters

### T

`T` *extends* `object`

## Parameters

### value

`T`

## Returns

`Promise`\<`T`\>
