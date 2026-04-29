[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / AlphaMask

# Class: AlphaMask

Defined in: node\_modules/pixi.js/lib/rendering/mask/alpha/AlphaMask.d.ts:16

AlphaMask is an effect that applies a mask to a container using a sprite texture.
By default, the red channel of the mask texture controls visibility. Set `channel` to `'alpha'`
to use the alpha channel instead, which is useful for masks defined by transparency.
The mask can be inverted, and non-sprite masks are rendered to a texture automatically.

## Advanced

## Implements

- [`Effect`](../interfaces/Effect.md)
- [`PoolItem`](../type-aliases/PoolItem.md)

## Constructors

### Constructor

> **new AlphaMask**(`options?`): `AlphaMask`

Defined in: node\_modules/pixi.js/lib/rendering/mask/alpha/AlphaMask.d.ts:24

#### Parameters

##### options?

###### mask

[`Container`](Container.md)

#### Returns

`AlphaMask`

## Properties

### channel

> **channel**: [`MaskChannel`](../type-aliases/MaskChannel.md)

Defined in: node\_modules/pixi.js/lib/rendering/mask/alpha/AlphaMask.d.ts:21

***

### inverse

> **inverse**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/mask/alpha/AlphaMask.d.ts:20

***

### mask

> **mask**: [`Container`](Container.md)

Defined in: node\_modules/pixi.js/lib/rendering/mask/alpha/AlphaMask.d.ts:19

***

### pipe

> **pipe**: `string`

Defined in: node\_modules/pixi.js/lib/rendering/mask/alpha/AlphaMask.d.ts:22

#### Implementation of

[`Effect`](../interfaces/Effect.md).[`pipe`](../interfaces/Effect.md#pipe)

***

### priority

> **priority**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/mask/alpha/AlphaMask.d.ts:18

#### Implementation of

[`Effect`](../interfaces/Effect.md).[`priority`](../interfaces/Effect.md#priority)

***

### renderMaskToTexture

> **renderMaskToTexture**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/mask/alpha/AlphaMask.d.ts:23

***

### extension

> `static` **extension**: [`ExtensionMetadata`](../type-aliases/ExtensionMetadata.md)

Defined in: node\_modules/pixi.js/lib/rendering/mask/alpha/AlphaMask.d.ts:17

## Methods

### addBounds()

> **addBounds**(`bounds`, `skipUpdateTransform?`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/mask/alpha/AlphaMask.d.ts:29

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

Defined in: node\_modules/pixi.js/lib/rendering/mask/alpha/AlphaMask.d.ts:30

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

Defined in: node\_modules/pixi.js/lib/rendering/mask/alpha/AlphaMask.d.ts:31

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

Defined in: node\_modules/pixi.js/lib/rendering/mask/alpha/AlphaMask.d.ts:32

#### Returns

`void`

#### Implementation of

[`Effect`](../interfaces/Effect.md).[`destroy`](../interfaces/Effect.md#destroy)

***

### init()

> **init**(`mask`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/mask/alpha/AlphaMask.d.ts:27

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

Defined in: node\_modules/pixi.js/lib/rendering/mask/alpha/AlphaMask.d.ts:28

#### Returns

`void`

#### Implementation of

`PoolItem.reset`

***

### test()

> `static` **test**(`mask`): `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/mask/alpha/AlphaMask.d.ts:33

#### Parameters

##### mask

`any`

#### Returns

`boolean`
