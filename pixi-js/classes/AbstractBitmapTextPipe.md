[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / AbstractBitmapTextPipe

# Abstract Class: AbstractBitmapTextPipe

Defined in: node\_modules/pixi.js/lib/scene/text-bitmap/AbstractBitmapTextPipe.d.ts:13

**`Internal`**

## Extended by

- [`CanvasBitmapTextPipe`](CanvasBitmapTextPipe.md)
- [`BitmapTextPipe`](BitmapTextPipe.md)

## Implements

- [`RenderPipe`](../interfaces/RenderPipe.md)\<[`BitmapText`](BitmapText.md)\>

## Constructors

### Constructor

> **new AbstractBitmapTextPipe**(`renderer`): `AbstractBitmapTextPipe`

Defined in: node\_modules/pixi.js/lib/scene/text-bitmap/AbstractBitmapTextPipe.d.ts:16

#### Parameters

##### renderer

[`Renderer`](../type-aliases/Renderer.md)

#### Returns

`AbstractBitmapTextPipe`

## Properties

### \_renderer

> `protected` **\_renderer**: [`Renderer`](../type-aliases/Renderer.md)

Defined in: node\_modules/pixi.js/lib/scene/text-bitmap/AbstractBitmapTextPipe.d.ts:14

## Methods

### addRenderable()

> **addRenderable**(`bitmapText`, `instructionSet`): `void`

Defined in: node\_modules/pixi.js/lib/scene/text-bitmap/AbstractBitmapTextPipe.d.ts:18

This is where the renderable is added to the instruction set. This is called once per renderable.
For instance, a MeshRenderPipe could be used to enqueue a 'draw mesh' command
to the rendering instruction set, catering to the rendering of mesh geometry.
In more complex scenarios, such as the SpritePipe, this seamlessly coordinates
with a batchPipe to efficiently batch and add batch instructions to the instructions set

Add is called when the instructions set is being built.

#### Parameters

##### bitmapText

[`BitmapText`](BitmapText.md)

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

Defined in: node\_modules/pixi.js/lib/scene/text-bitmap/AbstractBitmapTextPipe.d.ts:25

#### Returns

`void`

***

### getSdfShader()

> `abstract` `protected` **getSdfShader**(): [`SdfShader`](SdfShader.md) \| `null`

Defined in: node\_modules/pixi.js/lib/scene/text-bitmap/AbstractBitmapTextPipe.d.ts:20

#### Returns

[`SdfShader`](SdfShader.md) \| `null`

***

### initGpuText()

> **initGpuText**(`bitmapText`): [`BitmapTextGraphics`](BitmapTextGraphics.md)

Defined in: node\_modules/pixi.js/lib/scene/text-bitmap/AbstractBitmapTextPipe.d.ts:23

#### Parameters

##### bitmapText

[`BitmapText`](BitmapText.md)

#### Returns

[`BitmapTextGraphics`](BitmapTextGraphics.md)

***

### updateRenderable()

> **updateRenderable**(`bitmapText`): `void`

Defined in: node\_modules/pixi.js/lib/scene/text-bitmap/AbstractBitmapTextPipe.d.ts:19

Called whenever a renderable has been been updated, eg its position has changed.
This is only called in the render loop if the instructions set is being reused
from the last frame. Otherwise addRenderable is called.

#### Parameters

##### bitmapText

[`BitmapText`](BitmapText.md)

#### Returns

`void`

#### Implementation of

[`RenderPipe`](../interfaces/RenderPipe.md).[`updateRenderable`](../interfaces/RenderPipe.md#updaterenderable)

***

### validateRenderable()

> **validateRenderable**(`bitmapText`): `boolean`

Defined in: node\_modules/pixi.js/lib/scene/text-bitmap/AbstractBitmapTextPipe.d.ts:17

This function is called when the renderer is determining if it can use the same instruction set again to
improve performance. If this function returns true, the renderer will rebuild the whole instruction set
for the scene. This is only called if the scene has not its changed its structure .

#### Parameters

##### bitmapText

[`BitmapText`](BitmapText.md)

#### Returns

`boolean`

#### Implementation of

[`RenderPipe`](../interfaces/RenderPipe.md).[`validateRenderable`](../interfaces/RenderPipe.md#validaterenderable)
