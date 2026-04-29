[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / GCable

# Interface: GCable

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/GCSystem.d.ts:23

Interface for resources that can be garbage collected.

## Advanced

## Extends

- [`GPUDataOwner`](GPUDataOwner.md)

## Extended by

- [`ViewContainer`](../classes/ViewContainer.md)

## Properties

### \_gcData?

> `optional` **\_gcData?**: [`GCData`](GCData.md) \| `null`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/GCSystem.d.ts:27

GC tracking data, null if not being tracked

***

### \_gcLastUsed

> **\_gcLastUsed**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/GCSystem.d.ts:25

Timestamp of last use

***

### \_gpuData

> **\_gpuData**: `Record`\<`number`, `GPU_DATA`\>

Defined in: node\_modules/pixi.js/lib/rendering/renderers/types.d.ts:66

#### Inherited from

[`GPUDataOwner`](GPUDataOwner.md).[`_gpuData`](GPUDataOwner.md#_gpudata)

***

### autoGarbageCollect?

> `optional` **autoGarbageCollect?**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/GCSystem.d.ts:29

If set to true, the resource will be garbage collected automatically when it is not used.

***

### unload

> **unload**: () => `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/types.d.ts:67

#### Returns

`void`

#### Inherited from

[`GPUDataOwner`](GPUDataOwner.md).[`unload`](GPUDataOwner.md#unload)

## Methods

### \_onTouch()?

> `optional` **\_onTouch**(`now`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/GCSystem.d.ts:31

An optional callback for when an item is touched

#### Parameters

##### now

`number`

#### Returns

`void`
