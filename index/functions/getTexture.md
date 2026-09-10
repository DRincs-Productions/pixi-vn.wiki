[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / getTexture

# Function: getTexture()

> **getTexture**(`textureAlias?`): `Promise`\<`Texture`\<`TextureSource`\<`any`\>\> \| `undefined`\>

Defined in: [src/canvas/functions/texture-utility.ts:12](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/canvas/functions/texture-utility.ts#L12)

Get a texture from a url.

## Parameters

### textureAlias?

`string`

is the url of the file.

## Returns

`Promise`\<`Texture`\<`TextureSource`\<`any`\>\> \| `undefined`\>

the texture of the image or video, or `undefined` when `textureAlias` is the `"EMPTY"` sentinel value.

## Throws

when the alias is missing, the asset is not found in the cache/network, or the loaded resource is not a `Texture`.
