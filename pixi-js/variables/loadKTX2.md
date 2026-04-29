[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / loadKTX2

# Variable: loadKTX2

> `const` **loadKTX2**: `object`

Defined in: node\_modules/pixi.js/lib/compressed-textures/ktx2/loadKTX2.d.ts:13

Loader parser for KTX2 textures.
This parser loads KTX2 textures using a web worker for transcoding.
It supports both single and multiple textures.

## Type Declaration

### extension

> **extension**: `object`

#### extension.name

> **name**: `string`

#### extension.priority

> **priority**: [`LoaderParserPriority`](../enumerations/LoaderParserPriority.md)

#### extension.type

> **type**: [`LoadParser`](../enumerations/ExtensionType.md#loadparser)

### id

> **id**: `string`

### name

> **name**: `string`

used for deprecation purposes

### load()

> **load**\<`T`\>(`url`, `asset`, `loader`): `Promise`\<[`Texture`](../classes/Texture.md)\<[`TextureSource`](../classes/TextureSource.md)\<`any`\>\> \| [`Texture`](../classes/Texture.md)\<[`TextureSource`](../classes/TextureSource.md)\<`any`\>\>[]\>

#### Type Parameters

##### T

`T`

#### Parameters

##### url

`string`

##### asset

[`ResolvedAsset`](../interfaces/ResolvedAsset.md)

##### loader

[`Loader`](../classes/Loader.md)

#### Returns

`Promise`\<[`Texture`](../classes/Texture.md)\<[`TextureSource`](../classes/TextureSource.md)\<`any`\>\> \| [`Texture`](../classes/Texture.md)\<[`TextureSource`](../classes/TextureSource.md)\<`any`\>\>[]\>

### test()

> **test**(`url`): `boolean`

#### Parameters

##### url

`string`

#### Returns

`boolean`

### unload()

> **unload**(`texture`): `Promise`\<`void`\>

#### Parameters

##### texture

[`Texture`](../classes/Texture.md)\<[`TextureSource`](../classes/TextureSource.md)\<`any`\>\> \| [`Texture`](../classes/Texture.md)\<[`TextureSource`](../classes/TextureSource.md)\<`any`\>\>[]

#### Returns

`Promise`\<`void`\>

## Advanced
