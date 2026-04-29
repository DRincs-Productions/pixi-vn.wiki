[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / DefaultBatchableQuadElement

# Interface: DefaultBatchableQuadElement

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/DefaultBatcher.d.ts:38

Represents a batchable quad element with default batch properties.

## Advanced

## Extends

- [`BatchableQuadElement`](BatchableQuadElement.md).[`DefaultBatchElements`](DefaultBatchElements.md)

## Properties

### attributeSize

> **attributeSize**: `4`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:138

The size of the attribute data for this quad element.

#### Inherited from

[`BatchableQuadElement`](BatchableQuadElement.md).[`attributeSize`](BatchableQuadElement.md#attributesize)

***

### batcherName

> **batcherName**: `string`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:60

The name of the batcher to use. Must be registered.

#### Inherited from

[`BatchableQuadElement`](BatchableQuadElement.md).[`batcherName`](BatchableQuadElement.md#batchername)

***

### blendMode

> **blendMode**: [`BLEND_MODES`](../type-aliases/BLEND_MODES.md)

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:70

The blend mode to be applied.

#### Inherited from

[`BatchableQuadElement`](BatchableQuadElement.md).[`blendMode`](BatchableQuadElement.md#blendmode)

***

### bounds

> **bounds**: [`BoundsData`](BoundsData.md)

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:148

The bounds data for this quad element.

#### Inherited from

[`BatchableQuadElement`](BatchableQuadElement.md).[`bounds`](BatchableQuadElement.md#bounds)

***

### color

> **color**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/DefaultBatcher.d.ts:19

The color of the element that will be multiplied with the texture color.
This is typically represented as a 32-bit integer in RGBA format.

#### Inherited from

[`DefaultBatchElements`](DefaultBatchElements.md).[`color`](DefaultBatchElements.md#color)

***

### indexSize

> **indexSize**: `6`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:143

The size of the index data for this quad element.

#### Inherited from

[`BatchableQuadElement`](BatchableQuadElement.md).[`indexSize`](BatchableQuadElement.md#indexsize)

***

### packAsQuad

> **packAsQuad**: `true`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:133

Indicates that this element should be packed as a quad.

#### Inherited from

[`BatchableQuadElement`](BatchableQuadElement.md).[`packAsQuad`](BatchableQuadElement.md#packasquad)

***

### roundPixels

> **roundPixels**: `0` \| `1`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/DefaultBatcher.d.ts:26

Determines whether the element should be rounded to the nearest pixel.
- 0: No rounding (default)
- 1: Round to nearest pixel
This can help with visual consistency, especially for pixel art styles.

#### Inherited from

[`DefaultBatchElements`](DefaultBatchElements.md).[`roundPixels`](DefaultBatchElements.md#roundpixels)

***

### texture

> **texture**: [`Texture`](../classes/Texture.md)

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:65

The texture to be used for rendering.

#### Inherited from

[`BatchableQuadElement`](BatchableQuadElement.md).[`texture`](BatchableQuadElement.md#texture)

***

### topology

> **topology**: [`Topology`](../type-aliases/Topology.md)

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:85

The topology to be used for rendering.

#### Inherited from

[`BatchableQuadElement`](BatchableQuadElement.md).[`topology`](BatchableQuadElement.md#topology)

***

### transform

> **transform**: [`Matrix`](../classes/Matrix.md)

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/DefaultBatcher.d.ts:31

The transform matrix of the element.
This matrix represents the position, scale, rotation, and skew of the element.

#### Inherited from

[`DefaultBatchElements`](DefaultBatchElements.md).[`transform`](DefaultBatchElements.md#transform)
