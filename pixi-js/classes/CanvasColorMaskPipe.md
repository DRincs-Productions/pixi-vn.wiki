[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / CanvasColorMaskPipe

# Class: CanvasColorMaskPipe

Defined in: node\_modules/pixi.js/lib/rendering/mask/color/CanvasColorMaskPipe.d.ts:9

**`Internal`**

## Implements

- [`InstructionPipe`](../interfaces/InstructionPipe.md)\<[`ColorMaskInstruction`](../interfaces/ColorMaskInstruction.md)\>

## Constructors

### Constructor

> **new CanvasColorMaskPipe**(`renderer`): `CanvasColorMaskPipe`

Defined in: node\_modules/pixi.js/lib/rendering/mask/color/CanvasColorMaskPipe.d.ts:19

#### Parameters

##### renderer

[`Renderer`](../type-aliases/Renderer.md)

#### Returns

`CanvasColorMaskPipe`

## Methods

### buildStart()

> **buildStart**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/mask/color/CanvasColorMaskPipe.d.ts:20

#### Returns

`void`

#### Implementation of

[`InstructionPipe`](../interfaces/InstructionPipe.md).[`buildStart`](../interfaces/InstructionPipe.md#buildstart)

***

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/mask/color/CanvasColorMaskPipe.d.ts:24

#### Returns

`void`

***

### execute()

> **execute**(`_instruction`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/mask/color/CanvasColorMaskPipe.d.ts:23

this is where the actual instruction is executed - eg make the draw call
activate a filter. Any instructions that have the same renderPipeId have their
execute method called

#### Parameters

##### \_instruction

[`ColorMaskInstruction`](../interfaces/ColorMaskInstruction.md)

#### Returns

`void`

#### Implementation of

[`InstructionPipe`](../interfaces/InstructionPipe.md).[`execute`](../interfaces/InstructionPipe.md#execute)

***

### pop()

> **pop**(`_mask`, `_container`, `instructionSet`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/mask/color/CanvasColorMaskPipe.d.ts:22

Used by effect pipes to pop effects from the renderer.

#### Parameters

##### \_mask

[`Effect`](../interfaces/Effect.md)

##### \_container

[`Container`](Container.md)

##### instructionSet

[`InstructionSet`](InstructionSet.md)

the instruction set currently being built

#### Returns

`void`

#### Implementation of

[`InstructionPipe`](../interfaces/InstructionPipe.md).[`pop`](../interfaces/InstructionPipe.md#pop)

***

### push()

> **push**(`mask`, `_container`, `instructionSet`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/mask/color/CanvasColorMaskPipe.d.ts:21

Used by the effect pipes push and pop effects to the renderer. A push effect allows
the renderer to change its state to support the effect. A pop effect allows the renderer
to return to its previous state. An example of this would be the filter effect.

#### Parameters

##### mask

[`Effect`](../interfaces/Effect.md)

##### \_container

[`Container`](Container.md)

##### instructionSet

[`InstructionSet`](InstructionSet.md)

the instruction set currently being built

#### Returns

`void`

#### Implementation of

[`InstructionPipe`](../interfaces/InstructionPipe.md).[`push`](../interfaces/InstructionPipe.md#push)
