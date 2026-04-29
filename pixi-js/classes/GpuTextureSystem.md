[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / GpuTextureSystem

# Class: GpuTextureSystem

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/texture/GpuTextureSystem.d.ts:28

The system that handles textures for the GPU.

## Advanced

## Implements

- [`System`](../interfaces/System.md)
- [`CanvasGenerator`](../interfaces/CanvasGenerator.md)

## Constructors

### Constructor

> **new GpuTextureSystem**(`renderer`): `GpuTextureSystem`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/texture/GpuTextureSystem.d.ts:46

#### Parameters

##### renderer

[`WebGPURenderer`](WebGPURenderer.md)

#### Returns

`GpuTextureSystem`

## Properties

### CONTEXT\_UID

> `protected` **CONTEXT\_UID**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/texture/GpuTextureSystem.d.ts:34

## Accessors

### managedTextures

#### Get Signature

> **get** **managedTextures**(): readonly [`TextureSource`](TextureSource.md)\<`any`\>[]

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/texture/GpuTextureSystem.d.ts:45

##### Deprecated

since 8.15.0

##### Returns

readonly [`TextureSource`](TextureSource.md)\<`any`\>[]

## Methods

### contextChange()

> `protected` **contextChange**(`gpu`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/texture/GpuTextureSystem.d.ts:47

#### Parameters

##### gpu

[`GPU`](../interfaces/GPU.md)

#### Returns

`void`

***

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/texture/GpuTextureSystem.d.ts:76

Generic destroy methods to be overridden by the subclass

#### Returns

`void`

#### Implementation of

[`System`](../interfaces/System.md).[`destroy`](../interfaces/System.md#destroy)

***

### generateCanvas()

> **generateCanvas**(`texture`): [`ICanvas`](../interfaces/ICanvas.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/texture/GpuTextureSystem.d.ts:74

#### Parameters

##### texture

[`Texture`](Texture.md)

#### Returns

[`ICanvas`](../interfaces/ICanvas.md)

#### Implementation of

[`CanvasGenerator`](../interfaces/CanvasGenerator.md).[`generateCanvas`](../interfaces/CanvasGenerator.md#generatecanvas)

***

### getGpuSampler()

> **getGpuSampler**(`sampler`): `GPUSampler`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/texture/GpuTextureSystem.d.ts:60

#### Parameters

##### sampler

[`TextureStyle`](TextureStyle.md)

#### Returns

`GPUSampler`

***

### getGpuSource()

> **getGpuSource**(`source`): `GPUTexture`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/texture/GpuTextureSystem.d.ts:61

#### Parameters

##### source

[`TextureSource`](TextureSource.md)

#### Returns

`GPUTexture`

***

### getPixels()

> **getPixels**(`texture`): [`GetPixelsOutput`](../type-aliases/GetPixelsOutput.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/texture/GpuTextureSystem.d.ts:75

#### Parameters

##### texture

[`Texture`](Texture.md)

#### Returns

[`GetPixelsOutput`](../type-aliases/GetPixelsOutput.md)

#### Implementation of

[`CanvasGenerator`](../interfaces/CanvasGenerator.md).[`getPixels`](../interfaces/CanvasGenerator.md#getpixels)

***

### getTextureBindGroup()

> **getTextureBindGroup**(`texture`): [`BindGroup`](BindGroup.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/texture/GpuTextureSystem.d.ts:71

this returns s bind group for a specific texture, the bind group contains
- the texture source
- the texture style
- the texture matrix
This is cached so the bind group should only be created once per texture

#### Parameters

##### texture

[`Texture`](Texture.md)

the texture you want the bindgroup for

#### Returns

[`BindGroup`](BindGroup.md)

the bind group for the texture

***

### getTextureView()

> **getTextureView**(`texture`): `GPUTextureView`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/texture/GpuTextureSystem.d.ts:73

#### Parameters

##### texture

[`BindableTexture`](../interfaces/BindableTexture.md)

#### Returns

`GPUTextureView`

***

### initSource()

> **initSource**(`source`): `GPUTexture`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/texture/GpuTextureSystem.d.ts:53

Initializes a texture source, if it has already been initialized nothing will happen.

#### Parameters

##### source

[`TextureSource`](TextureSource.md)

The texture source to initialize.

#### Returns

`GPUTexture`

The initialized texture source.

***

### onSourceResize()

> `protected` **onSourceResize**(`source`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/texture/GpuTextureSystem.d.ts:58

#### Parameters

##### source

[`TextureSource`](TextureSource.md)

#### Returns

`void`

***

### onSourceUnload()

> `protected` **onSourceUnload**(`source`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/texture/GpuTextureSystem.d.ts:57

#### Parameters

##### source

[`TextureSource`](TextureSource.md)

#### Returns

`void`

***

### onSourceUpdate()

> `protected` **onSourceUpdate**(`source`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/texture/GpuTextureSystem.d.ts:55

#### Parameters

##### source

[`TextureSource`](TextureSource.md)

#### Returns

`void`

***

### onUpdateMipmaps()

> `protected` **onUpdateMipmaps**(`source`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/texture/GpuTextureSystem.d.ts:56

#### Parameters

##### source

[`TextureSource`](TextureSource.md)

#### Returns

`void`
