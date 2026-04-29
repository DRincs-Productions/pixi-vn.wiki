[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / GpuColorMaskSystem

# Class: GpuColorMaskSystem

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/GpuColorMaskSystem.d.ts:9

The system that handles color masking for the GPU.

## Advanced

## Implements

- [`System`](../interfaces/System.md)

## Constructors

### Constructor

> **new GpuColorMaskSystem**(`renderer`): `GpuColorMaskSystem`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/GpuColorMaskSystem.d.ts:17

#### Parameters

##### renderer

[`WebGPURenderer`](WebGPURenderer.md)

#### Returns

`GpuColorMaskSystem`

## Methods

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/GpuColorMaskSystem.d.ts:19

Generic destroy methods to be overridden by the subclass

#### Returns

`void`

#### Implementation of

[`System`](../interfaces/System.md).[`destroy`](../interfaces/System.md#destroy)

***

### setMask()

> **setMask**(`colorMask`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/GpuColorMaskSystem.d.ts:18

#### Parameters

##### colorMask

`number`

#### Returns

`void`
