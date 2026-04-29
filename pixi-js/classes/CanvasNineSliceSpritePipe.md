[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / CanvasNineSliceSpritePipe

# Class: CanvasNineSliceSpritePipe

Defined in: node\_modules/pixi.js/lib/scene/sprite-nine-slice/canvas/CanvasNineSliceSpritePipe.d.ts:10

**`Internal`**

The NineSliceSpritePipe is a render pipe for rendering NineSliceSprites with Canvas2D.

## Implements

- [`RenderPipe`](../interfaces/RenderPipe.md)\<[`NineSliceSprite`](NineSliceSprite.md)\>

## Constructors

### Constructor

> **new CanvasNineSliceSpritePipe**(`renderer`): `CanvasNineSliceSpritePipe`

Defined in: node\_modules/pixi.js/lib/scene/sprite-nine-slice/canvas/CanvasNineSliceSpritePipe.d.ts:17

#### Parameters

##### renderer

[`Renderer`](../type-aliases/Renderer.md)

#### Returns

`CanvasNineSliceSpritePipe`

## Methods

### addRenderable()

> **addRenderable**(`sprite`, `instructionSet`): `void`

Defined in: node\_modules/pixi.js/lib/scene/sprite-nine-slice/canvas/CanvasNineSliceSpritePipe.d.ts:19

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

Defined in: node\_modules/pixi.js/lib/scene/sprite-nine-slice/canvas/CanvasNineSliceSpritePipe.d.ts:22

#### Returns

`void`

***

### execute()

> **execute**(`sprite`): `void`

Defined in: node\_modules/pixi.js/lib/scene/sprite-nine-slice/canvas/CanvasNineSliceSpritePipe.d.ts:21

#### Parameters

##### sprite

[`NineSliceSprite`](NineSliceSprite.md)

#### Returns

`void`

***

### updateRenderable()

> **updateRenderable**(`_sprite`): `void`

Defined in: node\_modules/pixi.js/lib/scene/sprite-nine-slice/canvas/CanvasNineSliceSpritePipe.d.ts:20

Called whenever a renderable has been been updated, eg its position has changed.
This is only called in the render loop if the instructions set is being reused
from the last frame. Otherwise addRenderable is called.

#### Parameters

##### \_sprite

[`NineSliceSprite`](NineSliceSprite.md)

#### Returns

`void`

#### Implementation of

[`RenderPipe`](../interfaces/RenderPipe.md).[`updateRenderable`](../interfaces/RenderPipe.md#updaterenderable)

***

### validateRenderable()

> **validateRenderable**(`_sprite`): `boolean`

Defined in: node\_modules/pixi.js/lib/scene/sprite-nine-slice/canvas/CanvasNineSliceSpritePipe.d.ts:18

This function is called when the renderer is determining if it can use the same instruction set again to
improve performance. If this function returns true, the renderer will rebuild the whole instruction set
for the scene. This is only called if the scene has not its changed its structure .

#### Parameters

##### \_sprite

[`NineSliceSprite`](NineSliceSprite.md)

#### Returns

`boolean`

#### Implementation of

[`RenderPipe`](../interfaces/RenderPipe.md).[`validateRenderable`](../interfaces/RenderPipe.md#validaterenderable)
