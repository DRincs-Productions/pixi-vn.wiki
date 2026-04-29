[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / WebGLRenderer

# Class: WebGLRenderer\<T\>

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/WebGLRenderer.d.ts:41

The WebGL PixiJS Renderer. This renderer allows you to use the most common graphics API, WebGL (and WebGL2).

```ts
// Create a new renderer
const renderer = new WebGLRenderer();
await renderer.init();

// Add the renderer to the stage
document.body.appendChild(renderer.canvas);

// Create a new stage
const stage = new Container();

// Render the stage
renderer.render(stage);
```

You can use [autoDetectRenderer](../functions/autoDetectRenderer.md) to create a renderer that will automatically detect the best
renderer for the environment.

```ts
// Create a new renderer
const renderer = await rendering.autoDetectRenderer({
   preference:'webgl',
});
```

The renderer is composed of systems that manage specific tasks. The following systems are added by default
whenever you create a WebGL renderer:

| WebGL Core Systems                          | Systems that are specific to the WebGL renderer                               |
| ------------------------------------------- | ----------------------------------------------------------------------------- |
| [GlUboSystem](GlUboSystem.md)               | This manages WebGL2 uniform buffer objects feature for shaders                |
| [GlBackBufferSystem](GlBackBufferSystem.md)        | manages the back buffer, used so that we can pixi can pixels from the screen  |
| [GlContextSystem](GlContextSystem.md)           | This manages the WebGL context and its extensions                             |
| [GlBufferSystem](GlBufferSystem.md)            | This manages buffers and their GPU resources, keeps everything in sync        |
| [GlTextureSystem](GlTextureSystem.md)           | This manages textures and their GPU resources, keeps everything in sync       |
| [GlRenderTargetSystem](GlRenderTargetSystem.md)      | This manages what we render too. For example the screen, or another texture   |
| [GlGeometrySystem](GlGeometrySystem.md)          | This manages geometry, used for drawing meshes via the GPU                    |
| [GlUniformGroupSystem](GlUniformGroupSystem.md)      | This manages uniform groups. Syncing shader properties with the GPU           |
| [GlShaderSystem](GlShaderSystem.md)            | This manages shaders, programs that run on the GPU to output lovely pixels    |
| [GlEncoderSystem](GlEncoderSystem.md)           | This manages encoders, a WebGPU Paradigm, use it to draw a mesh + shader      |
| [GlStateSystem](GlStateSystem.md)             | This manages the state of the WebGL context. eg the various flags that can be set blend modes / depthTesting etc |
| [GlStencilSystem](GlStencilSystem.md)           | This manages the stencil buffer. Used primarily for masking                   |
| [GlColorMaskSystem](GlColorMaskSystem.md)         | This manages the color mask. Used for color masking                           |

The breadth of the API surface provided by the renderer is contained within these systems.

## Standard

## Extends

- [`AbstractRenderer`](AbstractRenderer.md)\<[`WebGLPipes`](../type-aliases/WebGLPipes.md), [`WebGLOptions`](../interfaces/WebGLOptions.md), `T`\>.[`WebGLSystems`](../interfaces/WebGLSystems.md)

## Type Parameters

### T

`T` *extends* [`ICanvas`](../interfaces/ICanvas.md) = `HTMLCanvasElement`

## Implements

- [`WebGLSystems`](../interfaces/WebGLSystems.md)

## Constructors

### Constructor

> **new WebGLRenderer**\<`T`\>(): `WebGLRenderer`\<`T`\>

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/WebGLRenderer.d.ts:111

#### Returns

`WebGLRenderer`\<`T`\>

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`constructor`](AbstractRenderer.md#constructor)

## Other

### \_\_devtoolInjected?

> `optional` **\_\_devtoolInjected?**: `boolean`

Defined in: node\_modules/@pixi/devtools/global.d.ts:41

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`__devtoolInjected`](../interfaces/WebGLSystems.md#__devtoolinjected)

#### Inherited from

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`__devtoolInjected`](../interfaces/WebGLSystems.md#__devtoolinjected)

***

### \_initOptions

> `protected` **\_initOptions**: [`WebGLOptions`](../interfaces/WebGLOptions.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:208

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`_initOptions`](AbstractRenderer.md#_initoptions)

***

### \_roundPixels

> **\_roundPixels**: `0` \| `1`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:197

**`Internal`**

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`_roundPixels`](AbstractRenderer.md#_roundpixels)

***

### accessibility

> **accessibility**: [`AccessibilitySystem`](AccessibilitySystem.md)

Defined in: node\_modules/pixi.js/lib/accessibility/AccessibilityMixins.d.ts:14

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`accessibility`](../interfaces/WebGLSystems.md#accessibility)

#### Inherited from

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`accessibility`](../interfaces/WebGLSystems.md#accessibility)

***

### backBuffer

> **backBuffer**: [`GlBackBufferSystem`](GlBackBufferSystem.md)

BackBufferSystem instance.

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`backBuffer`](../interfaces/WebGLSystems.md#backbuffer)

#### Inherited from

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`backBuffer`](../interfaces/WebGLSystems.md#backbuffer)

***

### background

> **background**: [`BackgroundSystem`](BackgroundSystem.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:205

The background system manages the background color and alpha of the main view.

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`background`](../interfaces/WebGLSystems.md#background)

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`background`](AbstractRenderer.md#background)

***

### buffer

> **buffer**: [`GlBufferSystem`](GlBufferSystem.md)

BufferSystem instance.

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`buffer`](../interfaces/WebGLSystems.md#buffer)

#### Inherited from

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`buffer`](../interfaces/WebGLSystems.md#buffer)

***

### canvasText

> **canvasText**: [`AbstractTextSystem`](AbstractTextSystem.md)

Defined in: node\_modules/pixi.js/lib/scene/text/TextMixins.d.ts:7

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`canvasText`](../interfaces/WebGLSystems.md#canvastext)

#### Inherited from

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`canvasText`](../interfaces/WebGLSystems.md#canvastext)

***

### colorMask

> **colorMask**: [`GlColorMaskSystem`](GlColorMaskSystem.md)

ColorMaskSystem instance.

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`colorMask`](../interfaces/WebGLSystems.md#colormask)

#### Inherited from

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`colorMask`](../interfaces/WebGLSystems.md#colormask)

***

### config

> `protected` **config**: [`RendererConfig`](../interfaces/RendererConfig.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:209

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`config`](AbstractRenderer.md#config)

***

### context

> **context**: [`GlContextSystem`](GlContextSystem.md)

ContextSystem instance.

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`context`](../interfaces/WebGLSystems.md#context)

#### Inherited from

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`context`](../interfaces/WebGLSystems.md#context)

***

### encoder

> **encoder**: [`GlEncoderSystem`](GlEncoderSystem.md)

EncoderSystem instance.

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`encoder`](../interfaces/WebGLSystems.md#encoder)

#### Inherited from

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`encoder`](../interfaces/WebGLSystems.md#encoder)

***

### events

> **events**: [`EventSystem`](EventSystem.md)

Defined in: node\_modules/pixi.js/lib/events/EventsMixins.d.ts:78

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`events`](../interfaces/WebGLSystems.md#events)

#### Inherited from

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`events`](../interfaces/WebGLSystems.md#events)

***

### extract

> **extract**: [`ExtractSystem`](ExtractSystem.md)

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`extract`](../interfaces/WebGLSystems.md#extract)

#### Inherited from

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`extract`](../interfaces/WebGLSystems.md#extract)

***

### filter

> **filter**: [`FilterSystem`](FilterSystem.md)

Defined in: node\_modules/pixi.js/lib/filters/FilterMixins.d.ts:7

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`filter`](../interfaces/WebGLSystems.md#filter)

#### Inherited from

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`filter`](../interfaces/WebGLSystems.md#filter)

***

### gc

> **gc**: [`GCSystem`](GCSystem.md)

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`gc`](../interfaces/WebGLSystems.md#gc)

#### Inherited from

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`gc`](../interfaces/WebGLSystems.md#gc)

***

### geometry

> **geometry**: [`GlGeometrySystem`](GlGeometrySystem.md)

GeometrySystem instance.

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`geometry`](../interfaces/WebGLSystems.md#geometry)

#### Inherited from

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`geometry`](../interfaces/WebGLSystems.md#geometry)

***

### gl

> **gl**: `WebGL2RenderingContext`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/WebGLRenderer.d.ts:110

***

### globalUniforms

> **globalUniforms**: [`GlobalUniformSystem`](GlobalUniformSystem.md)

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`globalUniforms`](../interfaces/WebGLSystems.md#globaluniforms)

#### Inherited from

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`globalUniforms`](../interfaces/WebGLSystems.md#globaluniforms)

***

### graphicsContext

> **graphicsContext**: [`GraphicsContextSystem`](GraphicsContextSystem.md)

Defined in: node\_modules/pixi.js/lib/scene/graphics/GraphicsMixins.d.ts:7

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`graphicsContext`](../interfaces/WebGLSystems.md#graphicscontext)

#### Inherited from

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`graphicsContext`](../interfaces/WebGLSystems.md#graphicscontext)

***

### hello

> **hello**: [`HelloSystem`](HelloSystem.md)

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`hello`](../interfaces/WebGLSystems.md#hello)

#### Inherited from

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`hello`](../interfaces/WebGLSystems.md#hello)

***

### htmlText

> **htmlText**: [`HTMLTextSystem`](HTMLTextSystem.md)

Defined in: node\_modules/pixi.js/lib/scene/text-html/TextHTMLMixins.d.ts:7

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`htmlText`](../interfaces/WebGLSystems.md#htmltext)

#### Inherited from

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`htmlText`](../interfaces/WebGLSystems.md#htmltext)

***

### initHook

> **initHook**: [`RendererInitHook`](RendererInitHook.md)

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`initHook`](../interfaces/WebGLSystems.md#inithook)

#### Inherited from

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`initHook`](../interfaces/WebGLSystems.md#inithook)

***

### limits

> **limits**: [`GlLimitsSystem`](GlLimitsSystem.md)

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`limits`](../interfaces/WebGLSystems.md#limits)

#### Inherited from

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`limits`](../interfaces/WebGLSystems.md#limits)

***

### name

> `readonly` **name**: `string`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:191

The name of the renderer.

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`name`](AbstractRenderer.md#name)

***

### renderableGC

> **renderableGC**: [`RenderableGCSystem`](RenderableGCSystem.md)

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`renderableGC`](../interfaces/WebGLSystems.md#renderablegc)

#### Inherited from

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`renderableGC`](../interfaces/WebGLSystems.md#renderablegc)

***

### renderGroup

> **renderGroup**: [`RenderGroupSystem`](RenderGroupSystem.md)

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`renderGroup`](../interfaces/WebGLSystems.md#rendergroup)

#### Inherited from

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`renderGroup`](../interfaces/WebGLSystems.md#rendergroup)

***

### renderPipes

> `readonly` **renderPipes**: [`WebGLPipes`](../type-aliases/WebGLPipes.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:201

**`Internal`**

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`renderPipes`](AbstractRenderer.md#renderpipes)

***

### renderTarget

> **renderTarget**: [`GlRenderTargetSystem`](GlRenderTargetSystem.md)

RenderTargetSystem instance.

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`renderTarget`](../interfaces/WebGLSystems.md#rendertarget)

#### Inherited from

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`renderTarget`](../interfaces/WebGLSystems.md#rendertarget)

***

### runners

> `readonly` **runners**: `Runners`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:199

**`Internal`**

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`runners`](AbstractRenderer.md#runners)

***

### scheduler

> **scheduler**: [`SchedulerSystem`](SchedulerSystem.md)

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`scheduler`](../interfaces/WebGLSystems.md#scheduler)

#### Inherited from

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`scheduler`](../interfaces/WebGLSystems.md#scheduler)

***

### shader

> **shader**: [`GlShaderSystem`](GlShaderSystem.md)

ShaderSystem instance.

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`shader`](../interfaces/WebGLSystems.md#shader)

#### Inherited from

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`shader`](../interfaces/WebGLSystems.md#shader)

***

### state

> **state**: [`GlStateSystem`](GlStateSystem.md)

StateSystem instance.

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`state`](../interfaces/WebGLSystems.md#state)

#### Inherited from

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`state`](../interfaces/WebGLSystems.md#state)

***

### stencil

> **stencil**: [`GlStencilSystem`](GlStencilSystem.md)

StencilSystem instance.

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`stencil`](../interfaces/WebGLSystems.md#stencil)

#### Inherited from

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`stencil`](../interfaces/WebGLSystems.md#stencil)

***

### texture

> **texture**: [`GlTextureSystem`](GlTextureSystem.md)

TextureSystem instance.

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`texture`](../interfaces/WebGLSystems.md#texture)

#### Inherited from

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`texture`](../interfaces/WebGLSystems.md#texture)

***

### textureGC

> **textureGC**: [`TextureGCSystem`](TextureGCSystem.md)

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`textureGC`](../interfaces/WebGLSystems.md#texturegc)

#### Inherited from

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`textureGC`](../interfaces/WebGLSystems.md#texturegc)

***

### textureGenerator

> **textureGenerator**: [`GenerateTextureSystem`](GenerateTextureSystem.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:207

System that manages the generation of textures from the renderer

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`textureGenerator`](../interfaces/WebGLSystems.md#texturegenerator)

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`textureGenerator`](AbstractRenderer.md#texturegenerator)

***

### tick

> **tick**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:193

The current tick of the renderer.

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`tick`](AbstractRenderer.md#tick)

***

### type

> `readonly` **type**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:189

**`Internal`**

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`type`](AbstractRenderer.md#type)

***

### ubo

> **ubo**: [`GlUboSystem`](GlUboSystem.md)

UboSystem instance.

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`ubo`](../interfaces/WebGLSystems.md#ubo)

#### Inherited from

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`ubo`](../interfaces/WebGLSystems.md#ubo)

***

### uid

> `readonly` **uid**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:195

**`Internal`**

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`uid`](AbstractRenderer.md#uid)

***

### uniformGroup

> **uniformGroup**: [`GlUniformGroupSystem`](GlUniformGroupSystem.md)

UniformGroupSystem instance.

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`uniformGroup`](../interfaces/WebGLSystems.md#uniformgroup)

#### Inherited from

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`uniformGroup`](../interfaces/WebGLSystems.md#uniformgroup)

***

### view

> **view**: [`ViewSystem`](ViewSystem.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:203

The view system manages the main canvas that is attached to the DOM

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`view`](../interfaces/WebGLSystems.md#view)

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`view`](AbstractRenderer.md#view)

***

### defaultOptions

> `static` **defaultOptions**: `object`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:153

The default options for the renderer.

#### failIfMajorPerformanceCaveat

> **failIfMajorPerformanceCaveat**: `boolean`

Should the `failIfMajorPerformanceCaveat` flag be enabled as a context option used in the `isWebGLSupported`
function. If set to true, a WebGL renderer can fail to be created if the browser thinks there could be
performance issues when using WebGL.

In PixiJS v6 this has changed from true to false by default, to allow WebGL to work in as many
scenarios as possible. However, some users may have a poor experience, for example, if a user has a gpu or
driver version blacklisted by the
browser.

If your application requires high performance rendering, you may wish to set this to false.
We recommend one of two options if you decide to set this flag to false:

1: Use the Canvas renderer as a fallback in case high performance WebGL is
   not supported.

2: Call `isWebGLSupported` (which if found in the utils package) in your code before attempting to create a
   PixiJS renderer, and show an error message to the user if the function returns false, explaining that their
   device & browser combination does not support high performance WebGL.
   This is a much better strategy than trying to create a PixiJS renderer and finding it then fails.

##### Default

```ts
false
```

#### resolution

> **resolution**: `number`

Default resolution / device pixel ratio of the renderer.

##### Default

```ts
1
```

#### roundPixels

> **roundPixels**: `boolean`

Should round pixels be forced when rendering?

##### Default

```ts
false
```

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`defaultOptions`](AbstractRenderer.md#defaultoptions)

***

### prefixed

> `static` **prefixed**: `string` \| `boolean`

Defined in: node\_modules/eventemitter3/index.d.ts:9

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`prefixed`](AbstractRenderer.md#prefixed)

***

### canvas

#### Get Signature

> **get** **canvas**(): `CANVAS`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:269

The canvas element that everything is drawn to.

##### Returns

`CANVAS`

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`canvas`](AbstractRenderer.md#canvas-1)

***

### height

#### Get Signature

> **get** **height**(): `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:264

Same as view.height, actual number of pixels in the canvas by vertical.

##### Default

```ts
600
```

##### Returns

`number`

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`height`](AbstractRenderer.md#height)

***

### lastObjectRendered

#### Get Signature

> **get** **lastObjectRendered**(): [`Container`](Container.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:274

the last object rendered by the renderer. Useful for other plugins like interaction managers

##### Returns

[`Container`](Container.md)

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`lastObjectRendered`](AbstractRenderer.md#lastobjectrendered)

***

### renderingToScreen

#### Get Signature

> **get** **renderingToScreen**(): `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:280

Flag if we are rendering to the screen vs renderTexture

##### Default

```ts
true
```

##### Returns

`boolean`

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`renderingToScreen`](AbstractRenderer.md#renderingtoscreen)

***

### resolution

#### Get Signature

> **get** **resolution**(): `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:251

The resolution / device pixel ratio of the renderer.

##### Returns

`number`

#### Set Signature

> **set** **resolution**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:252

##### Parameters

###### value

`number`

##### Returns

`void`

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`resolution`](AbstractRenderer.md#resolution)

***

### roundPixels

#### Get Signature

> **get** **roundPixels**(): `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:315

Whether the renderer will round coordinates to whole pixels when rendering.
Can be overridden on a per scene item basis.

##### Returns

`boolean`

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`roundPixels`](AbstractRenderer.md#roundpixels)

***

### screen

#### Get Signature

> **get** **screen**(): [`Rectangle`](Rectangle.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:286

Measurements of the screen. (0, 0, screenWidth, screenHeight).

Its safe to use as filterArea or hitArea for the whole stage.

##### Returns

[`Rectangle`](Rectangle.md)

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`screen`](AbstractRenderer.md#screen)

***

### width

#### Get Signature

> **get** **width**(): `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:259

Same as view.width, actual number of pixels in the canvas by horizontal.

##### Default

```ts
800
```

##### Returns

`number`

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`width`](AbstractRenderer.md#width)

***

### addListener()

> **addListener**\<`T`\>(`event`, `fn`, `context?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:45

#### Type Parameters

##### T

`T` *extends* `"resize"`

#### Parameters

##### event

`T`

##### fn

(...`args`) => `void`

##### context?

`any`

#### Returns

`this`

#### Inherited from

`AbstractRenderer.addListener`

***

### clear()

> **clear**(`options?`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:249

Clears the render target.

#### Parameters

##### options?

[`ClearOptions`](../interfaces/ClearOptions.md)

The options to use when clearing the render target.

#### Returns

`void`

#### Advanced

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`clear`](AbstractRenderer.md#clear)

***

### destroy()

> **destroy**(`options?`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:304

#### Parameters

##### options?

[`RendererDestroyOptions`](../type-aliases/RendererDestroyOptions.md)

#### Returns

`void`

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`destroy`](AbstractRenderer.md#destroy)

***

### emit()

> **emit**\<`T`\>(`event`, ...`args`): `boolean`

Defined in: node\_modules/eventemitter3/index.d.ts:32

Calls each of the listeners registered for a given event.

#### Type Parameters

##### T

`T` *extends* `"resize"`

#### Parameters

##### event

`T`

##### args

...[`ArgumentMap`](../namespaces/EventEmitter/type-aliases/ArgumentMap.md)\<\{ `resize`: \[`number`, `number`, `number`\]; \}\>\[`Extract`\<`T`, `"resize"`\>\]

#### Returns

`boolean`

#### Inherited from

`AbstractRenderer.emit`

***

### eventNames()

> **eventNames**(): `"resize"`[]

Defined in: node\_modules/eventemitter3/index.d.ts:15

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

`"resize"`[]

#### Inherited from

`AbstractRenderer.eventNames`

***

### generateTexture()

> **generateTexture**(`options`): [`Texture`](Texture.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:310

Generate a texture from a container.

#### Parameters

##### options

[`Container`](Container.md)\<[`ContainerChild`](../type-aliases/ContainerChild.md)\> \| [`GenerateTextureOptions`](../type-aliases/GenerateTextureOptions.md)

options or container target to use when generating the texture

#### Returns

[`Texture`](Texture.md)

a texture

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`generateTexture`](AbstractRenderer.md#generatetexture)

***

### init()

> **init**(`options?`): `Promise`\<`void`\>

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:222

Initialize the renderer.

#### Parameters

##### options?

`Partial`\<[`WebGLOptions`](../interfaces/WebGLOptions.md)\>

The options to use to create the renderer.

#### Returns

`Promise`\<`void`\>

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`init`](AbstractRenderer.md#init)

***

### listenerCount()

> **listenerCount**(`event`): `number`

Defined in: node\_modules/eventemitter3/index.d.ts:27

Return the number of listeners listening to a given event.

#### Parameters

##### event

`"resize"`

#### Returns

`number`

#### Inherited from

`AbstractRenderer.listenerCount`

***

### listeners()

> **listeners**\<`T`\>(`event`): (...`args`) => `void`[]

Defined in: node\_modules/eventemitter3/index.d.ts:20

Return the listeners registered for a given event.

#### Type Parameters

##### T

`T` *extends* `"resize"`

#### Parameters

##### event

`T`

#### Returns

(...`args`) => `void`[]

#### Inherited from

`AbstractRenderer.listeners`

***

### off()

> **off**\<`T`\>(`event`, `fn?`, `context?`, `once?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:69

#### Type Parameters

##### T

`T` *extends* `"resize"`

#### Parameters

##### event

`T`

##### fn?

(...`args`) => `void`

##### context?

`any`

##### once?

`boolean`

#### Returns

`this`

#### Inherited from

`AbstractRenderer.off`

***

### on()

> **on**\<`T`\>(`event`, `fn`, `context?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:40

Add a listener for a given event.

#### Type Parameters

##### T

`T` *extends* `"resize"`

#### Parameters

##### event

`T`

##### fn

(...`args`) => `void`

##### context?

`any`

#### Returns

`this`

#### Inherited from

`AbstractRenderer.on`

***

### once()

> **once**\<`T`\>(`event`, `fn`, `context?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:54

Add a one-time listener for a given event.

#### Type Parameters

##### T

`T` *extends* `"resize"`

#### Parameters

##### event

`T`

##### fn

(...`args`) => `void`

##### context?

`any`

#### Returns

`this`

#### Inherited from

`AbstractRenderer.once`

***

### removeAllListeners()

> **removeAllListeners**(`event?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:79

Remove all listeners, or those of the specified event.

#### Parameters

##### event?

`"resize"`

#### Returns

`this`

#### Inherited from

`AbstractRenderer.removeAllListeners`

***

### removeListener()

> **removeListener**\<`T`\>(`event`, `fn?`, `context?`, `once?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:63

Remove the listeners of a given event.

#### Type Parameters

##### T

`T` *extends* `"resize"`

#### Parameters

##### event

`T`

##### fn?

(...`args`) => `void`

##### context?

`any`

##### once?

`boolean`

#### Returns

`this`

#### Inherited from

`AbstractRenderer.removeListener`

***

### render()

#### Call Signature

> **render**(`options`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:229

Renders the object to its view.

##### Parameters

###### options

[`Container`](Container.md)\<[`ContainerChild`](../type-aliases/ContainerChild.md)\> \| [`RenderOptions`](../interfaces/RenderOptions.md)

The options to render with.

[`Container`](Container.md)\<[`ContainerChild`](../type-aliases/ContainerChild.md)\>

***

[`RenderOptions`](../interfaces/RenderOptions.md)

##### Returns

`void`

##### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`render`](AbstractRenderer.md#render)

#### Call Signature

> **render**(`container`, `options`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:231

##### Parameters

###### container

[`Container`](Container.md)

###### options

###### renderTexture

`any`

##### Returns

`void`

##### Deprecated

since 8.0.0

##### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`render`](AbstractRenderer.md#render)

***

### resetState()

> **resetState**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:345

Resets the rendering state of the renderer.
This is useful when you want to use the WebGL context directly and need to ensure PixiJS's internal state
stays synchronized. When modifying the WebGL context state externally, calling this method before the next Pixi
render will reset all internal caches and ensure it executes correctly.

This is particularly useful when combining PixiJS with other rendering engines like Three.js:
```js
// Reset Three.js state
threeRenderer.resetState();

// Render a Three.js scene
threeRenderer.render(threeScene, threeCamera);

// Reset PixiJS state since Three.js modified the WebGL context
pixiRenderer.resetState();

// Now render Pixi content
pixiRenderer.render(pixiScene);
```

#### Returns

`void`

#### Advanced

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`resetState`](AbstractRenderer.md#resetstate)

***

### resize()

> **resize**(`desiredScreenWidth`, `desiredScreenHeight`, `resolution?`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:240

Resizes the WebGL view to the specified width and height.

#### Parameters

##### desiredScreenWidth

`number`

The desired width of the screen.

##### desiredScreenHeight

`number`

The desired height of the screen.

##### resolution?

`number`

The resolution / device pixel ratio of the renderer.

#### Returns

`void`

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`resize`](AbstractRenderer.md#resize)

## rendering

### prepare

> **prepare**: [`PrepareBase`](PrepareBase.md)

Defined in: node\_modules/pixi.js/lib/prepare/PrepareMixins.d.ts:13

The prepare mixin provides methods to prepare display objects for rendering.
It is used to ensure that textures and other resources are ready before rendering.

#### Advanced

#### Implementation of

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`prepare`](../interfaces/WebGLSystems.md#prepare)

#### Inherited from

[`WebGLSystems`](../interfaces/WebGLSystems.md).[`prepare`](../interfaces/WebGLSystems.md#prepare)
