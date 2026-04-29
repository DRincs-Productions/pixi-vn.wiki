[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / StencilMaskInstruction

# Interface: StencilMaskInstruction

Defined in: node\_modules/pixi.js/lib/rendering/mask/stencil/StencilMaskTypes.d.ts:6

**`Internal`**

## Extends

- [`Instruction`](Instruction.md)

## Properties

### action

> **action**: [`MaskMode`](../type-aliases/MaskMode.md)

Defined in: node\_modules/pixi.js/lib/rendering/mask/stencil/StencilMaskTypes.d.ts:8

the name of the instruction

#### Overrides

[`Instruction`](Instruction.md).[`action`](Instruction.md#action)

***

### canBundle

> **canBundle**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/instructions/Instruction.d.ts:12

true if this instruction can be compiled into a WebGPU bundle

#### Inherited from

[`Instruction`](Instruction.md).[`canBundle`](Instruction.md#canbundle)

***

### inverse

> **inverse**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/mask/stencil/StencilMaskTypes.d.ts:9

***

### mask

> **mask**: [`StencilMask`](../classes/StencilMask.md)

Defined in: node\_modules/pixi.js/lib/rendering/mask/stencil/StencilMaskTypes.d.ts:10

***

### renderPipeId

> **renderPipeId**: `"stencilMask"`

Defined in: node\_modules/pixi.js/lib/rendering/mask/stencil/StencilMaskTypes.d.ts:7

a the id of the render pipe that can run this instruction

#### Overrides

[`Instruction`](Instruction.md).[`renderPipeId`](Instruction.md#renderpipeid)
