[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / CanvasRenderTargetSystem

# Class: CanvasRenderTargetSystem

Defined in: node\_modules/pixi.js/lib/rendering/renderers/canvas/renderTarget/CanvasRenderTargetSystem.d.ts:10

The Canvas adaptor for the render target system.

## Advanced

## Extends

- [`RenderTargetSystem`](RenderTargetSystem.md)\<[`CanvasRenderTarget`](../type-aliases/CanvasRenderTarget.md)\>

## Constructors

### Constructor

> **new CanvasRenderTargetSystem**(`renderer`): `CanvasRenderTargetSystem`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/canvas/renderTarget/CanvasRenderTargetSystem.d.ts:17

#### Parameters

##### renderer

[`CanvasRenderer`](CanvasRenderer.md)

#### Returns

`CanvasRenderTargetSystem`

#### Overrides

[`RenderTargetSystem`](RenderTargetSystem.md).[`constructor`](RenderTargetSystem.md#constructor)

## Properties

### adaptor

> **adaptor**: [`CanvasRenderTargetAdaptor`](CanvasRenderTargetAdaptor.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/canvas/renderTarget/CanvasRenderTargetSystem.d.ts:16

a reference to the adaptor that interfaces with WebGL / WebGP

#### Overrides

[`RenderTargetSystem`](RenderTargetSystem.md).[`adaptor`](RenderTargetSystem.md#adaptor)

***

### defaultClearColor

> `readonly` **defaultClearColor**: [`RgbaArray`](../type-aliases/RgbaArray.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTargetSystem.d.ts:179

the default clear color for render targets

#### Inherited from

[`RenderTargetSystem`](RenderTargetSystem.md).[`defaultClearColor`](RenderTargetSystem.md#defaultclearcolor)

***

### layer

> **layer**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTargetSystem.d.ts:170

the current array layer being rendered to (for array-backed targets)

#### Inherited from

[`RenderTargetSystem`](RenderTargetSystem.md).[`layer`](RenderTargetSystem.md#layer)

***

### mipLevel

> **mipLevel**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTargetSystem.d.ts:168

the current mip level being rendered to (for texture subresources)

#### Inherited from

[`RenderTargetSystem`](RenderTargetSystem.md).[`mipLevel`](RenderTargetSystem.md#miplevel)

***

### onRenderTargetChange

> `readonly` **onRenderTargetChange**: [`SystemRunner`](SystemRunner.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTargetSystem.d.ts:175

a runner that lets systems know if the active render target has changed.
Eg the Stencil System needs to know so it can manage the stencil buffer

#### Inherited from

[`RenderTargetSystem`](RenderTargetSystem.md).[`onRenderTargetChange`](RenderTargetSystem.md#onrendertargetchange)

***

### projectionMatrix

> `readonly` **projectionMatrix**: [`Matrix`](Matrix.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTargetSystem.d.ts:177

the projection matrix that is used by the shaders based on the active render target and the viewport

#### Inherited from

[`RenderTargetSystem`](RenderTargetSystem.md).[`projectionMatrix`](RenderTargetSystem.md#projectionmatrix)

***

### renderingToScreen

> **renderingToScreen**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTargetSystem.d.ts:160

A boolean that lets the dev know if the current render pass is rendering to the screen. Used by some plugins

#### Inherited from

[`RenderTargetSystem`](RenderTargetSystem.md).[`renderingToScreen`](RenderTargetSystem.md#renderingtoscreen)

***

### renderSurface

> **renderSurface**: [`RenderSurface`](../type-aliases/RenderSurface.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTargetSystem.d.ts:164

the current active render surface that the render target is created from

#### Inherited from

[`RenderTargetSystem`](RenderTargetSystem.md).[`renderSurface`](RenderTargetSystem.md#rendersurface)

***

### renderTarget

> **renderTarget**: [`RenderTarget`](RenderTarget.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTargetSystem.d.ts:162

the current active render target

#### Inherited from

[`RenderTargetSystem`](RenderTargetSystem.md).[`renderTarget`](RenderTargetSystem.md#rendertarget)

***

### rootRenderTarget

> **rootRenderTarget**: [`RenderTarget`](RenderTarget.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTargetSystem.d.ts:156

When rendering of a scene begins, this is where the root render surface is stored

#### Inherited from

[`RenderTargetSystem`](RenderTargetSystem.md).[`rootRenderTarget`](RenderTargetSystem.md#rootrendertarget)

***

### rootViewPort

> **rootViewPort**: [`Rectangle`](Rectangle.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTargetSystem.d.ts:158

This is the root viewport for the render pass

#### Inherited from

[`RenderTargetSystem`](RenderTargetSystem.md).[`rootViewPort`](RenderTargetSystem.md#rootviewport)

***

### viewport

> `readonly` **viewport**: [`Rectangle`](Rectangle.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTargetSystem.d.ts:166

the current viewport that the gpu is using

#### Inherited from

[`RenderTargetSystem`](RenderTargetSystem.md).[`viewport`](RenderTargetSystem.md#viewport)

## Methods

### bind()

> **bind**(`renderSurface`, `clear?`, `clearColor?`, `frame?`, `mipLevel?`, `layer?`): [`RenderTarget`](RenderTarget.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTargetSystem.d.ts:245

Binding a render surface! This is the main function of the render target system.
It will take the RenderSurface (which can be a texture, canvas, or render target) and bind it to the renderer.
Once bound all draw calls will be rendered to the render surface.

If a frame is not provided and the render surface is a [Texture](Texture.md), the frame of the texture will be used.

IMPORTANT:
- `frame` is treated as **base mip (mip 0) pixel space**.
- When `mipLevel > 0`, the viewport derived from `frame` is scaled by \(2^{mipLevel}\) and clamped to the
  mip dimensions. This keeps "render the same region" semantics consistent across mip levels.
- When `renderSurface` is a [Texture](Texture.md), `renderer.render({ container, target: texture, mipLevel })` will
  render into
  the underlying [TextureSource](TextureSource.md) (Pixi will create/use a [RenderTarget](RenderTarget.md) for the source) using the
  texture's frame to define the region (in mip 0 space).

#### Parameters

##### renderSurface

[`RenderSurface`](../type-aliases/RenderSurface.md)

the render surface to bind

##### clear?

[`CLEAR_OR_BOOL`](../type-aliases/CLEAR_OR_BOOL.md)

the clear mode to use. Can be true or a CLEAR number 'COLOR | DEPTH | STENCIL' 0b111

##### clearColor?

[`RgbaArray`](../type-aliases/RgbaArray.md)

the color to clear to

##### frame?

[`Rectangle`](Rectangle.md)

the frame to render to

##### mipLevel?

`number`

the mip level to render to

##### layer?

`number`

the layer (or slice) of the render surface to render to. For array textures,
3D textures, or cubemaps, this specifies the target layer or face. Defaults to 0 (the first layer/face).
Ignored for surfaces that do not support layers.

#### Returns

[`RenderTarget`](RenderTarget.md)

the render target that was bound

#### Inherited from

[`RenderTargetSystem`](RenderTargetSystem.md).[`bind`](RenderTargetSystem.md#bind)

***

### clear()

> **clear**(`target?`, `clear?`, `clearColor?`, `mipLevel?`, `layer?`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTargetSystem.d.ts:246

#### Parameters

##### target?

[`RenderSurface`](../type-aliases/RenderSurface.md)

##### clear?

[`CLEAR_OR_BOOL`](../type-aliases/CLEAR_OR_BOOL.md)

##### clearColor?

[`RgbaArray`](../type-aliases/RgbaArray.md)

##### mipLevel?

`number`

##### layer?

`number`

#### Returns

`void`

#### Inherited from

[`RenderTargetSystem`](RenderTargetSystem.md).[`clear`](RenderTargetSystem.md#clear)

***

### contextChange()

> `protected` **contextChange**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTargetSystem.d.ts:247

#### Returns

`void`

#### Inherited from

[`RenderTargetSystem`](RenderTargetSystem.md).[`contextChange`](RenderTargetSystem.md#contextchange)

***

### copyToTexture()

> **copyToTexture**(`sourceRenderSurfaceTexture`, `destinationTexture`, `originSrc`, `size`, `originDest`): [`Texture`](Texture.md)\<[`TextureSource`](TextureSource.md)\<`any`\>\>

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTargetSystem.d.ts:308

Copies a render surface to another texture.

NOTE:
for sourceRenderSurfaceTexture, The render target must be something that is written too by the renderer

The following is not valid:

#### Parameters

##### sourceRenderSurfaceTexture

[`RenderTarget`](RenderTarget.md)

the render surface to copy from

##### destinationTexture

[`Texture`](Texture.md)

the texture to copy to

##### originSrc

the origin of the copy

###### x

`number`

the x origin of the copy

###### y

`number`

the y origin of the copy

##### size

the size of the copy

###### height

`number`

the height of the copy

###### width

`number`

the width of the copy

##### originDest

the destination origin (top left to paste from!)

###### x

`number`

the x origin of the paste

###### y

`number`

the y origin of the paste

#### Returns

[`Texture`](Texture.md)\<[`TextureSource`](TextureSource.md)\<`any`\>\>

#### Example

```ts
const canvas = document.createElement('canvas')
canvas.width = 200;
canvas.height = 200;

const ctx = canvas2.getContext('2d')!
ctx.fillStyle = 'red'
ctx.fillRect(0, 0, 200, 200);

const texture = RenderTexture.create({
  width: 200,
  height: 200,
})
const renderTarget = renderer.renderTarget.getRenderTarget(canvas2);

renderer.renderTarget.copyToTexture(renderTarget,texture, {x:0,y:0},{width:200,height:200},{x:0,y:0});

The best way to copy a canvas is to create a texture from it. Then render with that.

Parsing in a RenderTarget canvas context (with a 2d context)
```

#### Inherited from

[`RenderTargetSystem`](RenderTargetSystem.md).[`copyToTexture`](RenderTargetSystem.md#copytotexture)

***

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTargetSystem.d.ts:324

nukes the render target system

#### Returns

`void`

#### Inherited from

[`RenderTargetSystem`](RenderTargetSystem.md).[`destroy`](RenderTargetSystem.md#destroy)

***

### ensureDepthStencil()

> **ensureDepthStencil**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTargetSystem.d.ts:322

ensures that we have a depth stencil buffer available to render to
This is used by the mask system to make sure we have a stencil buffer.

#### Returns

`void`

#### Inherited from

[`RenderTargetSystem`](RenderTargetSystem.md).[`ensureDepthStencil`](RenderTargetSystem.md#ensuredepthstencil)

***

### finishRenderPass()

> **finishRenderPass**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTargetSystem.d.ts:199

called when dev wants to finish a render pass

#### Returns

`void`

#### Inherited from

[`RenderTargetSystem`](RenderTargetSystem.md).[`finishRenderPass`](RenderTargetSystem.md#finishrenderpass)

***

### getGpuRenderTarget()

> **getGpuRenderTarget**(`renderTarget`): [`CanvasRenderTarget`](../type-aliases/CanvasRenderTarget.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTargetSystem.d.ts:326

#### Parameters

##### renderTarget

[`RenderTarget`](RenderTarget.md)

#### Returns

[`CanvasRenderTarget`](../type-aliases/CanvasRenderTarget.md)

#### Inherited from

[`RenderTargetSystem`](RenderTargetSystem.md).[`getGpuRenderTarget`](RenderTargetSystem.md#getgpurendertarget)

***

### getRenderTarget()

> **getRenderTarget**(`renderSurface`): [`RenderTarget`](RenderTarget.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTargetSystem.d.ts:268

Gets the render target from the provide render surface. Eg if its a texture,
it will return the render target for the texture.
If its a render target, it will return the same render target.

#### Parameters

##### renderSurface

[`RenderSurface`](../type-aliases/RenderSurface.md)

the render surface to get the render target for

#### Returns

[`RenderTarget`](RenderTarget.md)

the render target for the render surface

#### Inherited from

[`RenderTargetSystem`](RenderTargetSystem.md).[`getRenderTarget`](RenderTargetSystem.md#getrendertarget)

***

### pop()

> **pop**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTargetSystem.d.ts:260

Pops the current render target from the renderer and restores the previous render target.

#### Returns

`void`

#### Inherited from

[`RenderTargetSystem`](RenderTargetSystem.md).[`pop`](RenderTargetSystem.md#pop)

***

### postrender()

> **postrender**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTargetSystem.d.ts:219

#### Returns

`void`

#### Inherited from

[`RenderTargetSystem`](RenderTargetSystem.md).[`postrender`](RenderTargetSystem.md#postrender)

***

### push()

> **push**(`renderSurface`, `clear?`, `clearColor?`, `frame?`, `mipLevel?`, `layer?`): [`RenderTarget`](RenderTarget.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTargetSystem.d.ts:258

Push a render surface to the renderer. This will bind the render surface to the renderer,

#### Parameters

##### renderSurface

[`RenderSurface`](../type-aliases/RenderSurface.md)

the render surface to push

##### clear?

`boolean` \| [`CLEAR`](../enumerations/CLEAR.md)

the clear mode to use. Can be true or a CLEAR number 'COLOR | DEPTH | STENCIL' 0b111

##### clearColor?

[`RgbaArray`](../type-aliases/RgbaArray.md)

the color to clear to

##### frame?

[`Rectangle`](Rectangle.md)

the frame to use when rendering to the render surface

##### mipLevel?

`number`

the mip level to render to

##### layer?

`number`

The layer of the render surface to render to. For array textures or cube maps, this specifies
which layer or face to target. Defaults to 0 (the first layer).

#### Returns

[`RenderTarget`](RenderTarget.md)

#### Inherited from

[`RenderTargetSystem`](RenderTargetSystem.md).[`push`](RenderTargetSystem.md#push)

***

### renderStart()

> **renderStart**(`options`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTargetSystem.d.ts:211

called when the renderer starts to render a scene.

#### Parameters

##### options

###### clear

[`CLEAR_OR_BOOL`](../type-aliases/CLEAR_OR_BOOL.md)

the clear mode to use. Can be true or a CLEAR number 'COLOR | DEPTH | STENCIL' 0b111

###### clearColor

[`RgbaArray`](../type-aliases/RgbaArray.md)

the color to clear to

###### frame?

[`Rectangle`](Rectangle.md)

the frame to render to

###### layer?

`number`

The layer of the render target to render to. Used for array or 3D textures, or when rendering
to a specific layer of a layered render target. Optional.

###### mipLevel?

`number`

the mip level to render to

###### target

[`RenderSurface`](../type-aliases/RenderSurface.md)

the render target to render to

#### Returns

`void`

#### Inherited from

[`RenderTargetSystem`](RenderTargetSystem.md).[`renderStart`](RenderTargetSystem.md#renderstart)

***

### resetState()

> **resetState**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTargetSystem.d.ts:327

#### Returns

`void`

#### Inherited from

[`RenderTargetSystem`](RenderTargetSystem.md).[`resetState`](RenderTargetSystem.md#resetstate)
