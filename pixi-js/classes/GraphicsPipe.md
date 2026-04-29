[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / GraphicsPipe

# Class: GraphicsPipe

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/GraphicsPipe.d.ts:29

**`Internal`**

## Implements

- [`RenderPipe`](../interfaces/RenderPipe.md)\<[`Graphics`](Graphics.md)\>

## Constructors

### Constructor

> **new GraphicsPipe**(`renderer`, `adaptor`): `GraphicsPipe`

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/GraphicsPipe.d.ts:39

#### Parameters

##### renderer

[`Renderer`](../type-aliases/Renderer.md)

##### adaptor

[`GraphicsAdaptor`](../interfaces/GraphicsAdaptor.md)

#### Returns

`GraphicsPipe`

## Properties

### renderer

> **renderer**: [`Renderer`](../type-aliases/Renderer.md)

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/GraphicsPipe.d.ts:35

***

### state

> **state**: [`State`](State.md)

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/GraphicsPipe.d.ts:36

## Methods

### addRenderable()

> **addRenderable**(`graphics`, `instructionSet`): `void`

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/GraphicsPipe.d.ts:42

This is where the renderable is added to the instruction set. This is called once per renderable.
For instance, a MeshRenderPipe could be used to enqueue a 'draw mesh' command
to the rendering instruction set, catering to the rendering of mesh geometry.
In more complex scenarios, such as the SpritePipe, this seamlessly coordinates
with a batchPipe to efficiently batch and add batch instructions to the instructions set

Add is called when the instructions set is being built.

#### Parameters

##### graphics

[`Graphics`](Graphics.md)

##### instructionSet

[`InstructionSet`](InstructionSet.md)

the instruction set currently being built

#### Returns

`void`

#### Implementation of

[`RenderPipe`](../interfaces/RenderPipe.md).[`addRenderable`](../interfaces/RenderPipe.md#addrenderable)

***

### contextChange()

> **contextChange**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/GraphicsPipe.d.ts:40

#### Returns

`void`

***

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/GraphicsPipe.d.ts:50

#### Returns

`void`

***

### execute()

> **execute**(`graphics`): `void`

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/GraphicsPipe.d.ts:44

#### Parameters

##### graphics

[`Graphics`](Graphics.md)

#### Returns

`void`

***

### updateRenderable()

> **updateRenderable**(`graphics`): `void`

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/GraphicsPipe.d.ts:43

Called whenever a renderable has been been updated, eg its position has changed.
This is only called in the render loop if the instructions set is being reused
from the last frame. Otherwise addRenderable is called.

#### Parameters

##### graphics

[`Graphics`](Graphics.md)

#### Returns

`void`

#### Implementation of

[`RenderPipe`](../interfaces/RenderPipe.md).[`updateRenderable`](../interfaces/RenderPipe.md#updaterenderable)

***

### validateRenderable()

> **validateRenderable**(`graphics`): `boolean`

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/GraphicsPipe.d.ts:41

This function is called when the renderer is determining if it can use the same instruction set again to
improve performance. If this function returns true, the renderer will rebuild the whole instruction set
for the scene. This is only called if the scene has not its changed its structure .

#### Parameters

##### graphics

[`Graphics`](Graphics.md)

#### Returns

`boolean`

#### Implementation of

[`RenderPipe`](../interfaces/RenderPipe.md).[`validateRenderable`](../interfaces/RenderPipe.md#validaterenderable)
