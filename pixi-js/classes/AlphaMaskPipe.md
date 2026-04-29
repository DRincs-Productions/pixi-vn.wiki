[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / AlphaMaskPipe

# Class: AlphaMaskPipe

Defined in: node\_modules/pixi.js/lib/rendering/mask/alpha/AlphaMaskPipe.d.ts:44

**`Internal`**

## Implements

- [`InstructionPipe`](../interfaces/InstructionPipe.md)\<[`AlphaMaskInstruction`](../interfaces/AlphaMaskInstruction.md)\>

## Constructors

### Constructor

> **new AlphaMaskPipe**(`renderer`): `AlphaMaskPipe`

Defined in: node\_modules/pixi.js/lib/rendering/mask/alpha/AlphaMaskPipe.d.ts:52

#### Parameters

##### renderer

[`Renderer`](../type-aliases/Renderer.md)

#### Returns

`AlphaMaskPipe`

## Methods

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/mask/alpha/AlphaMaskPipe.d.ts:56

#### Returns

`void`

***

### execute()

> **execute**(`instruction`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/mask/alpha/AlphaMaskPipe.d.ts:55

this is where the actual instruction is executed - eg make the draw call
activate a filter. Any instructions that have the same renderPipeId have their
execute method called

#### Parameters

##### instruction

[`AlphaMaskInstruction`](../interfaces/AlphaMaskInstruction.md)

the instruction to execute

#### Returns

`void`

#### Implementation of

[`InstructionPipe`](../interfaces/InstructionPipe.md).[`execute`](../interfaces/InstructionPipe.md#execute)

***

### pop()

> **pop**(`mask`, `_maskedContainer`, `instructionSet`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/mask/alpha/AlphaMaskPipe.d.ts:54

Used by effect pipes to pop effects from the renderer.

#### Parameters

##### mask

[`Effect`](../interfaces/Effect.md)

##### \_maskedContainer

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

> **push**(`mask`, `maskedContainer`, `instructionSet`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/mask/alpha/AlphaMaskPipe.d.ts:53

Used by the effect pipes push and pop effects to the renderer. A push effect allows
the renderer to change its state to support the effect. A pop effect allows the renderer
to return to its previous state. An example of this would be the filter effect.

#### Parameters

##### mask

[`Effect`](../interfaces/Effect.md)

##### maskedContainer

[`Container`](Container.md)

##### instructionSet

[`InstructionSet`](InstructionSet.md)

the instruction set currently being built

#### Returns

`void`

#### Implementation of

[`InstructionPipe`](../interfaces/InstructionPipe.md).[`push`](../interfaces/InstructionPipe.md#push)
