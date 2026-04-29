[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / WebGPURenderer

# Class: WebGPURenderer\<T\>

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/WebGPURenderer.d.ts:41

The WebGPU PixiJS Renderer. This renderer allows you to use the next-generation graphics API, WebGPU.
```ts
// Create a new renderer
const renderer = new WebGPURenderer();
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
import { autoDetectRenderer } from 'pixi.js';
// Create a new renderer
const renderer = await autoDetectRenderer();
```

The renderer is composed of systems that manage specific tasks. The following systems are added by default
whenever you create a WebGPU renderer:

| WebGPU Core Systems                      | Systems that are specific to the WebGL renderer                               |
| ---------------------------------------- | ----------------------------------------------------------------------------- |
| [GpuUboSystem](GpuUboSystem.md)           | This manages WebGPU uniform buffer objects feature for shaders                |
| [GpuEncoderSystem](GpuEncoderSystem.md)       | This manages the WebGPU command encoder                                       |
| [GpuDeviceSystem](GpuDeviceSystem.md)        | This manages the WebGPU Device and its extensions                             |
| [GpuBufferSystem](GpuBufferSystem.md)        | This manages buffers and their GPU resources, keeps everything in sync        |
| [GpuTextureSystem](GpuTextureSystem.md)       | This manages textures and their GPU resources, keeps everything in sync       |
| [GpuRenderTargetSystem](GpuRenderTargetSystem.md)  | This manages what we render too. For example the screen, or another texture   |
| [GpuShaderSystem](GpuShaderSystem.md)        | This manages shaders, programs that run on the GPU to output lovely pixels    |
| [GpuStateSystem](GpuStateSystem.md)         | This manages the state of the WebGPU Pipelines. eg the various flags that can be set blend modes / depthTesting etc |
| [PipelineSystem](PipelineSystem.md)         | This manages the WebGPU pipelines, used for rendering                         |
| [GpuColorMaskSystem](GpuColorMaskSystem.md)     | This manages the color mask. Used for color masking                           |
| [GpuStencilSystem](GpuStencilSystem.md)       | This manages the stencil buffer. Used primarily for masking                   |
| [BindGroupSystem](BindGroupSystem.md)        | This manages the WebGPU bind groups. this is how data is bound to a shader when rendering |

The breadth of the API surface provided by the renderer is contained within these systems.

## Standard

## Extends

- [`AbstractRenderer`](AbstractRenderer.md)\<[`WebGPUPipes`](../type-aliases/WebGPUPipes.md), [`WebGPUOptions`](../interfaces/WebGPUOptions.md), `T`\>.[`WebGPUSystems`](../interfaces/WebGPUSystems.md)

## Type Parameters

### T

`T` *extends* [`ICanvas`](../interfaces/ICanvas.md) = `HTMLCanvasElement`

## Implements

- [`WebGPUSystems`](../interfaces/WebGPUSystems.md)

## Constructors

### Constructor

> **new WebGPURenderer**\<`T`\>(): `WebGPURenderer`\<`T`\>

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/WebGPURenderer.d.ts:106

#### Returns

`WebGPURenderer`\<`T`\>

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`constructor`](AbstractRenderer.md#constructor)

## Other

### \_\_devtoolInjected?

> `optional` **\_\_devtoolInjected?**: `boolean`

Defined in: node\_modules/@pixi/devtools/global.d.ts:45

#### Implementation of

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`__devtoolInjected`](../interfaces/WebGPUSystems.md#__devtoolinjected)

#### Inherited from

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`__devtoolInjected`](../interfaces/WebGPUSystems.md#__devtoolinjected)

***

### \_initOptions

> `protected` **\_initOptions**: [`WebGPUOptions`](../interfaces/WebGPUOptions.md)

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

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`accessibility`](../interfaces/WebGPUSystems.md#accessibility)

#### Inherited from

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`accessibility`](../interfaces/WebGPUSystems.md#accessibility)

***

### background

> **background**: [`BackgroundSystem`](BackgroundSystem.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:205

The background system manages the background color and alpha of the main view.

#### Implementation of

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`background`](../interfaces/WebGPUSystems.md#background)

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`background`](AbstractRenderer.md#background)

***

### bindGroup

> **bindGroup**: [`BindGroupSystem`](BindGroupSystem.md)

BindGroupSystem instance.

#### Implementation of

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`bindGroup`](../interfaces/WebGPUSystems.md#bindgroup)

#### Inherited from

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`bindGroup`](../interfaces/WebGPUSystems.md#bindgroup)

***

### buffer

> **buffer**: [`GpuBufferSystem`](GpuBufferSystem.md)

BufferSystem instance.

#### Implementation of

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`buffer`](../interfaces/WebGPUSystems.md#buffer)

#### Inherited from

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`buffer`](../interfaces/WebGPUSystems.md#buffer)

***

### canvasText

> **canvasText**: [`AbstractTextSystem`](AbstractTextSystem.md)

Defined in: node\_modules/pixi.js/lib/scene/text/TextMixins.d.ts:7

#### Implementation of

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`canvasText`](../interfaces/WebGPUSystems.md#canvastext)

#### Inherited from

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`canvasText`](../interfaces/WebGPUSystems.md#canvastext)

***

### colorMask

> **colorMask**: [`GpuColorMaskSystem`](GpuColorMaskSystem.md)

ColorMaskSystem instance.

#### Implementation of

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`colorMask`](../interfaces/WebGPUSystems.md#colormask)

#### Inherited from

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`colorMask`](../interfaces/WebGPUSystems.md#colormask)

***

### config

> `protected` **config**: [`RendererConfig`](../interfaces/RendererConfig.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:209

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`config`](AbstractRenderer.md#config)

***

### device

> **device**: [`GpuDeviceSystem`](GpuDeviceSystem.md)

DeviceSystem instance.

#### Implementation of

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`device`](../interfaces/WebGPUSystems.md#device)

#### Inherited from

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`device`](../interfaces/WebGPUSystems.md#device)

***

### encoder

> **encoder**: [`GpuEncoderSystem`](GpuEncoderSystem.md)

EncoderSystem instance.

#### Implementation of

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`encoder`](../interfaces/WebGPUSystems.md#encoder)

#### Inherited from

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`encoder`](../interfaces/WebGPUSystems.md#encoder)

***

### events

> **events**: [`EventSystem`](EventSystem.md)

Defined in: node\_modules/pixi.js/lib/events/EventsMixins.d.ts:78

#### Implementation of

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`events`](../interfaces/WebGPUSystems.md#events)

#### Inherited from

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`events`](../interfaces/WebGPUSystems.md#events)

***

### extract

> **extract**: [`ExtractSystem`](ExtractSystem.md)

#### Implementation of

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`extract`](../interfaces/WebGPUSystems.md#extract)

#### Inherited from

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`extract`](../interfaces/WebGPUSystems.md#extract)

***

### filter

> **filter**: [`FilterSystem`](FilterSystem.md)

Defined in: node\_modules/pixi.js/lib/filters/FilterMixins.d.ts:7

#### Implementation of

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`filter`](../interfaces/WebGPUSystems.md#filter)

#### Inherited from

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`filter`](../interfaces/WebGPUSystems.md#filter)

***

### gc

> **gc**: [`GCSystem`](GCSystem.md)

#### Implementation of

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`gc`](../interfaces/WebGPUSystems.md#gc)

#### Inherited from

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`gc`](../interfaces/WebGPUSystems.md#gc)

***

### globalUniforms

> **globalUniforms**: [`GlobalUniformSystem`](GlobalUniformSystem.md)

#### Implementation of

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`globalUniforms`](../interfaces/WebGPUSystems.md#globaluniforms)

#### Inherited from

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`globalUniforms`](../interfaces/WebGPUSystems.md#globaluniforms)

***

### gpu

> **gpu**: [`GPU`](../interfaces/GPU.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/WebGPURenderer.d.ts:105

The WebGPU Device.

***

### graphicsContext

> **graphicsContext**: [`GraphicsContextSystem`](GraphicsContextSystem.md)

Defined in: node\_modules/pixi.js/lib/scene/graphics/GraphicsMixins.d.ts:11

#### Implementation of

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`graphicsContext`](../interfaces/WebGPUSystems.md#graphicscontext)

#### Inherited from

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`graphicsContext`](../interfaces/WebGPUSystems.md#graphicscontext)

***

### hello

> **hello**: [`HelloSystem`](HelloSystem.md)

#### Implementation of

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`hello`](../interfaces/WebGPUSystems.md#hello)

#### Inherited from

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`hello`](../interfaces/WebGPUSystems.md#hello)

***

### htmlText

> **htmlText**: [`HTMLTextSystem`](HTMLTextSystem.md)

Defined in: node\_modules/pixi.js/lib/scene/text-html/TextHTMLMixins.d.ts:7

#### Implementation of

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`htmlText`](../interfaces/WebGPUSystems.md#htmltext)

#### Inherited from

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`htmlText`](../interfaces/WebGPUSystems.md#htmltext)

***

### initHook

> **initHook**: [`RendererInitHook`](RendererInitHook.md)

#### Implementation of

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`initHook`](../interfaces/WebGPUSystems.md#inithook)

#### Inherited from

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`initHook`](../interfaces/WebGPUSystems.md#inithook)

***

### limits

> **limits**: [`GpuLimitsSystem`](GpuLimitsSystem.md)

#### Implementation of

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`limits`](../interfaces/WebGPUSystems.md#limits)

#### Inherited from

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`limits`](../interfaces/WebGPUSystems.md#limits)

***

### name

> `readonly` **name**: `string`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:191

The name of the renderer.

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`name`](AbstractRenderer.md#name)

***

### pipeline

> **pipeline**: [`PipelineSystem`](PipelineSystem.md)

PipelineSystem instance.

#### Implementation of

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`pipeline`](../interfaces/WebGPUSystems.md#pipeline)

#### Inherited from

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`pipeline`](../interfaces/WebGPUSystems.md#pipeline)

***

### renderableGC

> **renderableGC**: [`RenderableGCSystem`](RenderableGCSystem.md)

#### Implementation of

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`renderableGC`](../interfaces/WebGPUSystems.md#renderablegc)

#### Inherited from

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`renderableGC`](../interfaces/WebGPUSystems.md#renderablegc)

***

### renderGroup

> **renderGroup**: [`RenderGroupSystem`](RenderGroupSystem.md)

#### Implementation of

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`renderGroup`](../interfaces/WebGPUSystems.md#rendergroup)

#### Inherited from

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`renderGroup`](../interfaces/WebGPUSystems.md#rendergroup)

***

### renderPipes

> `readonly` **renderPipes**: [`WebGPUPipes`](../type-aliases/WebGPUPipes.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:201

**`Internal`**

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`renderPipes`](AbstractRenderer.md#renderpipes)

***

### renderTarget

> **renderTarget**: [`GpuRenderTargetSystem`](GpuRenderTargetSystem.md)

RenderTargetSystem instance.

#### Implementation of

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`renderTarget`](../interfaces/WebGPUSystems.md#rendertarget)

#### Inherited from

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`renderTarget`](../interfaces/WebGPUSystems.md#rendertarget)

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

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`scheduler`](../interfaces/WebGPUSystems.md#scheduler)

#### Inherited from

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`scheduler`](../interfaces/WebGPUSystems.md#scheduler)

***

### shader

> **shader**: [`GpuShaderSystem`](GpuShaderSystem.md)

ShaderSystem instance.

#### Implementation of

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`shader`](../interfaces/WebGPUSystems.md#shader)

#### Inherited from

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`shader`](../interfaces/WebGPUSystems.md#shader)

***

### state

> **state**: [`GpuStateSystem`](GpuStateSystem.md)

StateSystem instance.

#### Implementation of

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`state`](../interfaces/WebGPUSystems.md#state)

#### Inherited from

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`state`](../interfaces/WebGPUSystems.md#state)

***

### stencil

> **stencil**: [`GpuStencilSystem`](GpuStencilSystem.md)

StencilSystem instance.

#### Implementation of

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`stencil`](../interfaces/WebGPUSystems.md#stencil)

#### Inherited from

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`stencil`](../interfaces/WebGPUSystems.md#stencil)

***

### texture

> **texture**: [`GpuTextureSystem`](GpuTextureSystem.md)

TextureSystem instance.

#### Implementation of

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`texture`](../interfaces/WebGPUSystems.md#texture)

#### Inherited from

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`texture`](../interfaces/WebGPUSystems.md#texture)

***

### textureGC

> **textureGC**: [`TextureGCSystem`](TextureGCSystem.md)

#### Implementation of

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`textureGC`](../interfaces/WebGPUSystems.md#texturegc)

#### Inherited from

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`textureGC`](../interfaces/WebGPUSystems.md#texturegc)

***

### textureGenerator

> **textureGenerator**: [`GenerateTextureSystem`](GenerateTextureSystem.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:207

System that manages the generation of textures from the renderer

#### Implementation of

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`textureGenerator`](../interfaces/WebGPUSystems.md#texturegenerator)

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

> **ubo**: [`GpuUboSystem`](GpuUboSystem.md)

UboSystem instance.

#### Implementation of

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`ubo`](../interfaces/WebGPUSystems.md#ubo)

#### Inherited from

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`ubo`](../interfaces/WebGPUSystems.md#ubo)

***

### uid

> `readonly` **uid**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:195

**`Internal`**

#### Inherited from

[`AbstractRenderer`](AbstractRenderer.md).[`uid`](AbstractRenderer.md#uid)

***

### view

> **view**: [`ViewSystem`](ViewSystem.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:203

The view system manages the main canvas that is attached to the DOM

#### Implementation of

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`view`](../interfaces/WebGPUSystems.md#view)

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

`Partial`\<[`WebGPUOptions`](../interfaces/WebGPUOptions.md)\>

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

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`prepare`](../interfaces/WebGPUSystems.md#prepare)

#### Inherited from

[`WebGPUSystems`](../interfaces/WebGPUSystems.md).[`prepare`](../interfaces/WebGPUSystems.md#prepare)
