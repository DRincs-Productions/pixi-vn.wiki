[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / WebGLSystems

# Interface: WebGLSystems

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/WebGLRenderer.d.ts:28

The default WebGL renderer, uses WebGL2 contexts.

## Standard

## Extended by

- [`WebGLRenderer`](../classes/WebGLRenderer.md)

## Other

### \_\_devtoolInjected?

> `optional` **\_\_devtoolInjected?**: `boolean`

Defined in: node\_modules/@pixi/devtools/global.d.ts:41

***

### accessibility

> **accessibility**: [`AccessibilitySystem`](../classes/AccessibilitySystem.md)

Defined in: node\_modules/pixi.js/lib/accessibility/AccessibilityMixins.d.ts:14

***

### backBuffer

> **backBuffer**: [`GlBackBufferSystem`](../classes/GlBackBufferSystem.md)

***

### background

> **background**: [`BackgroundSystem`](../classes/BackgroundSystem.md)

***

### buffer

> **buffer**: [`GlBufferSystem`](../classes/GlBufferSystem.md)

***

### canvasText

> **canvasText**: [`AbstractTextSystem`](../classes/AbstractTextSystem.md)

Defined in: node\_modules/pixi.js/lib/scene/text/TextMixins.d.ts:7

***

### colorMask

> **colorMask**: [`GlColorMaskSystem`](../classes/GlColorMaskSystem.md)

***

### context

> **context**: [`GlContextSystem`](../classes/GlContextSystem.md)

***

### encoder

> **encoder**: [`GlEncoderSystem`](../classes/GlEncoderSystem.md)

***

### events

> **events**: [`EventSystem`](../classes/EventSystem.md)

Defined in: node\_modules/pixi.js/lib/events/EventsMixins.d.ts:78

***

### extract

> **extract**: [`ExtractSystem`](../classes/ExtractSystem.md)

***

### filter

> **filter**: [`FilterSystem`](../classes/FilterSystem.md)

Defined in: node\_modules/pixi.js/lib/filters/FilterMixins.d.ts:7

***

### gc

> **gc**: [`GCSystem`](../classes/GCSystem.md)

***

### geometry

> **geometry**: [`GlGeometrySystem`](../classes/GlGeometrySystem.md)

***

### globalUniforms

> **globalUniforms**: [`GlobalUniformSystem`](../classes/GlobalUniformSystem.md)

***

### graphicsContext

> **graphicsContext**: [`GraphicsContextSystem`](../classes/GraphicsContextSystem.md)

Defined in: node\_modules/pixi.js/lib/scene/graphics/GraphicsMixins.d.ts:7

***

### hello

> **hello**: [`HelloSystem`](../classes/HelloSystem.md)

***

### htmlText

> **htmlText**: [`HTMLTextSystem`](../classes/HTMLTextSystem.md)

Defined in: node\_modules/pixi.js/lib/scene/text-html/TextHTMLMixins.d.ts:7

***

### initHook

> **initHook**: [`RendererInitHook`](../classes/RendererInitHook.md)

***

### limits

> **limits**: [`GlLimitsSystem`](../classes/GlLimitsSystem.md)

***

### renderableGC

> **renderableGC**: [`RenderableGCSystem`](../classes/RenderableGCSystem.md)

***

### renderGroup

> **renderGroup**: [`RenderGroupSystem`](../classes/RenderGroupSystem.md)

***

### renderTarget

> **renderTarget**: [`GlRenderTargetSystem`](../classes/GlRenderTargetSystem.md)

***

### scheduler

> **scheduler**: [`SchedulerSystem`](../classes/SchedulerSystem.md)

***

### shader

> **shader**: [`GlShaderSystem`](../classes/GlShaderSystem.md)

***

### state

> **state**: [`GlStateSystem`](../classes/GlStateSystem.md)

***

### stencil

> **stencil**: [`GlStencilSystem`](../classes/GlStencilSystem.md)

***

### texture

> **texture**: [`GlTextureSystem`](../classes/GlTextureSystem.md)

***

### textureGC

> **textureGC**: [`TextureGCSystem`](../classes/TextureGCSystem.md)

***

### textureGenerator

> **textureGenerator**: [`GenerateTextureSystem`](../classes/GenerateTextureSystem.md)

***

### ubo

> **ubo**: [`GlUboSystem`](../classes/GlUboSystem.md)

***

### uniformGroup

> **uniformGroup**: [`GlUniformGroupSystem`](../classes/GlUniformGroupSystem.md)

***

### view

> **view**: [`ViewSystem`](../classes/ViewSystem.md)

## rendering

### prepare

> **prepare**: [`PrepareBase`](../classes/PrepareBase.md)

Defined in: node\_modules/pixi.js/lib/prepare/PrepareMixins.d.ts:13

The prepare mixin provides methods to prepare display objects for rendering.
It is used to ensure that textures and other resources are ready before rendering.

#### Advanced
