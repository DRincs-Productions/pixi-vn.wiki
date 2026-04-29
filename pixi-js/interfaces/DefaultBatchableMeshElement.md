[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / DefaultBatchableMeshElement

# Interface: DefaultBatchableMeshElement

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/DefaultBatcher.d.ts:45

Represents a batchable mesh element with default batch properties.

## Advanced

## Extends

- [`BatchableMeshElement`](BatchableMeshElement.md).[`DefaultBatchElements`](DefaultBatchElements.md)

## Properties

### attributeOffset

> **attributeOffset**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:181

The offset in the attribute buffer.

#### Inherited from

[`BatchableMeshElement`](BatchableMeshElement.md).[`attributeOffset`](BatchableMeshElement.md#attributeoffset)

***

### attributeSize

> **attributeSize**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:80

The size of the attribute data.

#### Inherited from

[`BatchableMeshElement`](BatchableMeshElement.md).[`attributeSize`](BatchableMeshElement.md#attributesize)

***

### batcherName

> **batcherName**: `string`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:60

The name of the batcher to use. Must be registered.

#### Inherited from

[`BatchableMeshElement`](BatchableMeshElement.md).[`batcherName`](BatchableMeshElement.md#batchername)

***

### blendMode

> **blendMode**: [`BLEND_MODES`](../type-aliases/BLEND_MODES.md)

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:70

The blend mode to be applied.

#### Inherited from

[`BatchableMeshElement`](BatchableMeshElement.md).[`blendMode`](BatchableMeshElement.md#blendmode)

***

### color

> **color**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/DefaultBatcher.d.ts:19

The color of the element that will be multiplied with the texture color.
This is typically represented as a 32-bit integer in RGBA format.

#### Inherited from

[`DefaultBatchElements`](DefaultBatchElements.md).[`color`](DefaultBatchElements.md#color)

***

### indexOffset

> **indexOffset**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:176

The offset in the index buffer.

#### Inherited from

[`BatchableMeshElement`](BatchableMeshElement.md).[`indexOffset`](BatchableMeshElement.md#indexoffset)

***

### indexSize

> **indexSize**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:75

The size of the index data.

#### Inherited from

[`BatchableMeshElement`](BatchableMeshElement.md).[`indexSize`](BatchableMeshElement.md#indexsize)

***

### indices

> **indices**: `number`[] \| `Uint16Array`\<`ArrayBufferLike`\> \| `Uint32Array`\<`ArrayBufferLike`\>

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:171

The indices of the mesh.

#### Inherited from

[`BatchableMeshElement`](BatchableMeshElement.md).[`indices`](BatchableMeshElement.md#indices)

***

### packAsQuad

> **packAsQuad**: `false`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:186

Indicates that this element should not be packed as a quad.

#### Inherited from

[`BatchableMeshElement`](BatchableMeshElement.md).[`packAsQuad`](BatchableMeshElement.md#packasquad)

***

### positions

> **positions**: `number`[] \| `Float32Array`\<`ArrayBufferLike`\>

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:166

The vertex positions of the mesh.

#### Inherited from

[`BatchableMeshElement`](BatchableMeshElement.md).[`positions`](BatchableMeshElement.md#positions)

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

[`BatchableMeshElement`](BatchableMeshElement.md).[`texture`](BatchableMeshElement.md#texture)

***

### topology

> **topology**: [`Topology`](../type-aliases/Topology.md)

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:85

The topology to be used for rendering.

#### Inherited from

[`BatchableMeshElement`](BatchableMeshElement.md).[`topology`](BatchableMeshElement.md#topology)

***

### transform

> **transform**: [`Matrix`](../classes/Matrix.md)

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/DefaultBatcher.d.ts:31

The transform matrix of the element.
This matrix represents the position, scale, rotation, and skew of the element.

#### Inherited from

[`DefaultBatchElements`](DefaultBatchElements.md).[`transform`](DefaultBatchElements.md#transform)

***

### uvs

> **uvs**: `number`[] \| `Float32Array`\<`ArrayBufferLike`\>

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:161

The UV coordinates of the mesh.

#### Inherited from

[`BatchableMeshElement`](BatchableMeshElement.md).[`uvs`](BatchableMeshElement.md#uvs)
