[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / Effect

# Interface: Effect

Defined in: node\_modules/pixi.js/lib/scene/container/Effect.d.ts:10

An effect that can be applied to a container. This is used to create effects such as filters/masks etc.

## Advanced

## Properties

### pipe

> **pipe**: `string`

Defined in: node\_modules/pixi.js/lib/scene/container/Effect.d.ts:11

***

### priority

> **priority**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Effect.d.ts:12

## Methods

### addBounds()?

> `optional` **addBounds**(`bounds`, `skipUpdateTransform?`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Effect.d.ts:13

#### Parameters

##### bounds

[`Bounds`](../classes/Bounds.md)

##### skipUpdateTransform?

`boolean`

#### Returns

`void`

***

### addLocalBounds()?

> `optional` **addLocalBounds**(`bounds`, `localRoot`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Effect.d.ts:14

#### Parameters

##### bounds

[`Bounds`](../classes/Bounds.md)

##### localRoot

[`Container`](../classes/Container.md)

#### Returns

`void`

***

### containsPoint()?

> `optional` **containsPoint**(`point`, `hitTestFn`): `boolean`

Defined in: node\_modules/pixi.js/lib/scene/container/Effect.d.ts:15

#### Parameters

##### point

[`PointData`](PointData.md)

##### hitTestFn

(`container`, `point`) => `boolean`

#### Returns

`boolean`

***

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Effect.d.ts:16

#### Returns

`void`
