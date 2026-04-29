[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / createGpuUploadCubeTextureResource

# Function: createGpuUploadCubeTextureResource()

> **createGpuUploadCubeTextureResource**(`uploaders`): [`GpuTextureUploader`](../interfaces/GpuTextureUploader.md)\<[`CubeTextureSource`](../classes/CubeTextureSource.md)\>

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/texture/uploaders/gpuUploadCubeTextureResource.d.ts:8

**`Internal`**

Creates a cube uploader that delegates to the given uploader registry.

## Parameters

### uploaders

`Record`\<`string`, [`GpuTextureUploader`](../interfaces/GpuTextureUploader.md)\<[`TextureSource`](../classes/TextureSource.md)\<`any`\>\>\> & `object`

Uploader registry keyed by `uploadMethodId` (must include `image`).

## Returns

[`GpuTextureUploader`](../interfaces/GpuTextureUploader.md)\<[`CubeTextureSource`](../classes/CubeTextureSource.md)\>
