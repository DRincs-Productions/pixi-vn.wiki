[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / getTexture

# Function: getTexture()

> **getTexture**(`textureAlias?`): `Promise`\<[`Texture`](../../pixi-js/classes/Texture.md)\<[`TextureSource`](../../pixi-js/classes/TextureSource.md)\<`any`\>\> \| `undefined`\>

Defined in: [src/canvas/functions/texture-utility.ts:12](https://github.com/DRincs-Productions/pixi-vn/blob/13d0bb23333eae9222039d18dd7c402a0e08b2a9/src/canvas/functions/texture-utility.ts#L12)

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
