[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / GpuDeviceSystem

# Class: GpuDeviceSystem

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/GpuDeviceSystem.d.ts:50

System plugin to the renderer to manage the context.

## Advanced

## Implements

- [`System`](../interfaces/System.md)\<[`GpuContextOptions`](../interfaces/GpuContextOptions.md)\>

## Constructors

### Constructor

> **new GpuDeviceSystem**(`renderer`): `GpuDeviceSystem`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/GpuDeviceSystem.d.ts:65

#### Parameters

##### renderer

[`WebGPURenderer`](WebGPURenderer.md)

The renderer this System works for.

#### Returns

`GpuDeviceSystem`

## Properties

### gpu

> **gpu**: [`GPU`](../interfaces/GPU.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/GpuDeviceSystem.d.ts:59

The GPU device

***

### defaultOptions

> `static` **defaultOptions**: [`GpuContextOptions`](../interfaces/GpuContextOptions.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/GpuDeviceSystem.d.ts:57

The default options for the GpuDeviceSystem.

## Methods

### contextChange()

> `protected` **contextChange**(`gpu`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/GpuDeviceSystem.d.ts:71

Handle the context change event

#### Parameters

##### gpu

[`GPU`](../interfaces/GPU.md)

#### Returns

`void`

***

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/GpuDeviceSystem.d.ts:80

Generic destroy methods to be overridden by the subclass

#### Returns

`void`

#### Implementation of

[`System`](../interfaces/System.md).[`destroy`](../interfaces/System.md#destroy)

***

### init()

> **init**(`options`): `Promise`\<`void`\>

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/GpuDeviceSystem.d.ts:66

#### Parameters

##### options

[`GpuContextOptions`](../interfaces/GpuContextOptions.md)

#### Returns

`Promise`\<`void`\>

#### Implementation of

[`System`](../interfaces/System.md).[`init`](../interfaces/System.md#init)
