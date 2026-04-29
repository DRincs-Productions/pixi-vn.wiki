[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / RendererInitHook

# Class: RendererInitHook

Defined in: node\_modules/pixi.js/lib/utils/global/globalHooks.d.ts:25

**`Internal`**

Calls global __PIXI_RENDERER_INIT__ hook with the renderer instance, after the renderer is initialized.

## Implements

- [`System`](../interfaces/System.md)

## Constructors

### Constructor

> **new RendererInitHook**(`renderer`): `RendererInitHook`

Defined in: node\_modules/pixi.js/lib/utils/global/globalHooks.d.ts:33

#### Parameters

##### renderer

[`Renderer`](../type-aliases/Renderer.md)

#### Returns

`RendererInitHook`

## Methods

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/utils/global/globalHooks.d.ts:35

Generic destroy methods to be overridden by the subclass

#### Returns

`void`

#### Implementation of

[`System`](../interfaces/System.md).[`destroy`](../interfaces/System.md#destroy)

***

### init()

> **init**(): `void`

Defined in: node\_modules/pixi.js/lib/utils/global/globalHooks.d.ts:34

#### Returns

`void`

#### Implementation of

[`System`](../interfaces/System.md).[`init`](../interfaces/System.md#init)
