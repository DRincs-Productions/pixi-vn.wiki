[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / ColorMask

# Class: ColorMask

Defined in: node\_modules/pixi.js/lib/rendering/mask/color/ColorMask.d.ts:11

The ColorMask effect allows you to apply a color mask to the rendering process.
This can be useful for selectively rendering certain colors or for creating
effects based on color values.

## Advanced

## Implements

- [`Effect`](../interfaces/Effect.md)
- [`PoolItem`](../type-aliases/PoolItem.md)

## Constructors

### Constructor

> **new ColorMask**(`options`): `ColorMask`

Defined in: node\_modules/pixi.js/lib/rendering/mask/color/ColorMask.d.ts:16

#### Parameters

##### options

###### mask

`number`

#### Returns

`ColorMask`

## Properties

### mask

> **mask**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/mask/color/ColorMask.d.ts:14

***

### pipe

> **pipe**: `string`

Defined in: node\_modules/pixi.js/lib/rendering/mask/color/ColorMask.d.ts:15

#### Implementation of

[`Effect`](../interfaces/Effect.md).[`pipe`](../interfaces/Effect.md#pipe)

***

### priority

> **priority**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/mask/color/ColorMask.d.ts:13

#### Implementation of

[`Effect`](../interfaces/Effect.md).[`priority`](../interfaces/Effect.md#priority)

***

### extension

> `static` **extension**: [`ExtensionMetadata`](../type-aliases/ExtensionMetadata.md)

Defined in: node\_modules/pixi.js/lib/rendering/mask/color/ColorMask.d.ts:12

## Methods

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/mask/color/ColorMask.d.ts:20

#### Returns

`void`

#### Implementation of

[`Effect`](../interfaces/Effect.md).[`destroy`](../interfaces/Effect.md#destroy)

***

### init()

> **init**(`mask`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/mask/color/ColorMask.d.ts:19

#### Parameters

##### mask

`number`

#### Returns

`void`

#### Implementation of

`PoolItem.init`

***

### test()

> `static` **test**(`mask`): `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/mask/color/ColorMask.d.ts:21

#### Parameters

##### mask

`any`

#### Returns

`boolean`
