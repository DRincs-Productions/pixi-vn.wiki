[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / RenderGroupPipe

# Class: RenderGroupPipe

Defined in: node\_modules/pixi.js/lib/scene/container/RenderGroupPipe.d.ts:10

**`Internal`**

The RenderGroupPipe is a render pipe for rendering RenderGroups.

## Implements

- [`InstructionPipe`](../interfaces/InstructionPipe.md)\<[`RenderGroup`](RenderGroup.md)\>

## Constructors

### Constructor

> **new RenderGroupPipe**(`renderer`): `RenderGroupPipe`

Defined in: node\_modules/pixi.js/lib/scene/container/RenderGroupPipe.d.ts:16

#### Parameters

##### renderer

[`Renderer`](../type-aliases/Renderer.md)

#### Returns

`RenderGroupPipe`

## Properties

### extension

> `static` **extension**: `object`

Defined in: node\_modules/pixi.js/lib/scene/container/RenderGroupPipe.d.ts:11

#### name

> `readonly` **name**: `"renderGroup"`

#### type

> `readonly` **type**: readonly \[[`WebGLPipes`](../enumerations/ExtensionType.md#webglpipes), [`WebGPUPipes`](../enumerations/ExtensionType.md#webgpupipes), [`CanvasPipes`](../enumerations/ExtensionType.md#canvaspipes)\]

## Methods

### addRenderGroup()

> **addRenderGroup**(`renderGroup`, `instructionSet`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/RenderGroupPipe.d.ts:17

#### Parameters

##### renderGroup

[`RenderGroup`](RenderGroup.md)

##### instructionSet

[`InstructionSet`](InstructionSet.md)

#### Returns

`void`

***

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/RenderGroupPipe.d.ts:19

#### Returns

`void`

***

### execute()

> **execute**(`renderGroup`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/RenderGroupPipe.d.ts:18

this is where the actual instruction is executed - eg make the draw call
activate a filter. Any instructions that have the same renderPipeId have their
execute method called

#### Parameters

##### renderGroup

[`RenderGroup`](RenderGroup.md)

#### Returns

`void`

#### Implementation of

[`InstructionPipe`](../interfaces/InstructionPipe.md).[`execute`](../interfaces/InstructionPipe.md#execute)
