[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / BatcherPipe

# Class: BatcherPipe

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/BatcherPipe.d.ts:24

A pipe that batches elements into batches and sends them to the renderer.

You can install new Batchers using ExtensionType.Batcher. Each render group will
have a default batcher and any required ones will be created on demand.

## Advanced

## Implements

- [`InstructionPipe`](../interfaces/InstructionPipe.md)\<[`Batch`](Batch.md)\>
- [`BatchPipe`](../interfaces/BatchPipe.md)

## Constructors

### Constructor

> **new BatcherPipe**(`renderer`, `adaptor`): `BatcherPipe`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/BatcherPipe.d.ts:40

#### Parameters

##### renderer

[`Renderer`](../type-aliases/Renderer.md)

##### adaptor

[`BatcherAdaptor`](../interfaces/BatcherAdaptor.md)

#### Returns

`BatcherPipe`

## Properties

### renderer

> **renderer**: [`Renderer`](../type-aliases/Renderer.md)

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/BatcherPipe.d.ts:31

***

### state

> **state**: [`State`](State.md)

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/BatcherPipe.d.ts:30

***

### \_availableBatchers

> `static` **\_availableBatchers**: `Record`\<`string`, () => [`Batcher`](Batcher.md)\>

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/BatcherPipe.d.ts:38

## Methods

### addToBatch()

> **addToBatch**(`batchableObject`, `instructionSet`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/BatcherPipe.d.ts:42

Add a add a batchable object to the batch.

#### Parameters

##### batchableObject

[`BatchableElement`](../interfaces/BatchableElement.md)

##### instructionSet

[`InstructionSet`](InstructionSet.md)

the instruction set currently being built

#### Returns

`void`

#### Implementation of

[`BatchPipe`](../interfaces/BatchPipe.md).[`addToBatch`](../interfaces/BatchPipe.md#addtobatch)

***

### break()

> **break**(`instructionSet`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/BatcherPipe.d.ts:43

Forces the batch to break. This can happen if for example you need to render everything and then
change the render target.

#### Parameters

##### instructionSet

[`InstructionSet`](InstructionSet.md)

the instruction set currently being built

#### Returns

`void`

#### Implementation of

[`BatchPipe`](../interfaces/BatchPipe.md).[`break`](../interfaces/BatchPipe.md#break)

***

### buildEnd()

> **buildEnd**(`instructionSet`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/BatcherPipe.d.ts:44

#### Parameters

##### instructionSet

[`InstructionSet`](InstructionSet.md)

#### Returns

`void`

#### Implementation of

[`InstructionPipe`](../interfaces/InstructionPipe.md).[`buildEnd`](../interfaces/InstructionPipe.md#buildend)

***

### buildStart()

> **buildStart**(`instructionSet`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/BatcherPipe.d.ts:41

#### Parameters

##### instructionSet

[`InstructionSet`](InstructionSet.md)

#### Returns

`void`

#### Implementation of

[`InstructionPipe`](../interfaces/InstructionPipe.md).[`buildStart`](../interfaces/InstructionPipe.md#buildstart)

***

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/BatcherPipe.d.ts:47

#### Returns

`void`

***

### execute()

> **execute**(`batch`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/BatcherPipe.d.ts:46

this is where the actual instruction is executed - eg make the draw call
activate a filter. Any instructions that have the same renderPipeId have their
execute method called

#### Parameters

##### batch

[`Batch`](Batch.md)

#### Returns

`void`

#### Implementation of

[`InstructionPipe`](../interfaces/InstructionPipe.md).[`execute`](../interfaces/InstructionPipe.md#execute)

***

### upload()

> **upload**(`instructionSet`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/BatcherPipe.d.ts:45

called just before we execute the draw calls , this is where the pipes have an opportunity to
upload data to the GPU. This is only called if data changes.

#### Parameters

##### instructionSet

[`InstructionSet`](InstructionSet.md)

the instruction set currently being built

#### Returns

`void`

#### Implementation of

[`InstructionPipe`](../interfaces/InstructionPipe.md).[`upload`](../interfaces/InstructionPipe.md#upload)

***

### getBatcher()

> `static` **getBatcher**(`name`): [`Batcher`](Batcher.md)

Defined in: node\_modules/pixi.js/lib/rendering/batcher/shared/BatcherPipe.d.ts:39

#### Parameters

##### name

`string`

#### Returns

[`Batcher`](Batcher.md)
