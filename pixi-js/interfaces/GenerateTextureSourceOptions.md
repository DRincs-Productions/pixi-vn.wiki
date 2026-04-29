[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / GenerateTextureSourceOptions

# Interface: GenerateTextureSourceOptions

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/extract/GenerateTextureSystem.d.ts:15

Options for generating a texture source.

## Advanced

## Properties

### \_maxAnisotropy?

> `optional` **\_maxAnisotropy?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:93

**`Internal`**

Specifies the maximum anisotropy value clamp used by the sampler.
Note: Most implementations support [TextureStyle#maxAnisotropy](../classes/TextureStyle.md#maxanisotropy) values in range
between 1 and 16, inclusive. The used value of [TextureStyle#maxAnisotropy](../classes/TextureStyle.md#maxanisotropy) will
be clamped to the maximum value that the platform supports.

***

### \_resourceId?

> `optional` **\_resourceId?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:114

***

### \_resourceType?

> `optional` **\_resourceType?**: `string`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:57

**`Internal`**

***

### \_touched?

> `optional` **\_touched?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:59

**`Internal`**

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

***

### addressMode?

> `optional` **addressMode?**: [`WRAP_MODE`](../type-aliases/WRAP_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:11

setting this will set wrapModeU,wrapModeV and wrapModeW all at once!

***

### addressModeU?

> `optional` **addressModeU?**: [`WRAP_MODE`](../type-aliases/WRAP_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:13

specifies the {{GPUAddressMode|address modes}} for the texture width, height, and depth coordinates, respectively.

***

### addressModeV?

> `optional` **addressModeV?**: [`WRAP_MODE`](../type-aliases/WRAP_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:15

specifies the {{GPUAddressMode|address modes}} for the texture width, height, and depth coordinates, respectively.

***

### addressModeW?

> `optional` **addressModeW?**: [`WRAP_MODE`](../type-aliases/WRAP_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:17

Specifies the {{GPUAddressMode|address modes}} for the texture width, height, and depth coordinates, respectively.

***

### alphaMode?

> `optional` **alphaMode?**: [`ALPHA_MODES`](../type-aliases/ALPHA_MODES.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/TextureSource.d.ts:71

the alpha mode of the texture

***

### antialias?

> `optional` **antialias?**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/TextureSource.d.ts:40

Only really affects RenderTextures.
Should we use antialiasing for this texture. It will look better, but may impact performance as a
Blit operation will be required to resolve the texture.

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

***

### autoGarbageCollect?

> `optional` **autoGarbageCollect?**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/TextureSource.d.ts:75

If true, the Garbage Collector will unload this texture if it is not used after a period of time

***

### autoGenerateMipmaps?

> `optional` **autoGenerateMipmaps?**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/TextureSource.d.ts:69

Should we auto generate mipmaps for this texture? This will automatically generate mipmaps
for this texture when uploading to the GPU. Mipmapped textures take up more memory, but
can look better when scaled down.

For performance reasons, it is recommended to NOT use this with RenderTextures, as they are often updated every frame.
If you do, make sure to call `updateMipmaps` after you update the texture.

***

### compare?

> `optional` **compare?**: [`COMPARE_FUNCTION`](../type-aliases/COMPARE_FUNCTION.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:36

When provided the sampler will be a comparison sampler with the specified
[COMPARE\_FUNCTION](../type-aliases/COMPARE_FUNCTION.md).
Note: Comparison samplers may use filtering, but the sampling results will be
implementation-dependent and may differ from the normal filtering rules.

***

### destroy?

> `optional` **destroy?**: () => `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:118

Destroys the style

#### Returns

`void`

***

### destroyed?

> `readonly` `optional` **destroyed?**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:98

Has the style been destroyed?

***

### dimensions?

> `optional` **dimensions?**: [`TEXTURE_DIMENSIONS`](../type-aliases/TEXTURE_DIMENSIONS.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/TextureSource.d.ts:42

how many dimensions does this texture have? currently v8 only supports 2d

***

### dynamic?

> `optional` **dynamic?**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/TextureSource.d.ts:77

Used by RenderTexture.create to allow resizing. Not used by TextureSource itself.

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

***

### eventNames?

> `optional` **eventNames?**: () => (`"change"` \| `"destroy"`)[]

Defined in: node\_modules/eventemitter3/index.d.ts:15

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

(`"change"` \| `"destroy"`)[]

***

### format?

> `optional` **format?**: [`TEXTURE_FORMATS`](../type-aliases/TEXTURE_FORMATS.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/TextureSource.d.ts:29

the format that the texture data has

***

### label?

> `optional` **label?**: `string`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/TextureSource.d.ts:73

optional label, can be used for debugging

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

***

### lodMaxClamp?

> `optional` **lodMaxClamp?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:29

Specifies the minimum and maximum levels of detail, respectively, used internally when sampling a texture.

***

### lodMinClamp?

> `optional` **lodMinClamp?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:27

specifies the minimum and maximum levels of detail, respectively, used internally when sampling a texture.

***

### magFilter?

> `optional` **magFilter?**: [`SCALE_MODE`](../type-aliases/SCALE_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:21

specifies the sampling behavior when the sample footprint is smaller than or equal to one texel.

***

### maxAnisotropy?

> `optional` **maxAnisotropy?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:45

Specifies the maximum anisotropy value clamp used by the sampler.
Note: Most implementations support [TextureStyle#maxAnisotropy](../classes/TextureStyle.md#maxanisotropy) values in range
between 1 and 16, inclusive. The used value of [TextureStyle#maxAnisotropy](../classes/TextureStyle.md#maxanisotropy) will
be clamped to the maximum value that the platform supports.

setting this to anything higher than 1 will set scale modes to 'linear'

***

### minFilter?

> `optional` **minFilter?**: [`SCALE_MODE`](../type-aliases/SCALE_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:23

specifies the sampling behavior when the sample footprint is larger than one texel.

***

### mipLevelCount?

> `optional` **mipLevelCount?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/TextureSource.d.ts:60

The number of mip levels to generate for this texture. this is  overridden if autoGenerateMipmaps is true

***

### mipmapFilter?

> `optional` **mipmapFilter?**: [`SCALE_MODE`](../type-aliases/SCALE_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:25

specifies behavior for sampling between mipmap levels.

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

***

### scaleMode?

> `optional` **scaleMode?**: [`SCALE_MODE`](../type-aliases/SCALE_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:19

setting this will set magFilter,minFilter and mipmapFilter all at once!

***

### update?

> `optional` **update?**: () => `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:115

#### Returns

`void`

***

### viewDimension?

> `optional` **viewDimension?**: [`TEXTURE_VIEW_DIMENSIONS`](../type-aliases/TEXTURE_VIEW_DIMENSIONS.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/TextureSource.d.ts:49

How this texture is viewed/sampled by shaders.

This aligns with WebGPU's `GPUTextureViewDescriptor.dimension`. For example, cube maps are typically stored as a
2D texture with 6 array layers (`dimensions: '2d'`) but viewed as `viewDimension: 'cube'`.

***

### wrapMode?

> `optional` **wrapMode?**: [`WRAP_MODE`](../type-aliases/WRAP_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:106
