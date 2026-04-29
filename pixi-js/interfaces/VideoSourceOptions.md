[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / VideoSourceOptions

# Interface: VideoSourceOptions

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/VideoSource.d.ts:18

Options for video sources.

## Advanced

## Extends

- [`TextureSourceOptions`](TextureSourceOptions.md)\<[`VideoResource`](../type-aliases/VideoResource.md)\>

## Properties

### \_maxAnisotropy?

> `optional` **\_maxAnisotropy?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:93

**`Internal`**

Specifies the maximum anisotropy value clamp used by the sampler.
Note: Most implementations support [TextureStyle#maxAnisotropy](../classes/TextureStyle.md#maxanisotropy) values in range
between 1 and 16, inclusive. The used value of [TextureStyle#maxAnisotropy](../classes/TextureStyle.md#maxanisotropy) will
be clamped to the maximum value that the platform supports.

#### Inherited from

[`TextureStyle`](../classes/TextureStyle.md).[`_maxAnisotropy`](../classes/TextureStyle.md#_maxanisotropy)

***

### \_resourceId?

> `optional` **\_resourceId?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:114

#### Inherited from

[`TextureSourceOptions`](TextureSourceOptions.md).[`_resourceId`](TextureSourceOptions.md#_resourceid)

***

### \_resourceType?

> `optional` **\_resourceType?**: `string`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:57

**`Internal`**

#### Inherited from

[`TextureStyle`](../classes/TextureStyle.md).[`_resourceType`](../classes/TextureStyle.md#_resourcetype)

***

### \_touched?

> `optional` **\_touched?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:59

**`Internal`**

#### Inherited from

[`TextureStyle`](../classes/TextureStyle.md).[`_touched`](../classes/TextureStyle.md#_touched)

***

### addListener?

> `optional` **addListener?**: \<`T`\>(`event`, `fn`, `context?`) => `this`

Defined in: node\_modules/eventemitter3/index.d.ts:45

#### Type Parameters

##### T

`T` *extends* `"change"` \| `"destroy"`

#### Parameters

##### event

`T`

##### fn

(...`args`) => `void`

##### context?

`any`

#### Returns

`this`

#### Inherited from

`TextureSourceOptions.addListener`

***

### addressMode?

> `optional` **addressMode?**: [`WRAP_MODE`](../type-aliases/WRAP_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:11

setting this will set wrapModeU,wrapModeV and wrapModeW all at once!

#### Inherited from

[`TextureSourceOptions`](TextureSourceOptions.md).[`addressMode`](TextureSourceOptions.md#addressmode)

***

### addressModeU?

> `optional` **addressModeU?**: [`WRAP_MODE`](../type-aliases/WRAP_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:13

specifies the {{GPUAddressMode|address modes}} for the texture width, height, and depth coordinates, respectively.

#### Inherited from

[`TextureSourceOptions`](TextureSourceOptions.md).[`addressModeU`](TextureSourceOptions.md#addressmodeu)

***

### addressModeV?

> `optional` **addressModeV?**: [`WRAP_MODE`](../type-aliases/WRAP_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:15

specifies the {{GPUAddressMode|address modes}} for the texture width, height, and depth coordinates, respectively.

#### Inherited from

[`TextureSourceOptions`](TextureSourceOptions.md).[`addressModeV`](TextureSourceOptions.md#addressmodev)

***

### addressModeW?

> `optional` **addressModeW?**: [`WRAP_MODE`](../type-aliases/WRAP_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:17

Specifies the {{GPUAddressMode|address modes}} for the texture width, height, and depth coordinates, respectively.

#### Inherited from

[`TextureSourceOptions`](TextureSourceOptions.md).[`addressModeW`](TextureSourceOptions.md#addressmodew)

***

### alphaMode?

> `optional` **alphaMode?**: [`ALPHA_MODES`](../type-aliases/ALPHA_MODES.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/VideoSource.d.ts:38

The alpha mode of the video.

#### Overrides

[`TextureSourceOptions`](TextureSourceOptions.md).[`alphaMode`](TextureSourceOptions.md#alphamode)

***

### antialias?

> `optional` **antialias?**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/TextureSource.d.ts:40

Only really affects RenderTextures.
Should we use antialiasing for this texture. It will look better, but may impact performance as a
Blit operation will be required to resolve the texture.

#### Inherited from

[`TextureSourceOptions`](TextureSourceOptions.md).[`antialias`](TextureSourceOptions.md#antialias)

***

### arrayLayerCount?

> `optional` **arrayLayerCount?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/TextureSource.d.ts:58

The number of array layers for this texture source.

This maps to WebGPU's `GPUTextureDescriptor.size.depthOrArrayLayers` and is used for array-backed textures
such as cube maps (6 layers).

#### Default

```ts
1
```

#### Advanced

#### Inherited from

[`TextureSourceOptions`](TextureSourceOptions.md).[`arrayLayerCount`](TextureSourceOptions.md#arraylayercount)

***

### autoGarbageCollect?

> `optional` **autoGarbageCollect?**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/TextureSource.d.ts:75

If true, the Garbage Collector will unload this texture if it is not used after a period of time

#### Inherited from

[`TextureSourceOptions`](TextureSourceOptions.md).[`autoGarbageCollect`](TextureSourceOptions.md#autogarbagecollect)

***

### autoGenerateMipmaps?

> `optional` **autoGenerateMipmaps?**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/TextureSource.d.ts:69

Should we auto generate mipmaps for this texture? This will automatically generate mipmaps
for this texture when uploading to the GPU. Mipmapped textures take up more memory, but
can look better when scaled down.

For performance reasons, it is recommended to NOT use this with RenderTextures, as they are often updated every frame.
If you do, make sure to call `updateMipmaps` after you update the texture.

#### Inherited from

[`TextureSourceOptions`](TextureSourceOptions.md).[`autoGenerateMipmaps`](TextureSourceOptions.md#autogeneratemipmaps)

***

### autoLoad?

> `optional` **autoLoad?**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/VideoSource.d.ts:20

If true, the video will start loading immediately.

***

### autoPlay?

> `optional` **autoPlay?**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/VideoSource.d.ts:22

If true, the video will start playing as soon as it is loaded.

***

### compare?

> `optional` **compare?**: [`COMPARE_FUNCTION`](../type-aliases/COMPARE_FUNCTION.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:36

When provided the sampler will be a comparison sampler with the specified
[COMPARE\_FUNCTION](../type-aliases/COMPARE_FUNCTION.md).
Note: Comparison samplers may use filtering, but the sampling results will be
implementation-dependent and may differ from the normal filtering rules.

#### Inherited from

[`TextureSourceOptions`](TextureSourceOptions.md).[`compare`](TextureSourceOptions.md#compare)

***

### crossorigin?

> `optional` **crossorigin?**: `string` \| `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/VideoSource.d.ts:26

If true, the video will be loaded with the `crossorigin` attribute.

***

### destroy?

> `optional` **destroy?**: () => `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:118

Destroys the style

#### Returns

`void`

#### Inherited from

[`TextureStyle`](../classes/TextureStyle.md).[`destroy`](../classes/TextureStyle.md#destroy)

***

### destroyed?

> `readonly` `optional` **destroyed?**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:98

Has the style been destroyed?

#### Inherited from

[`TextureStyle`](../classes/TextureStyle.md).[`destroyed`](../classes/TextureStyle.md#destroyed)

***

### dimensions?

> `optional` **dimensions?**: [`TEXTURE_DIMENSIONS`](../type-aliases/TEXTURE_DIMENSIONS.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/TextureSource.d.ts:42

how many dimensions does this texture have? currently v8 only supports 2d

#### Inherited from

[`TextureSourceOptions`](TextureSourceOptions.md).[`dimensions`](TextureSourceOptions.md#dimensions)

***

### dynamic?

> `optional` **dynamic?**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/TextureSource.d.ts:77

Used by RenderTexture.create to allow resizing. Not used by TextureSource itself.

#### Inherited from

[`TextureSourceOptions`](TextureSourceOptions.md).[`dynamic`](TextureSourceOptions.md#dynamic)

***

### emit?

> `optional` **emit?**: \<`T`\>(`event`, ...`args`) => `boolean`

Defined in: node\_modules/eventemitter3/index.d.ts:32

Calls each of the listeners registered for a given event.

#### Type Parameters

##### T

`T` *extends* `"change"` \| `"destroy"`

#### Parameters

##### event

`T`

##### args

...[`ArgumentMap`](../namespaces/EventEmitter/type-aliases/ArgumentMap.md)\<\{ `change`: [`TextureStyle`](../classes/TextureStyle.md); `destroy`: [`TextureStyle`](../classes/TextureStyle.md); \}\>\[`Extract`\<`T`, `"change"` \| `"destroy"`\>\]

#### Returns

`boolean`

#### Inherited from

`TextureSourceOptions.emit`

***

### eventNames?

> `optional` **eventNames?**: () => (`"change"` \| `"destroy"`)[]

Defined in: node\_modules/eventemitter3/index.d.ts:15

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

(`"change"` \| `"destroy"`)[]

#### Inherited from

`TextureSourceOptions.eventNames`

***

### format?

> `optional` **format?**: [`TEXTURE_FORMATS`](../type-aliases/TEXTURE_FORMATS.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/TextureSource.d.ts:29

the format that the texture data has

#### Inherited from

[`TextureSourceOptions`](TextureSourceOptions.md).[`format`](TextureSourceOptions.md#format)

***

### height?

> `optional` **height?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/TextureSource.d.ts:25

the pixel height of this texture source. This is the REAL pure number, not accounting resolution

#### Inherited from

[`TextureSourceOptions`](TextureSourceOptions.md).[`height`](TextureSourceOptions.md#height)

***

### label?

> `optional` **label?**: `string`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/TextureSource.d.ts:73

optional label, can be used for debugging

#### Inherited from

[`TextureSourceOptions`](TextureSourceOptions.md).[`label`](TextureSourceOptions.md#label)

***

### listenerCount?

> `optional` **listenerCount?**: (`event`) => `number`

Defined in: node\_modules/eventemitter3/index.d.ts:27

Return the number of listeners listening to a given event.

#### Parameters

##### event

`"change"` \| `"destroy"`

#### Returns

`number`

#### Inherited from

`TextureSourceOptions.listenerCount`

***

### listeners?

> `optional` **listeners?**: \<`T`\>(`event`) => (...`args`) => `void`[]

Defined in: node\_modules/eventemitter3/index.d.ts:20

Return the listeners registered for a given event.

#### Type Parameters

##### T

`T` *extends* `"change"` \| `"destroy"`

#### Parameters

##### event

`T`

#### Returns

(...`args`) => `void`[]

#### Inherited from

`TextureSourceOptions.listeners`

***

### lodMaxClamp?

> `optional` **lodMaxClamp?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:29

Specifies the minimum and maximum levels of detail, respectively, used internally when sampling a texture.

#### Inherited from

[`TextureSourceOptions`](TextureSourceOptions.md).[`lodMaxClamp`](TextureSourceOptions.md#lodmaxclamp)

***

### lodMinClamp?

> `optional` **lodMinClamp?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:27

specifies the minimum and maximum levels of detail, respectively, used internally when sampling a texture.

#### Inherited from

[`TextureSourceOptions`](TextureSourceOptions.md).[`lodMinClamp`](TextureSourceOptions.md#lodminclamp)

***

### loop?

> `optional` **loop?**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/VideoSource.d.ts:28

If true, the video will loop when it ends.

***

### magFilter?

> `optional` **magFilter?**: [`SCALE_MODE`](../type-aliases/SCALE_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:21

specifies the sampling behavior when the sample footprint is smaller than or equal to one texel.

#### Inherited from

[`TextureSourceOptions`](TextureSourceOptions.md).[`magFilter`](TextureSourceOptions.md#magfilter)

***

### maxAnisotropy?

> `optional` **maxAnisotropy?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:45

Specifies the maximum anisotropy value clamp used by the sampler.
Note: Most implementations support [TextureStyle#maxAnisotropy](../classes/TextureStyle.md#maxanisotropy) values in range
between 1 and 16, inclusive. The used value of [TextureStyle#maxAnisotropy](../classes/TextureStyle.md#maxanisotropy) will
be clamped to the maximum value that the platform supports.

setting this to anything higher than 1 will set scale modes to 'linear'

#### Inherited from

[`TextureSourceOptions`](TextureSourceOptions.md).[`maxAnisotropy`](TextureSourceOptions.md#maxanisotropy)

***

### minFilter?

> `optional` **minFilter?**: [`SCALE_MODE`](../type-aliases/SCALE_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:23

specifies the sampling behavior when the sample footprint is larger than one texel.

#### Inherited from

[`TextureSourceOptions`](TextureSourceOptions.md).[`minFilter`](TextureSourceOptions.md#minfilter)

***

### mipLevelCount?

> `optional` **mipLevelCount?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/TextureSource.d.ts:60

The number of mip levels to generate for this texture. this is  overridden if autoGenerateMipmaps is true

#### Inherited from

[`TextureSourceOptions`](TextureSourceOptions.md).[`mipLevelCount`](TextureSourceOptions.md#miplevelcount)

***

### mipmapFilter?

> `optional` **mipmapFilter?**: [`SCALE_MODE`](../type-aliases/SCALE_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:25

specifies behavior for sampling between mipmap levels.

#### Inherited from

[`TextureSourceOptions`](TextureSourceOptions.md).[`mipmapFilter`](TextureSourceOptions.md#mipmapfilter)

***

### muted?

> `optional` **muted?**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/VideoSource.d.ts:30

If true, the video will be muted.

***

### off?

> `optional` **off?**: \<`T`\>(`event`, `fn?`, `context?`, `once?`) => `this`

Defined in: node\_modules/eventemitter3/index.d.ts:69

#### Type Parameters

##### T

`T` *extends* `"change"` \| `"destroy"`

#### Parameters

##### event

`T`

##### fn?

(...`args`) => `void`

##### context?

`any`

##### once?

`boolean`

#### Returns

`this`

#### Inherited from

`TextureSourceOptions.off`

***

### on?

> `optional` **on?**: \<`T`\>(`event`, `fn`, `context?`) => `this`

Defined in: node\_modules/eventemitter3/index.d.ts:40

Add a listener for a given event.

#### Type Parameters

##### T

`T` *extends* `"change"` \| `"destroy"`

#### Parameters

##### event

`T`

##### fn

(...`args`) => `void`

##### context?

`any`

#### Returns

`this`

#### Inherited from

`TextureSourceOptions.on`

***

### once?

> `optional` **once?**: \<`T`\>(`event`, `fn`, `context?`) => `this`

Defined in: node\_modules/eventemitter3/index.d.ts:54

Add a one-time listener for a given event.

#### Type Parameters

##### T

`T` *extends* `"change"` \| `"destroy"`

#### Parameters

##### event

`T`

##### fn

(...`args`) => `void`

##### context?

`any`

#### Returns

`this`

#### Inherited from

`TextureSourceOptions.once`

***

### playsinline?

> `optional` **playsinline?**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/VideoSource.d.ts:32

If true, the video will play inline.

***

### preload?

> `optional` **preload?**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/VideoSource.d.ts:34

If true, the video will be preloaded.

***

### preloadTimeoutMs?

> `optional` **preloadTimeoutMs?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/VideoSource.d.ts:36

The time in milliseconds to wait for the video to preload before timing out.

***

### removeAllListeners?

> `optional` **removeAllListeners?**: (`event?`) => `this`

Defined in: node\_modules/eventemitter3/index.d.ts:79

Remove all listeners, or those of the specified event.

#### Parameters

##### event?

`"change"` \| `"destroy"`

#### Returns

`this`

#### Inherited from

`TextureSourceOptions.removeAllListeners`

***

### removeListener?

> `optional` **removeListener?**: \<`T`\>(`event`, `fn?`, `context?`, `once?`) => `this`

Defined in: node\_modules/eventemitter3/index.d.ts:63

Remove the listeners of a given event.

#### Type Parameters

##### T

`T` *extends* `"change"` \| `"destroy"`

#### Parameters

##### event

`T`

##### fn?

(...`args`) => `void`

##### context?

`any`

##### once?

`boolean`

#### Returns

`this`

#### Inherited from

`TextureSourceOptions.removeListener`

***

### resolution?

> `optional` **resolution?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/TextureSource.d.ts:27

the resolution of the texture.

#### Inherited from

[`TextureSourceOptions`](TextureSourceOptions.md).[`resolution`](TextureSourceOptions.md#resolution)

***

### resource?

> `optional` **resource?**: `HTMLVideoElement`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/TextureSource.d.ts:21

the resource that will be uploaded to the GPU. This is where we get our pixels from
eg an ImageBimt / Canvas / Video etc

#### Inherited from

[`TextureSourceOptions`](TextureSourceOptions.md).[`resource`](TextureSourceOptions.md#resource)

***

### scaleMode?

> `optional` **scaleMode?**: [`SCALE_MODE`](../type-aliases/SCALE_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:19

setting this will set magFilter,minFilter and mipmapFilter all at once!

#### Inherited from

[`TextureSourceOptions`](TextureSourceOptions.md).[`scaleMode`](TextureSourceOptions.md#scalemode)

***

### update?

> `optional` **update?**: () => `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:115

#### Returns

`void`

#### Inherited from

[`TextureStyle`](../classes/TextureStyle.md).[`update`](../classes/TextureStyle.md#update)

***

### updateFPS?

> `optional` **updateFPS?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/VideoSource.d.ts:24

The number of times a second to update the texture from the video. Leave at 0 to update at every render.

***

### viewDimension?

> `optional` **viewDimension?**: [`TEXTURE_VIEW_DIMENSIONS`](../type-aliases/TEXTURE_VIEW_DIMENSIONS.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/TextureSource.d.ts:49

How this texture is viewed/sampled by shaders.

This aligns with WebGPU's `GPUTextureViewDescriptor.dimension`. For example, cube maps are typically stored as a
2D texture with 6 array layers (`dimensions: '2d'`) but viewed as `viewDimension: 'cube'`.

#### Inherited from

[`TextureSourceOptions`](TextureSourceOptions.md).[`viewDimension`](TextureSourceOptions.md#viewdimension)

***

### width?

> `optional` **width?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/TextureSource.d.ts:23

the pixel width of this texture source. This is the REAL pure number, not accounting resolution

#### Inherited from

[`TextureSourceOptions`](TextureSourceOptions.md).[`width`](TextureSourceOptions.md#width)

***

### wrapMode?

> `optional` **wrapMode?**: [`WRAP_MODE`](../type-aliases/WRAP_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:106

#### Inherited from

[`TextureSourceOptions`](TextureSourceOptions.md).[`wrapMode`](TextureSourceOptions.md#wrapmode)
