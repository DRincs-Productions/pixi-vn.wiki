[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / CanvasGraphicsContextSystem

# Class: CanvasGraphicsContextSystem

Defined in: node\_modules/pixi.js/lib/scene/graphics/canvas/CanvasGraphicsContextSystem.d.ts:57

A system that manages the rendering of GraphicsContexts for Canvas2D.

## Advanced

## Implements

- [`System`](../interfaces/System.md)\<[`GraphicsContextSystemOptions`](../interfaces/GraphicsContextSystemOptions.md)\>

## Constructors

### Constructor

> **new CanvasGraphicsContextSystem**(`renderer`): `CanvasGraphicsContextSystem`

Defined in: node\_modules/pixi.js/lib/scene/graphics/canvas/CanvasGraphicsContextSystem.d.ts:67

#### Parameters

##### renderer

[`Renderer`](../type-aliases/Renderer.md)

#### Returns

`CanvasGraphicsContextSystem`

## Properties

### defaultOptions

> `readonly` `static` **defaultOptions**: [`GraphicsContextSystemOptions`](../interfaces/GraphicsContextSystemOptions.md)

Defined in: node\_modules/pixi.js/lib/scene/graphics/canvas/CanvasGraphicsContextSystem.d.ts:64

The default options for the GraphicsContextSystem.

## Methods

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/graphics/canvas/CanvasGraphicsContextSystem.d.ts:96

Generic destroy methods to be overridden by the subclass

#### Returns

`void`

#### Implementation of

[`System`](../interfaces/System.md).[`destroy`](../interfaces/System.md#destroy)

***

### getContextRenderData()

> **getContextRenderData**(`context`): `CanvasGraphicsContextRenderData`

Defined in: node\_modules/pixi.js/lib/scene/graphics/canvas/CanvasGraphicsContextSystem.d.ts:78

**`Internal`**

Returns the render data for a given GraphicsContext.

#### Parameters

##### context

[`GraphicsContext`](GraphicsContext.md)

The GraphicsContext to get the render data for.

#### Returns

`CanvasGraphicsContextRenderData`

***

### getGpuContext()

> **getGpuContext**(`context`): `CanvasGraphicsContext`

Defined in: node\_modules/pixi.js/lib/scene/graphics/canvas/CanvasGraphicsContextSystem.d.ts:93

**`Internal`**

Returns the CanvasGraphicsContext for a given GraphicsContext.
If it does not exist, it will initialize a new one.

#### Parameters

##### context

[`GraphicsContext`](GraphicsContext.md)

The GraphicsContext to get the CanvasGraphicsContext for.

#### Returns

`CanvasGraphicsContext`

The CanvasGraphicsContext for the given GraphicsContext.

***

### updateGpuContext()

> **updateGpuContext**(`context`): `CanvasGraphicsContext`

Defined in: node\_modules/pixi.js/lib/scene/graphics/canvas/CanvasGraphicsContextSystem.d.ts:85

**`Internal`**

Updates the GPU context for a given GraphicsContext.

#### Parameters

##### context

[`GraphicsContext`](GraphicsContext.md)

The GraphicsContext to update.

#### Returns

`CanvasGraphicsContext`

The updated CanvasGraphicsContext.
