[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / cloneMaybeOffloaded

# Function: cloneMaybeOffloaded()

> **cloneMaybeOffloaded**\<`T`\>(`value`): `Promise`\<`T`\>

Defined in: [src/worker/offload.ts:47](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/worker/offload.ts#L47)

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
