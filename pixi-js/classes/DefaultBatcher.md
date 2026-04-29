[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / DefaultBatcher

# Class: DefaultBatcher

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/DefaultBatcher.d.ts:56

The default batcher is used to batch quads and meshes. This batcher will batch the following elements:
- tints
- roundPixels
- texture
- transform

## Advanced

## Extends

- [`Batcher`](Batcher.md)

## Constructors

### Constructor

> **new DefaultBatcher**(`options`): `DefaultBatcher`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/DefaultBatcher.d.ts:67

#### Parameters

##### options

[`BatcherOptions`](../interfaces/BatcherOptions.md)

#### Returns

`DefaultBatcher`

#### Overrides

[`Batcher`](Batcher.md).[`constructor`](Batcher.md#constructor)

## Properties

### attributeBuffer

> **attributeBuffer**: [`ViewableBuffer`](ViewableBuffer.md)

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:212

The buffer containing attribute data for all elements in the batch.

#### Inherited from

[`Batcher`](Batcher.md).[`attributeBuffer`](Batcher.md#attributebuffer)

***

### attributeSize

> **attributeSize**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:216

The current size of the attribute data in the batch.

#### Inherited from

[`Batcher`](Batcher.md).[`attributeSize`](Batcher.md#attributesize)

***

### batches

> **batches**: [`Batch`](Batch.md)[]

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:228

An array of all batches created during the current rendering process.

#### Inherited from

[`Batcher`](Batcher.md).[`batches`](Batcher.md#batches)

***

### batchIndex

> **batchIndex**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:226

The current index of the batch being processed.

#### Inherited from

[`Batcher`](Batcher.md).[`batchIndex`](Batcher.md#batchindex)

***

### dirty

> **dirty**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:224

Indicates whether the batch data has been modified and needs updating.

#### Inherited from

[`Batcher`](Batcher.md).[`dirty`](Batcher.md#dirty)

***

### elementSize

> **elementSize**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:220

The total number of elements currently in the batch.

#### Inherited from

[`Batcher`](Batcher.md).[`elementSize`](Batcher.md#elementsize)

***

### elementStart

> **elementStart**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:222

The starting index of elements in the current batch.

#### Inherited from

[`Batcher`](Batcher.md).[`elementStart`](Batcher.md#elementstart)

***

### geometry

> **geometry**: [`BatchGeometry`](BatchGeometry.md)

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/DefaultBatcher.d.ts:62

The geometry used by this batcher. Must be implemented by subclasses.

#### Overrides

[`Batcher`](Batcher.md).[`geometry`](Batcher.md#geometry)

***

### indexBuffer

> **indexBuffer**: [`IndexBufferArray`](../type-aliases/IndexBufferArray.md)

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:214

The buffer containing index data for all elements in the batch.

#### Inherited from

[`Batcher`](Batcher.md).[`indexBuffer`](Batcher.md#indexbuffer)

***

### indexSize

> **indexSize**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:218

The current size of the index data in the batch.

#### Inherited from

[`Batcher`](Batcher.md).[`indexSize`](Batcher.md#indexsize)

***

### maxTextures

> `readonly` **maxTextures**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:233

The maximum number of textures per batch.

#### Inherited from

[`Batcher`](Batcher.md).[`maxTextures`](Batcher.md#maxtextures)

***

### name

> **name**: `"default"`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/DefaultBatcher.d.ts:64

The name of the batcher. Must be implemented by subclasses.

#### Overrides

[`Batcher`](Batcher.md).[`name`](Batcher.md#name)

***

### shader

> **shader**: [`DefaultShader`](DefaultShader.md)

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/DefaultBatcher.d.ts:63

The shader used by this batcher. Must be implemented by subclasses.
this can be shared by multiple batchers of the same type.

#### Overrides

[`Batcher`](Batcher.md).[`shader`](Batcher.md#shader)

***

### uid

> `readonly` **uid**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:210

unique id for this batcher

#### Inherited from

[`Batcher`](Batcher.md).[`uid`](Batcher.md#uid)

***

### vertexSize

> **vertexSize**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/DefaultBatcher.d.ts:66

The size of one attribute. 1 = 32 bit. x, y, u, v, color, textureIdAndRound -> total = 6

#### Overrides

[`Batcher`](Batcher.md).[`vertexSize`](Batcher.md#vertexsize)

***

### defaultOptions

> `static` **defaultOptions**: `Partial`\<[`BatcherOptions`](../interfaces/BatcherOptions.md)\>

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:208

#### Inherited from

[`Batcher`](Batcher.md).[`defaultOptions`](Batcher.md#defaultoptions)

## Methods

### \_updateMaxTextures()

> **\_updateMaxTextures**(`maxTextures`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/DefaultBatcher.d.ts:91

**`Internal`**

Updates the maximum number of textures that can be used in the shader.

#### Parameters

##### maxTextures

`number`

The maximum number of textures that can be used in the shader.

#### Returns

`void`

***

### add()

> **add**(`batchableObject`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:267

#### Parameters

##### batchableObject

[`BatchableElement`](../interfaces/BatchableElement.md)

#### Returns

`void`

#### Inherited from

[`Batcher`](Batcher.md).[`add`](Batcher.md#add)

***

### begin()

> **begin**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:266

#### Returns

`void`

#### Inherited from

[`Batcher`](Batcher.md).[`begin`](Batcher.md#begin)

***

### break()

> **break**(`instructionSet`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:275

breaks the batcher. This happens when a batch gets too big,
or we need to switch to a different type of rendering (a filter for example)

#### Parameters

##### instructionSet

[`InstructionSet`](InstructionSet.md)

#### Returns

`void`

#### Inherited from

[`Batcher`](Batcher.md).[`break`](Batcher.md#break)

***

### checkAndUpdateTexture()

> **checkAndUpdateTexture**(`batchableObject`, `texture`): `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:268

#### Parameters

##### batchableObject

[`BatchableElement`](../interfaces/BatchableElement.md)

##### texture

[`Texture`](Texture.md)

#### Returns

`boolean`

#### Inherited from

[`Batcher`](Batcher.md).[`checkAndUpdateTexture`](Batcher.md#checkandupdatetexture)

***

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/DefaultBatcher.d.ts:92

Destroys the batch and its resources.

#### Returns

`void`

#### Overrides

[`Batcher`](Batcher.md).[`destroy`](Batcher.md#destroy)

***

### ensureAttributeBuffer()

> **ensureAttributeBuffer**(`size`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:282

Resizes the attribute buffer to the given size (1 = 1 float32)

#### Parameters

##### size

`number`

the size in vertices to ensure (not bytes!)

#### Returns

`void`

#### Inherited from

[`Batcher`](Batcher.md).[`ensureAttributeBuffer`](Batcher.md#ensureattributebuffer)

***

### ensureIndexBuffer()

> **ensureIndexBuffer**(`size`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:287

Resizes the index buffer to the given size (1 = 1 float32)

#### Parameters

##### size

`number`

the size in vertices to ensure (not bytes!)

#### Returns

`void`

#### Inherited from

[`Batcher`](Batcher.md).[`ensureIndexBuffer`](Batcher.md#ensureindexbuffer)

***

### finish()

> **finish**(`instructionSet`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:277

#### Parameters

##### instructionSet

[`InstructionSet`](InstructionSet.md)

#### Returns

`void`

#### Inherited from

[`Batcher`](Batcher.md).[`finish`](Batcher.md#finish)

***

### packAttributes()

> **packAttributes**(`element`, `float32View`, `uint32View`, `index`, `textureId`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/DefaultBatcher.d.ts:76

Packs the attributes of a DefaultBatchableMeshElement into the provided views.

#### Parameters

##### element

[`DefaultBatchableMeshElement`](../interfaces/DefaultBatchableMeshElement.md)

The DefaultBatchableMeshElement to pack.

##### float32View

`Float32Array`

The Float32Array view to pack into.

##### uint32View

`Uint32Array`

The Uint32Array view to pack into.

##### index

`number`

The starting index in the views.

##### textureId

`number`

The texture ID to use.

#### Returns

`void`

#### Overrides

[`Batcher`](Batcher.md).[`packAttributes`](Batcher.md#packattributes)

***

### packIndex()

> **packIndex**(`element`, `indexBuffer`, `index`, `indicesOffset`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:291

#### Parameters

##### element

[`BatchableMeshElement`](../interfaces/BatchableMeshElement.md)

##### indexBuffer

[`IndexBufferArray`](../type-aliases/IndexBufferArray.md)

##### index

`number`

##### indicesOffset

`number`

#### Returns

`void`

#### Inherited from

[`Batcher`](Batcher.md).[`packIndex`](Batcher.md#packindex)

***

### packQuadAttributes()

> **packQuadAttributes**(`element`, `float32View`, `uint32View`, `index`, `textureId`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/DefaultBatcher.d.ts:85

Packs the attributes of a DefaultBatchableQuadElement into the provided views.

#### Parameters

##### element

[`DefaultBatchableQuadElement`](../interfaces/DefaultBatchableQuadElement.md)

The DefaultBatchableQuadElement to pack.

##### float32View

`Float32Array`

The Float32Array view to pack into.

##### uint32View

`Uint32Array`

The Uint32Array view to pack into.

##### index

`number`

The starting index in the views.

##### textureId

`number`

The texture ID to use.

#### Returns

`void`

#### Overrides

[`Batcher`](Batcher.md).[`packQuadAttributes`](Batcher.md#packquadattributes)

***

### packQuadIndex()

> **packQuadIndex**(`indexBuffer`, `index`, `indicesOffset`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:290

#### Parameters

##### indexBuffer

[`IndexBufferArray`](../type-aliases/IndexBufferArray.md)

##### index

`number`

##### indicesOffset

`number`

#### Returns

`void`

#### Inherited from

[`Batcher`](Batcher.md).[`packQuadIndex`](Batcher.md#packquadindex)

***

### updateElement()

> **updateElement**(`batchableObject`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:269

#### Parameters

##### batchableObject

[`BatchableElement`](../interfaces/BatchableElement.md)

#### Returns

`void`

#### Inherited from

[`Batcher`](Batcher.md).[`updateElement`](Batcher.md#updateelement)
