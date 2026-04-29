[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / BatchableMeshElement

# Interface: BatchableMeshElement

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:156

Represents a batchable mesh element.

## Advanced

## Extends

- [`BatchableElement`](BatchableElement.md)

## Extended by

- [`DefaultBatchableMeshElement`](DefaultBatchableMeshElement.md)

## Properties

### attributeOffset

> **attributeOffset**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:181

The offset in the attribute buffer.

***

### attributeSize

> **attributeSize**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:80

The size of the attribute data.

#### Inherited from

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

### indexOffset

> **indexOffset**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:176

The offset in the index buffer.

***

### indexSize

> **indexSize**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:75

The size of the index data.

#### Inherited from

[`BatchableElement`](BatchableElement.md).[`indexSize`](BatchableElement.md#indexsize)

***

### indices

> **indices**: `number`[] \| `Uint16Array`\<`ArrayBufferLike`\> \| `Uint32Array`\<`ArrayBufferLike`\>

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:171

The indices of the mesh.

***

### packAsQuad

> **packAsQuad**: `false`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:186

Indicates that this element should not be packed as a quad.

#### Overrides

[`BatchableElement`](BatchableElement.md).[`packAsQuad`](BatchableElement.md#packasquad)

***

### positions

> **positions**: `number`[] \| `Float32Array`\<`ArrayBufferLike`\>

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:166

The vertex positions of the mesh.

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

***

### uvs

> **uvs**: `number`[] \| `Float32Array`\<`ArrayBufferLike`\>

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:161

The UV coordinates of the mesh.
