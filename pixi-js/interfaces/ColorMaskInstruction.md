[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / ColorMaskInstruction

# Interface: ColorMaskInstruction

Defined in: node\_modules/pixi.js/lib/rendering/mask/color/ColorMaskTypes.d.ts:3

**`Internal`**

## Extends

- [`Instruction`](Instruction.md)

## Properties

### action?

> `optional` **action?**: `string`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/instructions/Instruction.d.ts:10

the name of the instruction

#### Inherited from

[`Instruction`](Instruction.md).[`action`](Instruction.md#action)

***

### canBundle

> **canBundle**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/instructions/Instruction.d.ts:12

true if this instruction can be compiled into a WebGPU bundle

#### Inherited from

[`Instruction`](Instruction.md).[`canBundle`](Instruction.md#canbundle)

***

### colorMask

> **colorMask**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/mask/color/ColorMaskTypes.d.ts:5

***

### renderPipeId

> **renderPipeId**: `"colorMask"`

Defined in: node\_modules/pixi.js/lib/rendering/mask/color/ColorMaskTypes.d.ts:4

a the id of the render pipe that can run this instruction

#### Overrides

[`Instruction`](Instruction.md).[`renderPipeId`](Instruction.md#renderpipeid)
