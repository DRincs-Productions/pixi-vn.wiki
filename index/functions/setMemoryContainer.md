[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / setMemoryContainer

# Function: setMemoryContainer()

> **setMemoryContainer**\<`T`\>(`element`, `memory`, `options?`): `Promise`\<`void`\>

Defined in: [src/canvas/decorators/canvas-element-decorator.ts:69](https://github.com/DRincs-Productions/pixi-vn/blob/5e0d54c95bb348c9641872531a9c74bf6144c042/src/canvas/decorators/canvas-element-decorator.ts#L69)

## Type Parameters

### T

`T` *extends* [`Container`](../../pixi-js/classes/Container.md)\<[`ContainerChild`](../../pixi-js/type-aliases/ContainerChild.md)\>

## Parameters

### element

[`Container`](../../pixi-js/classes/Container.md)\<[`ContainerChild`](../../pixi-js/type-aliases/ContainerChild.md)\> \| `T`

### memory

\{ \} \| [`ContainerOptions`](../../pixi-js/interfaces/ContainerOptions.md)\<[`ContainerChild`](../../pixi-js/type-aliases/ContainerChild.md)\>

### options?

#### end?

() => `void` \| `Promise`\<`void`\>

#### ignoreScale?

`boolean`

## Returns

`Promise`\<`void`\>
