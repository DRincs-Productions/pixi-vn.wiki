[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / GpuUniformBatchPipe

# Class: GpuUniformBatchPipe

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/GpuUniformBatchPipe.d.ts:7

**`Internal`**

## Constructors

### Constructor

> **new GpuUniformBatchPipe**(`renderer`): `GpuUniformBatchPipe`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/GpuUniformBatchPipe.d.ts:19

#### Parameters

##### renderer

[`WebGPURenderer`](WebGPURenderer.md)

#### Returns

`GpuUniformBatchPipe`

## Methods

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/GpuUniformBatchPipe.d.ts:29

#### Returns

`void`

***

### getArrayBindGroup()

> **getArrayBindGroup**(`data`): [`BindGroup`](BindGroup.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/GpuUniformBatchPipe.d.ts:24

#### Parameters

##### data

`Float32Array`

#### Returns

[`BindGroup`](BindGroup.md)

***

### getArrayBufferResource()

> **getArrayBufferResource**(`data`): [`BufferResource`](BufferResource.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/GpuUniformBatchPipe.d.ts:25

#### Parameters

##### data

`Float32Array`

#### Returns

[`BufferResource`](BufferResource.md)

***

### getUboResource()

> **getUboResource**(`group`): [`BufferResource`](BufferResource.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/GpuUniformBatchPipe.d.ts:23

#### Parameters

##### group

[`UniformGroup`](UniformGroup.md)\<`any`\>

#### Returns

[`BufferResource`](BufferResource.md)

***

### getUniformBindGroup()

> **getUniformBindGroup**(`group`, `duplicate`): [`BindGroup`](BindGroup.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/GpuUniformBatchPipe.d.ts:22

#### Parameters

##### group

[`UniformGroup`](UniformGroup.md)\<`any`\>

##### duplicate

`boolean`

#### Returns

[`BindGroup`](BindGroup.md)

***

### renderEnd()

> **renderEnd**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/GpuUniformBatchPipe.d.ts:20

#### Returns

`void`
