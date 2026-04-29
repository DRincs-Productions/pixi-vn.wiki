[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / createGlUploadCubeTextureResource

# Function: createGlUploadCubeTextureResource()

> **createGlUploadCubeTextureResource**(`uploaders`): [`GLTextureUploader`](../interfaces/GLTextureUploader.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/texture/uploaders/glUploadCubeTextureResource.d.ts:9

**`Internal`**

Creates a cube uploader that delegates to the given uploader registry.
This keeps the uploader map owned by the texture system (better discoverability),
while allowing cube uploads to reuse the same 2D upload implementations.

## Parameters

### uploaders

`Record`\<`string`, [`GLTextureUploader`](../interfaces/GLTextureUploader.md)\> & `object`

Uploader registry keyed by `uploadMethodId` (must include `image`).

## Returns

[`GLTextureUploader`](../interfaces/GLTextureUploader.md)
