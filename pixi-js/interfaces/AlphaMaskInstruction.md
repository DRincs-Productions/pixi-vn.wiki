[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / AlphaMaskInstruction

# Interface: AlphaMaskInstruction

Defined in: node\_modules/pixi.js/lib/rendering/mask/alpha/AlphaMaskPipe.d.ts:28

**`Internal`**

## Extends

- [`Instruction`](Instruction.md)

## Properties

### action

> **action**: `MaskMode`

Defined in: node\_modules/pixi.js/lib/rendering/mask/alpha/AlphaMaskPipe.d.ts:30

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

Defined in: node\_modules/pixi.js/lib/rendering/mask/alpha/AlphaMaskPipe.d.ts:32

***

### mask

> **mask**: [`AlphaMask`](../classes/AlphaMask.md)

Defined in: node\_modules/pixi.js/lib/rendering/mask/alpha/AlphaMaskPipe.d.ts:31

***

### maskedContainer

> **maskedContainer**: [`Container`](../classes/Container.md)

Defined in: node\_modules/pixi.js/lib/rendering/mask/alpha/AlphaMaskPipe.d.ts:33

***

### renderMask

> **renderMask**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/mask/alpha/AlphaMaskPipe.d.ts:34

***

### renderPipeId

> **renderPipeId**: `"alphaMask"`

Defined in: node\_modules/pixi.js/lib/rendering/mask/alpha/AlphaMaskPipe.d.ts:29

a the id of the render pipe that can run this instruction

#### Overrides

[`Instruction`](Instruction.md).[`renderPipeId`](Instruction.md#renderpipeid)
