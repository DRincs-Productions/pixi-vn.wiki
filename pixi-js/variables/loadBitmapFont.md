[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / loadBitmapFont

# Variable: loadBitmapFont

> `const` **loadBitmapFont**: `object`

Defined in: node\_modules/pixi.js/lib/scene/text-bitmap/asset/loadBitmapFont.d.ts:25

Loader plugin for loading bitmap fonts.
It supports both XML and text formats, and can handle distance field fonts.

## Type Declaration

### extension

> **extension**: `object`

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

> **load**\<`T`\>(`url`, `_options`): `Promise`\<`string`\>

#### Type Parameters

##### T

`T`

#### Parameters

##### url

`string`

##### \_options

[`ResolvedAsset`](../interfaces/ResolvedAsset.md)

#### Returns

`Promise`\<`string`\>

### parse()

> **parse**\<`T`\>(`asset`, `data`, `loader`): `Promise`\<[`BitmapFont`](../classes/BitmapFont.md)\>

#### Type Parameters

##### T

`T`

#### Parameters

##### asset

`string`

##### data

[`ResolvedAsset`](../interfaces/ResolvedAsset.md)

##### loader

[`Loader`](../classes/Loader.md)

#### Returns

`Promise`\<[`BitmapFont`](../classes/BitmapFont.md)\>

### test()

> **test**(`url`): `boolean`

#### Parameters

##### url

`string`

#### Returns

`boolean`

### testParse()

> **testParse**(`data`): `Promise`\<`boolean`\>

#### Parameters

##### data

`string`

#### Returns

`Promise`\<`boolean`\>

### unload()

> **unload**(`bitmapFont`, `_resolvedAsset`, `loader`): `Promise`\<`void`\>

#### Parameters

##### bitmapFont

[`BitmapFont`](../classes/BitmapFont.md)

##### \_resolvedAsset

[`ResolvedAsset`](../interfaces/ResolvedAsset.md)\<`any`\>

##### loader

[`Loader`](../classes/Loader.md)

#### Returns

`Promise`\<`void`\>

## Advanced
