[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / GpuContextOptions

# Interface: GpuContextOptions

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/GpuDeviceSystem.d.ts:27

Options for the WebGPU context.

## Advanced

## Properties

### forceFallbackAdapter

> **forceFallbackAdapter**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/GpuDeviceSystem.d.ts:40

Force the use of the fallback adapter

***

### gpu?

> `optional` **gpu?**: [`GPU`](GPU.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/GpuDeviceSystem.d.ts:42

Using shared device and adaptor from other engine

***

### powerPreference?

> `optional` **powerPreference?**: [`GpuPowerPreference`](../type-aliases/GpuPowerPreference.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/GpuDeviceSystem.d.ts:35

An optional hint indicating what configuration of GPU
is suitable for the WebGPU context, can be `'high-performance'` or `'low-power'`.
Setting to `'high-performance'` will prioritize rendering performance over power consumption,
while setting to `'low-power'` will prioritize power saving over rendering performance.
