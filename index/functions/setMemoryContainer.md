[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / setMemoryContainer

# Function: setMemoryContainer()

> **setMemoryContainer**\<`T`\>(`element`, `memory`, `options?`): `Promise`\<`void`\>

Defined in: [src/canvas/decorators/canvas-element-decorator.ts:84](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/canvas/decorators/canvas-element-decorator.ts#L84)

## Type Parameters

### T

`T` *extends* `Container`\<`ContainerChild`\>

## Parameters

### element

`Container`\<`ContainerChild`\> \| `T`

### memory

\{ \} \| `Partial`\<[`ContainerMemory`](../interfaces/ContainerMemory.md)\<[`ContainerChild`](../type-aliases/ContainerChild.md)\>\>

### options?

#### end?

() => `void` \| `Promise`\<`void`\>

#### ignoreScale?

`boolean`

## Returns

`Promise`\<`void`\>
