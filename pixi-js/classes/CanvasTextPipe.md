[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / CanvasTextPipe

# Class: CanvasTextPipe

Defined in: node\_modules/pixi.js/lib/scene/text/canvas/CanvasTextPipe.d.ts:8

**`Internal`**

## Implements

- [`RenderPipe`](../interfaces/RenderPipe.md)\<[`Text`](Text.md)\>

## Constructors

### Constructor

> **new CanvasTextPipe**(`renderer`): `CanvasTextPipe`

Defined in: node\_modules/pixi.js/lib/scene/text/canvas/CanvasTextPipe.d.ts:16

#### Parameters

##### renderer

[`Renderer`](../type-aliases/Renderer.md)

#### Returns

`CanvasTextPipe`

## Methods

### addRenderable()

> **addRenderable**(`text`, `instructionSet`): `void`

Defined in: node\_modules/pixi.js/lib/scene/text/canvas/CanvasTextPipe.d.ts:19

This is where the renderable is added to the instruction set. This is called once per renderable.
For instance, a MeshRenderPipe could be used to enqueue a 'draw mesh' command
to the rendering instruction set, catering to the rendering of mesh geometry.
In more complex scenarios, such as the SpritePipe, this seamlessly coordinates
with a batchPipe to efficiently batch and add batch instructions to the instructions set

Add is called when the instructions set is being built.

#### Parameters

##### text

[`Text`](Text.md)

##### instructionSet

[`InstructionSet`](InstructionSet.md)

the instruction set currently being built

#### Returns

`void`

#### Implementation of

[`RenderPipe`](../interfaces/RenderPipe.md).[`addRenderable`](../interfaces/RenderPipe.md#addrenderable)

***

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/text/canvas/CanvasTextPipe.d.ts:25

#### Returns

`void`

***

### initGpuText()

> **initGpuText**(`text`): [`BatchableText`](BatchableText.md)

Defined in: node\_modules/pixi.js/lib/scene/text/canvas/CanvasTextPipe.d.ts:23

#### Parameters

##### text

[`Text`](Text.md)

#### Returns

[`BatchableText`](BatchableText.md)

***

### onTextUnload()

> `protected` **onTextUnload**(`text`): `void`

Defined in: node\_modules/pixi.js/lib/scene/text/canvas/CanvasTextPipe.d.ts:24

#### Parameters

##### text

[`Text`](Text.md)

#### Returns

`void`

***

### resolutionChange()

> `protected` **resolutionChange**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/text/canvas/CanvasTextPipe.d.ts:17

#### Returns

`void`

***

### updateRenderable()

> **updateRenderable**(`text`): `void`

Defined in: node\_modules/pixi.js/lib/scene/text/canvas/CanvasTextPipe.d.ts:20

Called whenever a renderable has been been updated, eg its position has changed.
This is only called in the render loop if the instructions set is being reused
from the last frame. Otherwise addRenderable is called.

#### Parameters

##### text

[`Text`](Text.md)

#### Returns

`void`

#### Implementation of

[`RenderPipe`](../interfaces/RenderPipe.md).[`updateRenderable`](../interfaces/RenderPipe.md#updaterenderable)

***

### validateRenderable()

> **validateRenderable**(`text`): `boolean`

Defined in: node\_modules/pixi.js/lib/scene/text/canvas/CanvasTextPipe.d.ts:18

This function is called when the renderer is determining if it can use the same instruction set again to
improve performance. If this function returns true, the renderer will rebuild the whole instruction set
for the scene. This is only called if the scene has not its changed its structure .

#### Parameters

##### text

[`Text`](Text.md)

#### Returns

`boolean`

#### Implementation of

[`RenderPipe`](../interfaces/RenderPipe.md).[`validateRenderable`](../interfaces/RenderPipe.md#validaterenderable)
