[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / GlTextureSystem

# Class: GlTextureSystem

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/texture/GlTextureSystem.d.ts:16

The system for managing textures in WebGL.

## Advanced

## Implements

- [`System`](../interfaces/System.md)
- [`CanvasGenerator`](../interfaces/CanvasGenerator.md)

## Constructors

### Constructor

> **new GlTextureSystem**(`renderer`): `GlTextureSystem`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/texture/GlTextureSystem.d.ts:40

#### Parameters

##### renderer

[`WebGLRenderer`](WebGLRenderer.md)

#### Returns

`GlTextureSystem`

## Accessors

### managedTextures

#### Get Signature

> **get** **managedTextures**(): readonly [`TextureSource`](TextureSource.md)\<`any`\>[]

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/texture/GlTextureSystem.d.ts:27

##### Deprecated

since 8.15.0

##### Returns

readonly [`TextureSource`](TextureSource.md)\<`any`\>[]

## Methods

### bind()

> **bind**(`texture`, `location?`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/texture/GlTextureSystem.d.ts:48

#### Parameters

##### texture

[`BindableTexture`](../interfaces/BindableTexture.md)

##### location?

`number`

#### Returns

`void`

***

### bindSource()

> **bindSource**(`source`, `location?`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/texture/GlTextureSystem.d.ts:49

#### Parameters

##### source

[`TextureSource`](TextureSource.md)

##### location?

`number`

#### Returns

`void`

***

### contextChange()

> `protected` **contextChange**(`gl`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/texture/GlTextureSystem.d.ts:41

#### Parameters

##### gl

`WebGL2RenderingContext`

#### Returns

`void`

***

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/texture/GlTextureSystem.d.ts:74

Generic destroy methods to be overridden by the subclass

#### Returns

`void`

#### Implementation of

[`System`](../interfaces/System.md).[`destroy`](../interfaces/System.md#destroy)

***

### generateCanvas()

> **generateCanvas**(`texture`): [`ICanvas`](../interfaces/ICanvas.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/texture/GlTextureSystem.d.ts:72

#### Parameters

##### texture

[`Texture`](Texture.md)

#### Returns

[`ICanvas`](../interfaces/ICanvas.md)

#### Implementation of

[`CanvasGenerator`](../interfaces/CanvasGenerator.md).[`generateCanvas`](../interfaces/CanvasGenerator.md#generatecanvas)

***

### getGlSource()

> **getGlSource**(`source`): `GlTexture`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/texture/GlTextureSystem.d.ts:71

#### Parameters

##### source

[`TextureSource`](TextureSource.md)

#### Returns

`GlTexture`

***

### getPixels()

> **getPixels**(`texture`): [`GetPixelsOutput`](../type-aliases/GetPixelsOutput.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/texture/GlTextureSystem.d.ts:73

#### Parameters

##### texture

[`Texture`](Texture.md)

#### Returns

[`GetPixelsOutput`](../type-aliases/GetPixelsOutput.md)

#### Implementation of

[`CanvasGenerator`](../interfaces/CanvasGenerator.md).[`getPixels`](../interfaces/CanvasGenerator.md#getpixels)

***

### initSource()

> **initSource**(`source`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/texture/GlTextureSystem.d.ts:47

Initializes a texture source, if it has already been initialized nothing will happen.

#### Parameters

##### source

[`TextureSource`](TextureSource.md)

The texture source to initialize.

#### Returns

`void`

The initialized texture source.

***

### onSourceUnload()

> `protected` **onSourceUnload**(`source`, `contextLost?`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/texture/GlTextureSystem.d.ts:56

#### Parameters

##### source

[`TextureSource`](TextureSource.md)

##### contextLost?

`boolean`

#### Returns

`void`

***

### onSourceUpdate()

> `protected` **onSourceUpdate**(`source`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/texture/GlTextureSystem.d.ts:57

#### Parameters

##### source

[`TextureSource`](TextureSource.md)

#### Returns

`void`

***

### onStyleChange()

> `protected` **onStyleChange**(`source`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/texture/GlTextureSystem.d.ts:54

#### Parameters

##### source

[`TextureSource`](TextureSource.md)

#### Returns

`void`

***

### onUpdateMipmaps()

> `protected` **onUpdateMipmaps**(`source`, `bind?`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/texture/GlTextureSystem.d.ts:58

#### Parameters

##### source

[`TextureSource`](TextureSource.md)

##### bind?

`boolean`

#### Returns

`void`

***

### resetState()

> **resetState**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/texture/GlTextureSystem.d.ts:75

#### Returns

`void`

***

### unbind()

> **unbind**(`texture`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/texture/GlTextureSystem.d.ts:51

#### Parameters

##### texture

[`BindableTexture`](../interfaces/BindableTexture.md)

#### Returns

`void`

***

### updateStyle()

> `protected` **updateStyle**(`source`, `firstCreation`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/texture/GlTextureSystem.d.ts:55

#### Parameters

##### source

[`TextureSource`](TextureSource.md)

##### firstCreation

`boolean`

#### Returns

`void`
