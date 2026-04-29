[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / BatchableQuadElement

# Interface: BatchableQuadElement

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:128

Represents a batchable quad element.

## Advanced

## Extends

- [`BatchableElement`](BatchableElement.md)

## Extended by

- [`DefaultBatchableQuadElement`](DefaultBatchableQuadElement.md)

## Properties

### attributeSize

> **attributeSize**: `4`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:138

The size of the attribute data for this quad element.

#### Overrides

[`BatchableElement`](BatchableElement.md).[`attributeSize`](BatchableElement.md#attributesize)

***

### batcherName

> **batcherName**: `string`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:60

The name of the batcher to use. Must be registered.

#### Inherited from

[`BatchableElement`](BatchableElement.md).[`batcherName`](BatchableElement.md#batchername)

***

### blendMode

> **blendMode**: [`BLEND_MODES`](../type-aliases/BLEND_MODES.md)

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:70

The blend mode to be applied.

#### Inherited from

[`BatchableElement`](BatchableElement.md).[`blendMode`](BatchableElement.md#blendmode)

***

### bounds

> **bounds**: [`BoundsData`](BoundsData.md)

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:148

The bounds data for this quad element.

***

### indexSize

> **indexSize**: `6`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:143

The size of the index data for this quad element.

#### Overrides

[`BatchableElement`](BatchableElement.md).[`indexSize`](BatchableElement.md#indexsize)

***

### packAsQuad

> **packAsQuad**: `true`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:133

Indicates that this element should be packed as a quad.

#### Overrides

[`BatchableElement`](BatchableElement.md).[`packAsQuad`](BatchableElement.md#packasquad)

***

### texture

> **texture**: [`Texture`](../classes/Texture.md)

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:65

The texture to be used for rendering.

#### Inherited from

[`BatchableElement`](BatchableElement.md).[`texture`](BatchableElement.md#texture)

***

### topology

> **topology**: [`Topology`](../type-aliases/Topology.md)

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:85

The topology to be used for rendering.

#### Inherited from

[`BatchableElement`](BatchableElement.md).[`topology`](BatchableElement.md#topology)
