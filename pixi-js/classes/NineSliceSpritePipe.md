[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / NineSliceSpritePipe

# Class: NineSliceSpritePipe

Defined in: node\_modules/pixi.js/lib/scene/sprite-nine-slice/NineSliceSpritePipe.d.ts:20

**`Internal`**

The NineSliceSpritePipe is a render pipe for rendering NineSliceSprites.

## Implements

- [`RenderPipe`](../interfaces/RenderPipe.md)\<[`NineSliceSprite`](NineSliceSprite.md)\>

## Constructors

### Constructor

> **new NineSliceSpritePipe**(`renderer`): `NineSliceSpritePipe`

Defined in: node\_modules/pixi.js/lib/scene/sprite-nine-slice/NineSliceSpritePipe.d.ts:28

#### Parameters

##### renderer

[`Renderer`](../type-aliases/Renderer.md)

#### Returns

`NineSliceSpritePipe`

## Methods

### addRenderable()

> **addRenderable**(`sprite`, `instructionSet`): `void`

Defined in: node\_modules/pixi.js/lib/scene/sprite-nine-slice/NineSliceSpritePipe.d.ts:29

This is where the renderable is added to the instruction set. This is called once per renderable.
For instance, a MeshRenderPipe could be used to enqueue a 'draw mesh' command
to the rendering instruction set, catering to the rendering of mesh geometry.
In more complex scenarios, such as the SpritePipe, this seamlessly coordinates
with a batchPipe to efficiently batch and add batch instructions to the instructions set

Add is called when the instructions set is being built.

#### Parameters

##### sprite

[`NineSliceSprite`](NineSliceSprite.md)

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

Defined in: node\_modules/pixi.js/lib/scene/sprite-nine-slice/NineSliceSpritePipe.d.ts:35

#### Returns

`void`

***

### updateRenderable()

> **updateRenderable**(`sprite`): `void`

Defined in: node\_modules/pixi.js/lib/scene/sprite-nine-slice/NineSliceSpritePipe.d.ts:30

Called whenever a renderable has been been updated, eg its position has changed.
This is only called in the render loop if the instructions set is being reused
from the last frame. Otherwise addRenderable is called.

#### Parameters

##### sprite

[`NineSliceSprite`](NineSliceSprite.md)

#### Returns

`void`

#### Implementation of

[`RenderPipe`](../interfaces/RenderPipe.md).[`updateRenderable`](../interfaces/RenderPipe.md#updaterenderable)

***

### validateRenderable()

> **validateRenderable**(`sprite`): `boolean`

Defined in: node\_modules/pixi.js/lib/scene/sprite-nine-slice/NineSliceSpritePipe.d.ts:31

This function is called when the renderer is determining if it can use the same instruction set again to
improve performance. If this function returns true, the renderer will rebuild the whole instruction set
for the scene. This is only called if the scene has not its changed its structure .

#### Parameters

##### sprite

[`NineSliceSprite`](NineSliceSprite.md)

#### Returns

`boolean`

#### Implementation of

[`RenderPipe`](../interfaces/RenderPipe.md).[`validateRenderable`](../interfaces/RenderPipe.md#validaterenderable)
