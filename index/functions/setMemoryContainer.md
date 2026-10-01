[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / setMemoryContainer

# Function: setMemoryContainer()

> **setMemoryContainer**\<`T`\>(`element`, `memory`, `options?`): `Promise`\<`void`\>

Defined in: [src/canvas/decorators/canvas-element-decorator.ts:84](https://github.com/DRincs-Productions/pixi-vn/blob/01c19cb44b4fa752732f57adb6dcaeb57137ec72/src/canvas/decorators/canvas-element-decorator.ts#L84)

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
