[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / StencilMask

# Class: StencilMask

Defined in: node\_modules/pixi.js/lib/rendering/mask/stencil/StencilMask.d.ts:15

A mask that uses the stencil buffer to clip the rendering of a container.
This is useful for complex masks that cannot be achieved with simple shapes.
It is more performant than using a `Graphics` mask, but requires WebGL support.
It is also useful for masking with `Container` objects that have complex shapes.

## Advanced

## Implements

- [`Effect`](../interfaces/Effect.md)
- [`PoolItem`](../type-aliases/PoolItem.md)

## Constructors

### Constructor

> **new StencilMask**(`options`): `StencilMask`

Defined in: node\_modules/pixi.js/lib/rendering/mask/stencil/StencilMask.d.ts:20

#### Parameters

##### options

###### mask

[`Container`](Container.md)

#### Returns

`StencilMask`

## Properties

### mask

> **mask**: [`Container`](Container.md)

Defined in: node\_modules/pixi.js/lib/rendering/mask/stencil/StencilMask.d.ts:18

***

### pipe

> **pipe**: `string`

Defined in: node\_modules/pixi.js/lib/rendering/mask/stencil/StencilMask.d.ts:19

#### Implementation of

[`Effect`](../interfaces/Effect.md).[`pipe`](../interfaces/Effect.md#pipe)

***

### priority

> **priority**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/mask/stencil/StencilMask.d.ts:17

#### Implementation of

[`Effect`](../interfaces/Effect.md).[`priority`](../interfaces/Effect.md#priority)

***

### extension

> `static` **extension**: [`ExtensionMetadata`](../type-aliases/ExtensionMetadata.md)

Defined in: node\_modules/pixi.js/lib/rendering/mask/stencil/StencilMask.d.ts:16

## Methods

### addBounds()

> **addBounds**(`bounds`, `skipUpdateTransform`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/mask/stencil/StencilMask.d.ts:25

#### Parameters

##### bounds

[`Bounds`](Bounds.md)

##### skipUpdateTransform

`boolean`

#### Returns

`void`

#### Implementation of

[`Effect`](../interfaces/Effect.md).[`addBounds`](../interfaces/Effect.md#addbounds)

***

### addLocalBounds()

> **addLocalBounds**(`bounds`, `localRoot`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/mask/stencil/StencilMask.d.ts:26

#### Parameters

##### bounds

[`Bounds`](Bounds.md)

##### localRoot

[`Container`](Container.md)

#### Returns

`void`

#### Implementation of

[`Effect`](../interfaces/Effect.md).[`addLocalBounds`](../interfaces/Effect.md#addlocalbounds)

***

### containsPoint()

> **containsPoint**(`point`, `hitTestFn`): `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/mask/stencil/StencilMask.d.ts:27

#### Parameters

##### point

[`Point`](Point.md)

##### hitTestFn

(`container`, `point`) => `boolean`

#### Returns

`boolean`

#### Implementation of

[`Effect`](../interfaces/Effect.md).[`containsPoint`](../interfaces/Effect.md#containspoint)

***

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/mask/stencil/StencilMask.d.ts:28

#### Returns

`void`

#### Implementation of

[`Effect`](../interfaces/Effect.md).[`destroy`](../interfaces/Effect.md#destroy)

***

### init()

> **init**(`mask`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/mask/stencil/StencilMask.d.ts:23

#### Parameters

##### mask

[`Container`](Container.md)

#### Returns

`void`

#### Implementation of

`PoolItem.init`

***

### reset()

> **reset**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/mask/stencil/StencilMask.d.ts:24

#### Returns

`void`

#### Implementation of

`PoolItem.reset`

***

### test()

> `static` **test**(`mask`): `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/mask/stencil/StencilMask.d.ts:29

#### Parameters

##### mask

`any`

#### Returns

`boolean`
