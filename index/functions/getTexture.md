[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [index](../README.md) / getTexture

# Function: getTexture()

> **getTexture**(`textureAlias?`): `Promise`\<[`Texture`](../../pixi-js/classes/Texture.md)\<[`TextureSource`](../../pixi-js/classes/TextureSource.md)\<`any`\>\> \| `undefined`\>

Defined in: [src/canvas/functions/texture-utility.ts:12](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/functions/texture-utility.ts#L12)

Get a texture from a url.

## Parameters

### textureAlias?

`string`

is the url of the file.

## Returns

`Promise`\<[`Texture`](../../pixi-js/classes/Texture.md)\<[`TextureSource`](../../pixi-js/classes/TextureSource.md)\<`any`\>\> \| `undefined`\>

the texture of the image or video, or `undefined` when `textureAlias` is the `"EMPTY"` sentinel value.

## Throws

when the alias is missing, the asset is not found in the cache/network, or the loaded resource is not a `Texture`.
