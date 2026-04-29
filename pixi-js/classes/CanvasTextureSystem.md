[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / CanvasTextureSystem

# Class: CanvasTextureSystem

Defined in: node\_modules/pixi.js/lib/rendering/renderers/canvas/texture/CanvasTextureSystem.d.ts:13

Texture helper system for CanvasRenderer.

## Advanced

## Implements

- [`System`](../interfaces/System.md)
- [`CanvasGenerator`](../interfaces/CanvasGenerator.md)

## Constructors

### Constructor

> **new CanvasTextureSystem**(`renderer`): `CanvasTextureSystem`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/canvas/texture/CanvasTextureSystem.d.ts:22

#### Parameters

##### renderer

[`CanvasRenderer`](CanvasRenderer.md)

The owning CanvasRenderer.

#### Returns

`CanvasTextureSystem`

## Methods

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/canvas/texture/CanvasTextureSystem.d.ts:41

Destroys the system (no-op for canvas).

#### Returns

`void`

#### Implementation of

[`System`](../interfaces/System.md).[`destroy`](../interfaces/System.md#destroy)

***

### generateCanvas()

> **generateCanvas**(`texture`): [`ICanvas`](../interfaces/ICanvas.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/canvas/texture/CanvasTextureSystem.d.ts:34

Creates a canvas containing the texture's frame.

#### Parameters

##### texture

[`Texture`](Texture.md)

Texture to render.

#### Returns

[`ICanvas`](../interfaces/ICanvas.md)

#### Implementation of

[`CanvasGenerator`](../interfaces/CanvasGenerator.md).[`generateCanvas`](../interfaces/CanvasGenerator.md#generatecanvas)

***

### getPixels()

> **getPixels**(`texture`): [`GetPixelsOutput`](../type-aliases/GetPixelsOutput.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/canvas/texture/CanvasTextureSystem.d.ts:39

Reads pixel data from a texture.

#### Parameters

##### texture

[`Texture`](Texture.md)

Texture to read.

#### Returns

[`GetPixelsOutput`](../type-aliases/GetPixelsOutput.md)

#### Implementation of

[`CanvasGenerator`](../interfaces/CanvasGenerator.md).[`getPixels`](../interfaces/CanvasGenerator.md#getpixels)

***

### init()

> **init**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/canvas/texture/CanvasTextureSystem.d.ts:24

Initializes the system (no-op for canvas).

#### Returns

`void`

#### Implementation of

[`System`](../interfaces/System.md).[`init`](../interfaces/System.md#init)

***

### initSource()

> **initSource**(`_source`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/canvas/texture/CanvasTextureSystem.d.ts:29

Initializes a texture source (no-op for canvas).

#### Parameters

##### \_source

[`TextureSource`](TextureSource.md)

Texture source.

#### Returns

`void`
