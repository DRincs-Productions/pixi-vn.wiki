[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / GpuStencilSystem

# Class: GpuStencilSystem

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/GpuStencilSystem.d.ts:11

This manages the stencil buffer. Used primarily for masking

## Advanced

## Implements

- [`System`](../interfaces/System.md)

## Constructors

### Constructor

> **new GpuStencilSystem**(`renderer`): `GpuStencilSystem`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/GpuStencilSystem.d.ts:20

#### Parameters

##### renderer

[`WebGPURenderer`](WebGPURenderer.md)

#### Returns

`GpuStencilSystem`

## Methods

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/GpuStencilSystem.d.ts:23

Generic destroy methods to be overridden by the subclass

#### Returns

`void`

#### Implementation of

[`System`](../interfaces/System.md).[`destroy`](../interfaces/System.md#destroy)

***

### onRenderTargetChange()

> `protected` **onRenderTargetChange**(`renderTarget`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/GpuStencilSystem.d.ts:21

#### Parameters

##### renderTarget

[`RenderTarget`](RenderTarget.md)

#### Returns

`void`

***

### setStencilMode()

> **setStencilMode**(`stencilMode`, `stencilReference`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/GpuStencilSystem.d.ts:22

#### Parameters

##### stencilMode

[`STENCIL_MODES`](../enumerations/STENCIL_MODES.md)

##### stencilReference

`number`

#### Returns

`void`
