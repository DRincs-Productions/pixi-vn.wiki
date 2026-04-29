[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / TilingSpritePipe

# Class: TilingSpritePipe

Defined in: node\_modules/pixi.js/lib/scene/sprite-tiling/TilingSpritePipe.d.ts:25

**`Internal`**

The TilingSpritePipe is a render pipe for rendering TilingSprites.
It handles the batching and rendering of TilingSprites using a shader.

## Implements

- [`RenderPipe`](../interfaces/RenderPipe.md)\<[`TilingSprite`](TilingSprite.md)\>

## Constructors

### Constructor

> **new TilingSpritePipe**(`renderer`): `TilingSpritePipe`

Defined in: node\_modules/pixi.js/lib/scene/sprite-tiling/TilingSpritePipe.d.ts:34

#### Parameters

##### renderer

[`Renderer`](../type-aliases/Renderer.md)

#### Returns

`TilingSpritePipe`

## Methods

### addRenderable()

> **addRenderable**(`tilingSprite`, `instructionSet`): `void`

Defined in: node\_modules/pixi.js/lib/scene/sprite-tiling/TilingSpritePipe.d.ts:36

This is where the renderable is added to the instruction set. This is called once per renderable.
For instance, a MeshRenderPipe could be used to enqueue a 'draw mesh' command
to the rendering instruction set, catering to the rendering of mesh geometry.
In more complex scenarios, such as the SpritePipe, this seamlessly coordinates
with a batchPipe to efficiently batch and add batch instructions to the instructions set

Add is called when the instructions set is being built.

#### Parameters

##### tilingSprite

[`TilingSprite`](TilingSprite.md)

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

Defined in: node\_modules/pixi.js/lib/scene/sprite-tiling/TilingSpritePipe.d.ts:42

#### Returns

`void`

***

### execute()

> **execute**(`tilingSprite`): `void`

Defined in: node\_modules/pixi.js/lib/scene/sprite-tiling/TilingSpritePipe.d.ts:37

#### Parameters

##### tilingSprite

[`TilingSprite`](TilingSprite.md)

#### Returns

`void`

***

### updateRenderable()

> **updateRenderable**(`tilingSprite`): `void`

Defined in: node\_modules/pixi.js/lib/scene/sprite-tiling/TilingSpritePipe.d.ts:38

Called whenever a renderable has been been updated, eg its position has changed.
This is only called in the render loop if the instructions set is being reused
from the last frame. Otherwise addRenderable is called.

#### Parameters

##### tilingSprite

[`TilingSprite`](TilingSprite.md)

#### Returns

`void`

#### Implementation of

[`RenderPipe`](../interfaces/RenderPipe.md).[`updateRenderable`](../interfaces/RenderPipe.md#updaterenderable)

***

### validateRenderable()

> **validateRenderable**(`renderable`): `boolean`

Defined in: node\_modules/pixi.js/lib/scene/sprite-tiling/TilingSpritePipe.d.ts:35

This function is called when the renderer is determining if it can use the same instruction set again to
improve performance. If this function returns true, the renderer will rebuild the whole instruction set
for the scene. This is only called if the scene has not its changed its structure .

#### Parameters

##### renderable

[`TilingSprite`](TilingSprite.md)

#### Returns

`boolean`

#### Implementation of

[`RenderPipe`](../interfaces/RenderPipe.md).[`validateRenderable`](../interfaces/RenderPipe.md#validaterenderable)
