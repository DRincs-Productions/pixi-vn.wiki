[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / ScissorMask

# Class: ScissorMask

Defined in: node\_modules/pixi.js/lib/rendering/mask/scissor/ScissorMask.d.ts:14

ScissorMask is an effect that applies a scissor mask to a container.
It restricts rendering to the area defined by the mask.
The mask is a Container that defines the area to be rendered.
The mask must be a Container that is not renderable or measurable.
This effect is used to create clipping regions in the rendering process.

## Advanced

## Implements

- [`Effect`](../interfaces/Effect.md)

## Constructors

### Constructor

> **new ScissorMask**(`mask`): `ScissorMask`

Defined in: node\_modules/pixi.js/lib/rendering/mask/scissor/ScissorMask.d.ts:18

#### Parameters

##### mask

[`Container`](Container.md)

#### Returns

`ScissorMask`

## Properties

### mask

> **mask**: [`Container`](Container.md)

Defined in: node\_modules/pixi.js/lib/rendering/mask/scissor/ScissorMask.d.ts:16

***

### pipe

> **pipe**: `string`

Defined in: node\_modules/pixi.js/lib/rendering/mask/scissor/ScissorMask.d.ts:17

#### Implementation of

[`Effect`](../interfaces/Effect.md).[`pipe`](../interfaces/Effect.md#pipe)

***

### priority

> **priority**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/mask/scissor/ScissorMask.d.ts:15

#### Implementation of

[`Effect`](../interfaces/Effect.md).[`priority`](../interfaces/Effect.md#priority)

## Methods

### addBounds()

> **addBounds**(`bounds`, `skipUpdateTransform?`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/mask/scissor/ScissorMask.d.ts:19

#### Parameters

##### bounds

[`Bounds`](Bounds.md)

##### skipUpdateTransform?

`boolean`

#### Returns

`void`

#### Implementation of

[`Effect`](../interfaces/Effect.md).[`addBounds`](../interfaces/Effect.md#addbounds)

***

### addLocalBounds()

> **addLocalBounds**(`bounds`, `localRoot`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/mask/scissor/ScissorMask.d.ts:20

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

Defined in: node\_modules/pixi.js/lib/rendering/mask/scissor/ScissorMask.d.ts:21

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

Defined in: node\_modules/pixi.js/lib/rendering/mask/scissor/ScissorMask.d.ts:23

#### Returns

`void`

#### Implementation of

[`Effect`](../interfaces/Effect.md).[`destroy`](../interfaces/Effect.md#destroy)

***

### reset()

> **reset**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/mask/scissor/ScissorMask.d.ts:22

#### Returns

`void`
