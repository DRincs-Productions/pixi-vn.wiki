[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / Instruction

# Interface: Instruction

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/instructions/Instruction.d.ts:6

An instruction that can be executed by the renderer

## Advanced

## Extended by

- [`FilterInstruction`](FilterInstruction.md)
- [`AlphaMaskInstruction`](AlphaMaskInstruction.md)
- [`ColorMaskInstruction`](ColorMaskInstruction.md)
- [`StencilMaskInstruction`](StencilMaskInstruction.md)

## Properties

### action?

> `optional` **action?**: `string`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/instructions/Instruction.d.ts:10

the name of the instruction

***

### canBundle

> **canBundle**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/instructions/Instruction.d.ts:12

true if this instruction can be compiled into a WebGPU bundle

***

### renderPipeId

> **renderPipeId**: `string`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/instructions/Instruction.d.ts:8

a the id of the render pipe that can run this instruction
