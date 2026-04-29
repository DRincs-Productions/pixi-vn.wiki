[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / GlStencilSystem

# Class: GlStencilSystem

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/GlStencilSystem.d.ts:11

This manages the stencil buffer. Used primarily for masking

## Advanced

## Implements

- [`System`](../interfaces/System.md)

## Constructors

### Constructor

> **new GlStencilSystem**(`renderer`): `GlStencilSystem`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/GlStencilSystem.d.ts:23

#### Parameters

##### renderer

[`WebGLRenderer`](WebGLRenderer.md)

#### Returns

`GlStencilSystem`

## Properties

### destroy?

> `optional` **destroy?**: () => `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/GlStencilSystem.d.ts:28

Generic destroy methods to be overridden by the subclass

#### Returns

`void`

#### Implementation of

[`System`](../interfaces/System.md).[`destroy`](../interfaces/System.md#destroy)

## Methods

### contextChange()

> `protected` **contextChange**(`gl`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/GlStencilSystem.d.ts:24

#### Parameters

##### gl

`WebGLRenderingContext`

#### Returns

`void`

***

### onRenderTargetChange()

> `protected` **onRenderTargetChange**(`renderTarget`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/GlStencilSystem.d.ts:25

#### Parameters

##### renderTarget

[`RenderTarget`](RenderTarget.md)

#### Returns

`void`

***

### resetState()

> **resetState**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/GlStencilSystem.d.ts:26

#### Returns

`void`

***

### setStencilMode()

> **setStencilMode**(`stencilMode`, `stencilReference`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/GlStencilSystem.d.ts:27

#### Parameters

##### stencilMode

[`STENCIL_MODES`](../enumerations/STENCIL_MODES.md)

##### stencilReference

`number`

#### Returns

`void`
