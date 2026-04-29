[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / BatchableSprite

# Class: BatchableSprite

Defined in: node\_modules/pixi.js/lib/scene/sprite/BatchableSprite.d.ts:13

**`Internal`**

A batchable sprite object.

## Extended by

- [`BatchableHTMLText`](BatchableHTMLText.md)
- [`BatchableText`](BatchableText.md)

## Implements

- [`DefaultBatchableQuadElement`](../interfaces/DefaultBatchableQuadElement.md)
- [`GPUData`](../interfaces/GPUData.md)

## Constructors

### Constructor

> **new BatchableSprite**(): `BatchableSprite`

#### Returns

`BatchableSprite`

## Properties

### attributeSize

> `readonly` **attributeSize**: `4` = `4`

Defined in: node\_modules/pixi.js/lib/scene/sprite/BatchableSprite.d.ts:16

The size of the attribute data for this quad element.

#### Implementation of

[`DefaultBatchableQuadElement`](../interfaces/DefaultBatchableQuadElement.md).[`attributeSize`](../interfaces/DefaultBatchableQuadElement.md#attributesize)

***

### batcherName

> **batcherName**: `string`

Defined in: node\_modules/pixi.js/lib/scene/sprite/BatchableSprite.d.ts:14

The name of the batcher to use. Must be registered.

#### Implementation of

[`DefaultBatchableQuadElement`](../interfaces/DefaultBatchableQuadElement.md).[`batcherName`](../interfaces/DefaultBatchableQuadElement.md#batchername)

***

### bounds

> **bounds**: [`BoundsData`](../interfaces/BoundsData.md)

Defined in: node\_modules/pixi.js/lib/scene/sprite/BatchableSprite.d.ts:22

The bounds data for this quad element.

#### Implementation of

[`DefaultBatchableQuadElement`](../interfaces/DefaultBatchableQuadElement.md).[`bounds`](../interfaces/DefaultBatchableQuadElement.md#bounds)

***

### indexSize

> `readonly` **indexSize**: `6` = `6`

Defined in: node\_modules/pixi.js/lib/scene/sprite/BatchableSprite.d.ts:17

The size of the index data for this quad element.

#### Implementation of

[`DefaultBatchableQuadElement`](../interfaces/DefaultBatchableQuadElement.md).[`indexSize`](../interfaces/DefaultBatchableQuadElement.md#indexsize)

***

### packAsQuad

> `readonly` **packAsQuad**: `true` = `true`

Defined in: node\_modules/pixi.js/lib/scene/sprite/BatchableSprite.d.ts:18

Indicates that this element should be packed as a quad.

#### Implementation of

[`DefaultBatchableQuadElement`](../interfaces/DefaultBatchableQuadElement.md).[`packAsQuad`](../interfaces/DefaultBatchableQuadElement.md#packasquad)

***

### renderable

> **renderable**: [`Container`](Container.md)

Defined in: node\_modules/pixi.js/lib/scene/sprite/BatchableSprite.d.ts:20

***

### roundPixels

> **roundPixels**: `0` \| `1`

Defined in: node\_modules/pixi.js/lib/scene/sprite/BatchableSprite.d.ts:23

Determines whether the element should be rounded to the nearest pixel.
- 0: No rounding (default)
- 1: Round to nearest pixel
This can help with visual consistency, especially for pixel art styles.

#### Implementation of

[`DefaultBatchableQuadElement`](../interfaces/DefaultBatchableQuadElement.md).[`roundPixels`](../interfaces/DefaultBatchableQuadElement.md#roundpixels)

***

### texture

> **texture**: [`Texture`](Texture.md)

Defined in: node\_modules/pixi.js/lib/scene/sprite/BatchableSprite.d.ts:21

The texture to be used for rendering.

#### Implementation of

[`DefaultBatchableQuadElement`](../interfaces/DefaultBatchableQuadElement.md).[`texture`](../interfaces/DefaultBatchableQuadElement.md#texture)

***

### topology

> **topology**: [`Topology`](../type-aliases/Topology.md)

Defined in: node\_modules/pixi.js/lib/scene/sprite/BatchableSprite.d.ts:15

The topology to be used for rendering.

#### Implementation of

[`DefaultBatchableQuadElement`](../interfaces/DefaultBatchableQuadElement.md).[`topology`](../interfaces/DefaultBatchableQuadElement.md#topology)

***

### transform

> **transform**: [`Matrix`](Matrix.md)

Defined in: node\_modules/pixi.js/lib/scene/sprite/BatchableSprite.d.ts:19

The transform matrix of the element.
This matrix represents the position, scale, rotation, and skew of the element.

#### Implementation of

[`DefaultBatchableQuadElement`](../interfaces/DefaultBatchableQuadElement.md).[`transform`](../interfaces/DefaultBatchableQuadElement.md#transform)

## Accessors

### blendMode

#### Get Signature

> **get** **blendMode**(): [`BLEND_MODES`](../type-aliases/BLEND_MODES.md)

Defined in: node\_modules/pixi.js/lib/scene/sprite/BatchableSprite.d.ts:29

The blend mode to be applied.

##### Returns

[`BLEND_MODES`](../type-aliases/BLEND_MODES.md)

The blend mode to be applied.

#### Implementation of

[`DefaultBatchableQuadElement`](../interfaces/DefaultBatchableQuadElement.md).[`blendMode`](../interfaces/DefaultBatchableQuadElement.md#blendmode)

***

### color

#### Get Signature

> **get** **color**(): `number`

Defined in: node\_modules/pixi.js/lib/scene/sprite/BatchableSprite.d.ts:30

The color of the element that will be multiplied with the texture color.
This is typically represented as a 32-bit integer in RGBA format.

##### Returns

`number`

The color of the element that will be multiplied with the texture color.
This is typically represented as a 32-bit integer in RGBA format.

#### Implementation of

[`DefaultBatchableQuadElement`](../interfaces/DefaultBatchableQuadElement.md).[`color`](../interfaces/DefaultBatchableQuadElement.md#color)

## Methods

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/sprite/BatchableSprite.d.ts:32

#### Returns

`void`

#### Implementation of

[`GPUData`](../interfaces/GPUData.md).[`destroy`](../interfaces/GPUData.md#destroy)

***

### reset()

> **reset**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/sprite/BatchableSprite.d.ts:31

#### Returns

`void`
