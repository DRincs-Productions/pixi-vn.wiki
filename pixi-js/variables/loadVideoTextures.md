[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / loadVideoTextures

# Variable: loadVideoTextures

> `const` **loadVideoTextures**: `object`

Defined in: node\_modules/pixi.js/lib/assets/loader/parsers/textures/loadVideoTextures.d.ts:55

A simple plugin to load video textures.

You can pass VideoSource options to the loader via the .data property of the asset descriptor
when using Assets.load().
```js
// Set the data
const texture = await Assets.load({
    src: './assets/city.mp4',
    data: {
        preload: true,
        autoPlay: true,
    },
});
```

## Type Declaration

### extension

> **extension**: `object`

#### extension.name

> **name**: `string`

#### extension.type

> **type**: [`LoadParser`](../enumerations/ExtensionType.md#loadparser)

### id

> **id**: `string`

### name

> **name**: `string`

used for deprecation purposes

### load()

> **load**\<`T`\>(`url`, `asset`, `loader`): `Promise`\<[`Texture`](../classes/Texture.md)\<[`TextureSource`](../classes/TextureSource.md)\<`any`\>\>\>

#### Type Parameters

##### T

`T`

#### Parameters

##### url

`string`

##### asset

[`ResolvedAsset`](../interfaces/ResolvedAsset.md)\<`LoadVideoData`\>

##### loader

[`Loader`](../classes/Loader.md)

#### Returns

`Promise`\<[`Texture`](../classes/Texture.md)\<[`TextureSource`](../classes/TextureSource.md)\<`any`\>\>\>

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

[`Texture`](../classes/Texture.md)

#### Returns

`void`

## Advanced
