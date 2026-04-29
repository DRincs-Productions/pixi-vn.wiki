[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / Batch

# Class: Batch

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:23

A batch pool is used to store batches when they are not currently in use.

## Advanced

## Implements

- [`Instruction`](../interfaces/Instruction.md)

## Constructors

### Constructor

> **new Batch**(): `Batch`

#### Returns

`Batch`

## Properties

### action

> **action**: [`BatchAction`](../type-aliases/BatchAction.md)

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:25

the name of the instruction

#### Implementation of

[`Instruction`](../interfaces/Instruction.md).[`action`](../interfaces/Instruction.md#action)

***

### batcher

> **batcher**: [`Batcher`](Batcher.md)

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:44

***

### bindGroup

> **bindGroup**: [`BindGroup`](BindGroup.md)

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:43

breaking rules slightly here in the name of performance..
storing references to these bindgroups here is just faster for access!
keeps a reference to the bind group to set when rendering this batch for WebGPU. Will be null if using WebGl.

***

### blendMode

> **blendMode**: [`BLEND_MODES`](../type-aliases/BLEND_MODES.md)

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:29

***

### canBundle

> **canBundle**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:31

true if this instruction can be compiled into a WebGPU bundle

#### Implementation of

[`Instruction`](../interfaces/Instruction.md).[`canBundle`](../interfaces/Instruction.md#canbundle)

***

### elements

> **elements**: [`BatchableElement`](../interfaces/BatchableElement.md)[]

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:46

Elements contained in this batch. Used by the Canvas renderer.

***

### gpuBindGroup

> **gpuBindGroup**: `GPUBindGroup`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:37

breaking rules slightly here in the name of performance..
storing references to these bindgroups here is just faster for access!
keeps a reference to the GPU bind group to set when rendering this batch for WebGPU. Will be null is using WebGL.

***

### renderPipeId

> **renderPipeId**: `string`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:24

a the id of the render pipe that can run this instruction

#### Implementation of

[`Instruction`](../interfaces/Instruction.md).[`renderPipeId`](../interfaces/Instruction.md#renderpipeid)

***

### size

> **size**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:27

***

### start

> **start**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:26

***

### textures

> **textures**: [`BatchTextureArray`](BatchTextureArray.md)

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:28

***

### topology

> **topology**: [`Topology`](../type-aliases/Topology.md)

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:30

## Methods

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/Batcher.d.ts:47

#### Returns

`void`
