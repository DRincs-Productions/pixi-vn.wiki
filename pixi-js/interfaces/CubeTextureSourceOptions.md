[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / CubeTextureSourceOptions

# Interface: CubeTextureSourceOptions

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/CubeTextureSource.d.ts:26

Options for creating a [CubeTextureSource](../classes/CubeTextureSource.md).

## Advanced

## Extends

- `Omit`\<[`TextureSourceOptions`](TextureSourceOptions.md)\<`any`\>, `"resource"` \| `"width"` \| `"height"` \| `"dimensions"` \| `"viewDimension"` \| `"resolution"` \| `"format"` \| `"alphaMode"`\>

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

`Omit._resourceId`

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

`Omit.addListener`

***

### addressMode?

> `optional` **addressMode?**: [`WRAP_MODE`](../type-aliases/WRAP_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:11

setting this will set wrapModeU,wrapModeV and wrapModeW all at once!

#### Inherited from

[`TextureStyleOptions`](TextureStyleOptions.md).[`addressMode`](TextureStyleOptions.md#addressmode)

***

### addressModeU?

> `optional` **addressModeU?**: [`WRAP_MODE`](../type-aliases/WRAP_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:13

specifies the {{GPUAddressMode|address modes}} for the texture width, height, and depth coordinates, respectively.

#### Inherited from

[`TextureStyleOptions`](TextureStyleOptions.md).[`addressModeU`](TextureStyleOptions.md#addressmodeu)

***

### addressModeV?

> `optional` **addressModeV?**: [`WRAP_MODE`](../type-aliases/WRAP_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:15

specifies the {{GPUAddressMode|address modes}} for the texture width, height, and depth coordinates, respectively.

#### Inherited from

[`TextureStyleOptions`](TextureStyleOptions.md).[`addressModeV`](TextureStyleOptions.md#addressmodev)

***

### addressModeW?

> `optional` **addressModeW?**: [`WRAP_MODE`](../type-aliases/WRAP_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:17

Specifies the {{GPUAddressMode|address modes}} for the texture width, height, and depth coordinates, respectively.

#### Inherited from

[`TextureStyleOptions`](TextureStyleOptions.md).[`addressModeW`](TextureStyleOptions.md#addressmodew)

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

### compare?

> `optional` **compare?**: [`COMPARE_FUNCTION`](../type-aliases/COMPARE_FUNCTION.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:36

When provided the sampler will be a comparison sampler with the specified
[COMPARE\_FUNCTION](../type-aliases/COMPARE_FUNCTION.md).
Note: Comparison samplers may use filtering, but the sampling results will be
implementation-dependent and may differ from the normal filtering rules.

#### Inherited from

[`TextureStyleOptions`](TextureStyleOptions.md).[`compare`](TextureStyleOptions.md#compare)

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

`Omit.emit`

***

### eventNames?

> `optional` **eventNames?**: () => (`"change"` \| `"destroy"`)[]

Defined in: node\_modules/eventemitter3/index.d.ts:15

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

(`"change"` \| `"destroy"`)[]

#### Inherited from

`Omit.eventNames`

***

### faces

> **faces**: [`CubeTextureFaces`](CubeTextureFaces.md)\<[`TextureSource`](../classes/TextureSource.md)\<`any`\>\>

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/sources/CubeTextureSource.d.ts:36

The 6 face sources that make up the cube texture.

All faces must match in:
- size (pixelWidth / pixelHeight)
- resolution
- format
- alphaMode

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

`Omit.listenerCount`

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

`Omit.listeners`

***

### lodMaxClamp?

> `optional` **lodMaxClamp?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:29

Specifies the minimum and maximum levels of detail, respectively, used internally when sampling a texture.

#### Inherited from

[`TextureStyleOptions`](TextureStyleOptions.md).[`lodMaxClamp`](TextureStyleOptions.md#lodmaxclamp)

***

### lodMinClamp?

> `optional` **lodMinClamp?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:27

specifies the minimum and maximum levels of detail, respectively, used internally when sampling a texture.

#### Inherited from

[`TextureStyleOptions`](TextureStyleOptions.md).[`lodMinClamp`](TextureStyleOptions.md#lodminclamp)

***

### magFilter?

> `optional` **magFilter?**: [`SCALE_MODE`](../type-aliases/SCALE_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:21

specifies the sampling behavior when the sample footprint is smaller than or equal to one texel.

#### Inherited from

[`TextureStyleOptions`](TextureStyleOptions.md).[`magFilter`](TextureStyleOptions.md#magfilter)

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

[`TextureStyleOptions`](TextureStyleOptions.md).[`maxAnisotropy`](TextureStyleOptions.md#maxanisotropy)

***

### minFilter?

> `optional` **minFilter?**: [`SCALE_MODE`](../type-aliases/SCALE_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:23

specifies the sampling behavior when the sample footprint is larger than one texel.

#### Inherited from

[`TextureStyleOptions`](TextureStyleOptions.md).[`minFilter`](TextureStyleOptions.md#minfilter)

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

[`TextureStyleOptions`](TextureStyleOptions.md).[`mipmapFilter`](TextureStyleOptions.md#mipmapfilter)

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

`Omit.off`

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

`Omit.on`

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

`Omit.once`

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

`Omit.removeAllListeners`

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

`Omit.removeListener`

***

### scaleMode?

> `optional` **scaleMode?**: [`SCALE_MODE`](../type-aliases/SCALE_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:19

setting this will set magFilter,minFilter and mipmapFilter all at once!

#### Inherited from

[`TextureStyleOptions`](TextureStyleOptions.md).[`scaleMode`](TextureStyleOptions.md#scalemode)

***

### update?

> `optional` **update?**: () => `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:115

#### Returns

`void`

#### Inherited from

[`TextureStyle`](../classes/TextureStyle.md).[`update`](../classes/TextureStyle.md#update)

***

### wrapMode?

> `optional` **wrapMode?**: [`WRAP_MODE`](../type-aliases/WRAP_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:106

#### Inherited from

`Omit.wrapMode`
