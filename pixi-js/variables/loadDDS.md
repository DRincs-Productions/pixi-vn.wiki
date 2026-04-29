[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / loadDDS

# Variable: loadDDS

> `const` **loadDDS**: `object`

Defined in: node\_modules/pixi.js/lib/compressed-textures/dds/loadDDS.d.ts:11

Loads DDS textures.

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

> **unload**(`texture`): `void`

#### Parameters

##### texture

[`Texture`](../classes/Texture.md)\<[`TextureSource`](../classes/TextureSource.md)\<`any`\>\> \| [`Texture`](../classes/Texture.md)\<[`TextureSource`](../classes/TextureSource.md)\<`any`\>\>[]

#### Returns

`void`

## Advanced
