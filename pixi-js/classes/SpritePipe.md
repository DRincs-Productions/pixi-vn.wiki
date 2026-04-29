[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / SpritePipe

# Class: SpritePipe

Defined in: node\_modules/pixi.js/lib/scene/sprite/SpritePipe.d.ts:7

**`Internal`**

## Implements

- [`RenderPipe`](../interfaces/RenderPipe.md)\<[`Sprite`](Sprite.md)\>

## Constructors

### Constructor

> **new SpritePipe**(`renderer`): `SpritePipe`

Defined in: node\_modules/pixi.js/lib/scene/sprite/SpritePipe.d.ts:14

#### Parameters

##### renderer

[`Renderer`](../type-aliases/Renderer.md)

#### Returns

`SpritePipe`

## Methods

### addRenderable()

> **addRenderable**(`sprite`, `instructionSet`): `void`

Defined in: node\_modules/pixi.js/lib/scene/sprite/SpritePipe.d.ts:15

This is where the renderable is added to the instruction set. This is called once per renderable.
For instance, a MeshRenderPipe could be used to enqueue a 'draw mesh' command
to the rendering instruction set, catering to the rendering of mesh geometry.
In more complex scenarios, such as the SpritePipe, this seamlessly coordinates
with a batchPipe to efficiently batch and add batch instructions to the instructions set

Add is called when the instructions set is being built.

#### Parameters

##### sprite

[`Sprite`](Sprite.md)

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

Defined in: node\_modules/pixi.js/lib/scene/sprite/SpritePipe.d.ts:21

#### Returns

`void`

***

### updateRenderable()

> **updateRenderable**(`sprite`): `void`

Defined in: node\_modules/pixi.js/lib/scene/sprite/SpritePipe.d.ts:16

Called whenever a renderable has been been updated, eg its position has changed.
This is only called in the render loop if the instructions set is being reused
from the last frame. Otherwise addRenderable is called.

#### Parameters

##### sprite

[`Sprite`](Sprite.md)

#### Returns

`void`

#### Implementation of

[`RenderPipe`](../interfaces/RenderPipe.md).[`updateRenderable`](../interfaces/RenderPipe.md#updaterenderable)

***

### validateRenderable()

> **validateRenderable**(`sprite`): `boolean`

Defined in: node\_modules/pixi.js/lib/scene/sprite/SpritePipe.d.ts:17

This function is called when the renderer is determining if it can use the same instruction set again to
improve performance. If this function returns true, the renderer will rebuild the whole instruction set
for the scene. This is only called if the scene has not its changed its structure .

#### Parameters

##### sprite

[`Sprite`](Sprite.md)

#### Returns

`boolean`

#### Implementation of

[`RenderPipe`](../interfaces/RenderPipe.md).[`validateRenderable`](../interfaces/RenderPipe.md#validaterenderable)
