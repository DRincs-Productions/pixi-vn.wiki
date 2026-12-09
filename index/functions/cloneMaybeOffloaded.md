[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / cloneMaybeOffloaded

# Function: cloneMaybeOffloaded()

> **cloneMaybeOffloaded**\<`T`\>(`value`): `Promise`\<`T`\>

Defined in: [src/worker/offload.ts:47](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/worker/offload.ts#L47)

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
