[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / GpuStateSystem

# Class: GpuStateSystem

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/state/GpuStateSystem.d.ts:11

System plugin to the renderer to manage WebGL state machines.

## Advanced

## Implements

- [`System`](../interfaces/System.md)

## Constructors

### Constructor

> **new GpuStateSystem**(): `GpuStateSystem`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/state/GpuStateSystem.d.ts:46

#### Returns

`GpuStateSystem`

## Properties

### \_blendEq

> `protected` **\_blendEq**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/state/GpuStateSystem.d.ts:34

Whether current blend equation is different

***

### blendMode

> `readonly` **blendMode**: [`BLEND_MODES`](../type-aliases/BLEND_MODES.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/state/GpuStateSystem.d.ts:32

Blend mode

#### Default

```ts
'none'
@readonly
```

***

### defaultState

> `protected` `readonly` **defaultState**: [`State`](State.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/state/GpuStateSystem.d.ts:45

Default WebGL State

***

### gpu

> `protected` `readonly` **gpu**: [`GPU`](../interfaces/GPU.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/state/GpuStateSystem.d.ts:40

GL context

***

### polygonOffset

> `readonly` **polygonOffset**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/state/GpuStateSystem.d.ts:26

Polygon offset

***

### stateId

> `readonly` **stateId**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/state/GpuStateSystem.d.ts:21

State ID

## Methods

### contextChange()

> `protected` **contextChange**(`gpu`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/state/GpuStateSystem.d.ts:47

#### Parameters

##### gpu

[`GPU`](../interfaces/GPU.md)

#### Returns

`void`

***

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/state/GpuStateSystem.d.ts:54

Generic destroy methods to be overridden by the subclass

#### Returns

`void`

#### Implementation of

[`System`](../interfaces/System.md).[`destroy`](../interfaces/System.md#destroy)

***

### getColorTargets()

> **getColorTargets**(`state`, `count`): `GPUColorTargetState`[]

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/state/GpuStateSystem.d.ts:53

Gets the blend mode data for the current state

#### Parameters

##### state

[`State`](State.md)

The state to get the blend mode from

##### count

`number`

The number of color targets to create

#### Returns

`GPUColorTargetState`[]
