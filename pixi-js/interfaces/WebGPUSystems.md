[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / WebGPUSystems

# Interface: WebGPUSystems

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/WebGPURenderer.d.ts:27

The default WebGPU systems. These are the systems that are added by default to the WebGPURenderer.

## Standard

## Extended by

- [`WebGPURenderer`](../classes/WebGPURenderer.md)

## Other

### \_\_devtoolInjected?

> `optional` **\_\_devtoolInjected?**: `boolean`

Defined in: node\_modules/@pixi/devtools/global.d.ts:45

***

### accessibility

> **accessibility**: [`AccessibilitySystem`](../classes/AccessibilitySystem.md)

Defined in: node\_modules/pixi.js/lib/accessibility/AccessibilityMixins.d.ts:14

***

### background

> **background**: [`BackgroundSystem`](../classes/BackgroundSystem.md)

***

### bindGroup

> **bindGroup**: [`BindGroupSystem`](../classes/BindGroupSystem.md)

***

### buffer

> **buffer**: [`GpuBufferSystem`](../classes/GpuBufferSystem.md)

***

### canvasText

> **canvasText**: [`AbstractTextSystem`](../classes/AbstractTextSystem.md)

Defined in: node\_modules/pixi.js/lib/scene/text/TextMixins.d.ts:7

***

### colorMask

> **colorMask**: [`GpuColorMaskSystem`](../classes/GpuColorMaskSystem.md)

***

### device

> **device**: [`GpuDeviceSystem`](../classes/GpuDeviceSystem.md)

***

### encoder

> **encoder**: [`GpuEncoderSystem`](../classes/GpuEncoderSystem.md)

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

### globalUniforms

> **globalUniforms**: [`GlobalUniformSystem`](../classes/GlobalUniformSystem.md)

***

### graphicsContext

> **graphicsContext**: [`GraphicsContextSystem`](../classes/GraphicsContextSystem.md)

Defined in: node\_modules/pixi.js/lib/scene/graphics/GraphicsMixins.d.ts:11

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

> **limits**: [`GpuLimitsSystem`](../classes/GpuLimitsSystem.md)

***

### pipeline

> **pipeline**: [`PipelineSystem`](../classes/PipelineSystem.md)

***

### renderableGC

> **renderableGC**: [`RenderableGCSystem`](../classes/RenderableGCSystem.md)

***

### renderGroup

> **renderGroup**: [`RenderGroupSystem`](../classes/RenderGroupSystem.md)

***

### renderTarget

> **renderTarget**: [`GpuRenderTargetSystem`](../classes/GpuRenderTargetSystem.md)

***

### scheduler

> **scheduler**: [`SchedulerSystem`](../classes/SchedulerSystem.md)

***

### shader

> **shader**: [`GpuShaderSystem`](../classes/GpuShaderSystem.md)

***

### state

> **state**: [`GpuStateSystem`](../classes/GpuStateSystem.md)

***

### stencil

> **stencil**: [`GpuStencilSystem`](../classes/GpuStencilSystem.md)

***

### texture

> **texture**: [`GpuTextureSystem`](../classes/GpuTextureSystem.md)

***

### textureGC

> **textureGC**: [`TextureGCSystem`](../classes/TextureGCSystem.md)

***

### textureGenerator

> **textureGenerator**: [`GenerateTextureSystem`](../classes/GenerateTextureSystem.md)

***

### ubo

> **ubo**: [`GpuUboSystem`](../classes/GpuUboSystem.md)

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
