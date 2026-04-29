[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / TextureStyleOptions

# Interface: TextureStyleOptions

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:9

The options for the texture style.

## Advanced

## Extends

- `Partial`\<[`TextureStyle`](../classes/TextureStyle.md)\>

## Extended by

- [`TextureSourceOptions`](TextureSourceOptions.md)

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

`Partial._resourceId`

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

`Partial.addListener`

***

### addressMode?

> `optional` **addressMode?**: [`WRAP_MODE`](../type-aliases/WRAP_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:11

setting this will set wrapModeU,wrapModeV and wrapModeW all at once!

#### Overrides

`Partial.addressMode`

***

### addressModeU?

> `optional` **addressModeU?**: [`WRAP_MODE`](../type-aliases/WRAP_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:13

specifies the {{GPUAddressMode|address modes}} for the texture width, height, and depth coordinates, respectively.

#### Overrides

[`TextureStyle`](../classes/TextureStyle.md).[`addressModeU`](../classes/TextureStyle.md#addressmodeu)

***

### addressModeV?

> `optional` **addressModeV?**: [`WRAP_MODE`](../type-aliases/WRAP_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:15

specifies the {{GPUAddressMode|address modes}} for the texture width, height, and depth coordinates, respectively.

#### Overrides

[`TextureStyle`](../classes/TextureStyle.md).[`addressModeV`](../classes/TextureStyle.md#addressmodev)

***

### addressModeW?

> `optional` **addressModeW?**: [`WRAP_MODE`](../type-aliases/WRAP_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:17

Specifies the {{GPUAddressMode|address modes}} for the texture width, height, and depth coordinates, respectively.

#### Overrides

[`TextureStyle`](../classes/TextureStyle.md).[`addressModeW`](../classes/TextureStyle.md#addressmodew)

***

### compare?

> `optional` **compare?**: [`COMPARE_FUNCTION`](../type-aliases/COMPARE_FUNCTION.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:36

When provided the sampler will be a comparison sampler with the specified
[COMPARE\_FUNCTION](../type-aliases/COMPARE_FUNCTION.md).
Note: Comparison samplers may use filtering, but the sampling results will be
implementation-dependent and may differ from the normal filtering rules.

#### Overrides

[`TextureStyle`](../classes/TextureStyle.md).[`compare`](../classes/TextureStyle.md#compare)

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

`Partial.emit`

***

### eventNames?

> `optional` **eventNames?**: () => (`"change"` \| `"destroy"`)[]

Defined in: node\_modules/eventemitter3/index.d.ts:15

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

(`"change"` \| `"destroy"`)[]

#### Inherited from

`Partial.eventNames`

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

`Partial.listenerCount`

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

`Partial.listeners`

***

### lodMaxClamp?

> `optional` **lodMaxClamp?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:29

Specifies the minimum and maximum levels of detail, respectively, used internally when sampling a texture.

#### Overrides

[`TextureStyle`](../classes/TextureStyle.md).[`lodMaxClamp`](../classes/TextureStyle.md#lodmaxclamp)

***

### lodMinClamp?

> `optional` **lodMinClamp?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:27

specifies the minimum and maximum levels of detail, respectively, used internally when sampling a texture.

#### Overrides

[`TextureStyle`](../classes/TextureStyle.md).[`lodMinClamp`](../classes/TextureStyle.md#lodminclamp)

***

### magFilter?

> `optional` **magFilter?**: [`SCALE_MODE`](../type-aliases/SCALE_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:21

specifies the sampling behavior when the sample footprint is smaller than or equal to one texel.

#### Overrides

[`TextureStyle`](../classes/TextureStyle.md).[`magFilter`](../classes/TextureStyle.md#magfilter)

***

### maxAnisotropy?

> `optional` **maxAnisotropy?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:45

Specifies the maximum anisotropy value clamp used by the sampler.
Note: Most implementations support [TextureStyle#maxAnisotropy](../classes/TextureStyle.md#maxanisotropy) values in range
between 1 and 16, inclusive. The used value of [TextureStyle#maxAnisotropy](../classes/TextureStyle.md#maxanisotropy) will
be clamped to the maximum value that the platform supports.

setting this to anything higher than 1 will set scale modes to 'linear'

#### Overrides

`Partial.maxAnisotropy`

***

### minFilter?

> `optional` **minFilter?**: [`SCALE_MODE`](../type-aliases/SCALE_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:23

specifies the sampling behavior when the sample footprint is larger than one texel.

#### Overrides

[`TextureStyle`](../classes/TextureStyle.md).[`minFilter`](../classes/TextureStyle.md#minfilter)

***

### mipmapFilter?

> `optional` **mipmapFilter?**: [`SCALE_MODE`](../type-aliases/SCALE_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:25

specifies behavior for sampling between mipmap levels.

#### Overrides

[`TextureStyle`](../classes/TextureStyle.md).[`mipmapFilter`](../classes/TextureStyle.md#mipmapfilter)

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

`Partial.off`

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

`Partial.on`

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

`Partial.once`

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

`Partial.removeAllListeners`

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

`Partial.removeListener`

***

### scaleMode?

> `optional` **scaleMode?**: [`SCALE_MODE`](../type-aliases/SCALE_MODE.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureStyle.d.ts:19

setting this will set magFilter,minFilter and mipmapFilter all at once!

#### Overrides

`Partial.scaleMode`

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

`Partial.wrapMode`
