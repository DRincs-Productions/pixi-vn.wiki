[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / BindGroupSystem

# Class: BindGroupSystem

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/BindGroupSystem.d.ts:12

This manages the WebGPU bind groups. this is how data is bound to a shader when rendering

## Advanced

## Implements

- [`System`](../interfaces/System.md)

## Constructors

### Constructor

> **new BindGroupSystem**(`renderer`): `BindGroupSystem`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/BindGroupSystem.d.ts:21

#### Parameters

##### renderer

[`WebGPURenderer`](WebGPURenderer.md)

#### Returns

`BindGroupSystem`

## Methods

### contextChange()

> `protected` **contextChange**(`gpu`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/BindGroupSystem.d.ts:22

#### Parameters

##### gpu

[`GPU`](../interfaces/GPU.md)

#### Returns

`void`

***

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/BindGroupSystem.d.ts:25

Generic destroy methods to be overridden by the subclass

#### Returns

`void`

#### Implementation of

[`System`](../interfaces/System.md).[`destroy`](../interfaces/System.md#destroy)

***

### getBindGroup()

> **getBindGroup**(`bindGroup`, `program`, `groupIndex`): `GPUBindGroup`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/BindGroupSystem.d.ts:23

#### Parameters

##### bindGroup

[`BindGroup`](BindGroup.md)

##### program

[`GpuProgram`](GpuProgram.md)

##### groupIndex

`number`

#### Returns

`GPUBindGroup`
