[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / BatchableElement

# Interface: BatchableElement

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:55

Represents an element that can be batched for rendering.

## Advanced

## Extended by

- [`BatchableQuadElement`](BatchableQuadElement.md)
- [`BatchableMeshElement`](BatchableMeshElement.md)

## Properties

### attributeSize

> **attributeSize**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:80

The size of the attribute data.

***

### batcherName

> **batcherName**: `string`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:60

The name of the batcher to use. Must be registered.

***

### blendMode

> **blendMode**: [`BLEND_MODES`](../type-aliases/BLEND_MODES.md)

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:70

The blend mode to be applied.

***

### indexSize

> **indexSize**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:75

The size of the index data.

***

### packAsQuad

> **packAsQuad**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:90

Whether the element should be packed as a quad for better performance.

***

### texture

> **texture**: [`Texture`](../classes/Texture.md)

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:65

The texture to be used for rendering.

***

### topology

> **topology**: [`Topology`](../type-aliases/Topology.md)

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:85

The topology to be used for rendering.
