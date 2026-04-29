[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / CanvasParticleContainerPipe

# Class: CanvasParticleContainerPipe

Defined in: node\_modules/pixi.js/lib/scene/particle-container/canvas/CanvasParticleContainerPipe.d.ts:9

**`Internal`**

Canvas renderer for Particles that is designed for speed over feature set.

## Extends

- [`ParticleContainerPipe`](ParticleContainerPipe.md)

## Constructors

### Constructor

> **new CanvasParticleContainerPipe**(`renderer`): `CanvasParticleContainerPipe`

Defined in: node\_modules/pixi.js/lib/scene/particle-container/canvas/CanvasParticleContainerPipe.d.ts:15

#### Parameters

##### renderer

[`CanvasRenderer`](CanvasRenderer.md)

#### Returns

`CanvasParticleContainerPipe`

#### Overrides

[`ParticleContainerPipe`](ParticleContainerPipe.md).[`constructor`](ParticleContainerPipe.md#constructor)

## Properties

### adaptor

> **adaptor**: [`ParticleContainerAdaptor`](../interfaces/ParticleContainerAdaptor.md)

Defined in: node\_modules/pixi.js/lib/scene/particle-container/shared/ParticleContainerPipe.d.ts:29

**`Internal`**

#### Inherited from

[`ParticleContainerPipe`](ParticleContainerPipe.md).[`adaptor`](ParticleContainerPipe.md#adaptor)

***

### defaultShader

> **defaultShader**: [`Shader`](Shader.md)

Defined in: node\_modules/pixi.js/lib/scene/particle-container/shared/ParticleContainerPipe.d.ts:27

The default shader that is used if a sprite doesn't have a more specific one.

#### Inherited from

[`ParticleContainerPipe`](ParticleContainerPipe.md).[`defaultShader`](ParticleContainerPipe.md#defaultshader)

***

### localUniforms

> `readonly` **localUniforms**: [`UniformGroup`](UniformGroup.md)\<\{ `uColor`: \{ `type`: `"vec4<f32>"`; `value`: `Float32Array`\<`ArrayBuffer`\>; \}; `uResolution`: \{ `type`: `"vec2<f32>"`; `value`: `number`[]; \}; `uRound`: \{ `type`: `"f32"`; `value`: `number`; \}; `uTranslationMatrix`: \{ `type`: `"mat3x3<f32>"`; `value`: [`Matrix`](Matrix.md); \}; \}\>

Defined in: node\_modules/pixi.js/lib/scene/particle-container/shared/ParticleContainerPipe.d.ts:36

Local uniforms that are used for rendering particles.

#### Inherited from

[`ParticleContainerPipe`](ParticleContainerPipe.md).[`localUniforms`](ParticleContainerPipe.md#localuniforms)

***

### renderer

> `readonly` **renderer**: [`Renderer`](../type-aliases/Renderer.md)

Defined in: node\_modules/pixi.js/lib/scene/particle-container/shared/ParticleContainerPipe.d.ts:33

**`Internal`**

#### Inherited from

[`ParticleContainerPipe`](ParticleContainerPipe.md).[`renderer`](ParticleContainerPipe.md#renderer)

***

### state

> `readonly` **state**: [`State`](State.md)

Defined in: node\_modules/pixi.js/lib/scene/particle-container/shared/ParticleContainerPipe.d.ts:31

**`Internal`**

#### Inherited from

[`ParticleContainerPipe`](ParticleContainerPipe.md).[`state`](ParticleContainerPipe.md#state)

## Methods

### addRenderable()

> **addRenderable**(`renderable`, `instructionSet`): `void`

Defined in: node\_modules/pixi.js/lib/scene/particle-container/shared/ParticleContainerPipe.d.ts:60

This is where the renderable is added to the instruction set. This is called once per renderable.
For instance, a MeshRenderPipe could be used to enqueue a 'draw mesh' command
to the rendering instruction set, catering to the rendering of mesh geometry.
In more complex scenarios, such as the SpritePipe, this seamlessly coordinates
with a batchPipe to efficiently batch and add batch instructions to the instructions set

Add is called when the instructions set is being built.

#### Parameters

##### renderable

[`ParticleContainer`](ParticleContainer.md)

the renderable that needs to be rendered

##### instructionSet

[`InstructionSet`](InstructionSet.md)

the instruction set currently being built

#### Returns

`void`

#### Inherited from

[`ParticleContainerPipe`](ParticleContainerPipe.md).[`addRenderable`](ParticleContainerPipe.md#addrenderable)

***

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/particle-container/shared/ParticleContainerPipe.d.ts:66

Destroys the ParticleRenderer.

#### Returns

`void`

#### Inherited from

[`ParticleContainerPipe`](ParticleContainerPipe.md).[`destroy`](ParticleContainerPipe.md#destroy)

***

### execute()

> **execute**(`container`): `void`

Defined in: node\_modules/pixi.js/lib/scene/particle-container/shared/ParticleContainerPipe.d.ts:64

#### Parameters

##### container

[`ParticleContainer`](ParticleContainer.md)

#### Returns

`void`

#### Inherited from

[`ParticleContainerPipe`](ParticleContainerPipe.md).[`execute`](ParticleContainerPipe.md#execute)

***

### getBuffers()

> **getBuffers**(`renderable`): [`ParticleBuffer`](ParticleBuffer.md)

Defined in: node\_modules/pixi.js/lib/scene/particle-container/shared/ParticleContainerPipe.d.ts:61

#### Parameters

##### renderable

[`ParticleContainer`](ParticleContainer.md)

#### Returns

[`ParticleBuffer`](ParticleBuffer.md)

#### Inherited from

[`ParticleContainerPipe`](ParticleContainerPipe.md).[`getBuffers`](ParticleContainerPipe.md#getbuffers)

***

### updateRenderable()

> **updateRenderable**(`_renderable`): `void`

Defined in: node\_modules/pixi.js/lib/scene/particle-container/shared/ParticleContainerPipe.d.ts:63

Called whenever a renderable has been been updated, eg its position has changed.
This is only called in the render loop if the instructions set is being reused
from the last frame. Otherwise addRenderable is called.

#### Parameters

##### \_renderable

[`ParticleContainer`](ParticleContainer.md)

#### Returns

`void`

#### Inherited from

[`ParticleContainerPipe`](ParticleContainerPipe.md).[`updateRenderable`](ParticleContainerPipe.md#updaterenderable)

***

### validateRenderable()

> **validateRenderable**(`_renderable`): `boolean`

Defined in: node\_modules/pixi.js/lib/scene/particle-container/shared/ParticleContainerPipe.d.ts:59

This function is called when the renderer is determining if it can use the same instruction set again to
improve performance. If this function returns true, the renderer will rebuild the whole instruction set
for the scene. This is only called if the scene has not its changed its structure .

#### Parameters

##### \_renderable

[`ParticleContainer`](ParticleContainer.md)

#### Returns

`boolean`

#### Inherited from

[`ParticleContainerPipe`](ParticleContainerPipe.md).[`validateRenderable`](ParticleContainerPipe.md#validaterenderable)
