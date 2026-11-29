[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / cloneMaybeOffloaded

# Function: cloneMaybeOffloaded()

> **cloneMaybeOffloaded**\<`T`\>(`value`): `Promise`\<`T`\>

Defined in: [src/worker/offload.ts:47](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/worker/offload.ts#L47)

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
