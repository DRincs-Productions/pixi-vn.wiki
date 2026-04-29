[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / RenderOptions

# Interface: RenderOptions

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:46

The options for rendering a view.

## Standard

## Extends

- [`ClearOptions`](ClearOptions.md)

## Properties

### clear?

> `optional` **clear?**: [`CLEAR_OR_BOOL`](../type-aliases/CLEAR_OR_BOOL.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:66

The clear mode to use.

#### Inherited from

[`ClearOptions`](ClearOptions.md).[`clear`](ClearOptions.md#clear)

***

### clearColor?

> `optional` **clearColor?**: [`ColorSource`](../type-aliases/ColorSource.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:64

The color to clear with.

#### Inherited from

[`ClearOptions`](ClearOptions.md).[`clearColor`](ClearOptions.md#clearcolor)

***

### container

> **container**: [`Container`](../classes/Container.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:48

The container to render.

***

### layer?

> `optional` **layer?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:84

Array layer index to render/clear to when the target is an array-backed texture source (e.g. `arrayLayerCount > 1`).

This maps to WebGPU's `GPUTextureViewDescriptor.baseArrayLayer` when creating render-attachment views.

#### Default

```ts
0
```

#### Advanced

#### Inherited from

[`ClearOptions`](ClearOptions.md).[`layer`](ClearOptions.md#layer)

***

### mipLevel?

> `optional` **mipLevel?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:76

Mip level to render/clear to when the target is a texture-backed render surface.

#### Default

0

Note: When rendering to a [Texture](../classes/Texture.md) target, Pixi renders into the underlying [TextureSource](../classes/TextureSource.md)
(via an internal [RenderTarget](../classes/RenderTarget.md)). The texture's `frame` is interpreted in mip 0 space and is scaled/clamped
to the requested mip level.

#### Advanced

#### Inherited from

[`ClearOptions`](ClearOptions.md).[`mipLevel`](ClearOptions.md#miplevel)

***

### target?

> `optional` **target?**: [`RenderSurface`](../type-aliases/RenderSurface.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:62

The render target to render. if this target is a canvas and  you are using the WebGL renderer,
please ensure you have set `multiView` to `true` on renderer.

#### Inherited from

[`ClearOptions`](ClearOptions.md).[`target`](ClearOptions.md#target)

***

### transform?

> `optional` **transform?**: [`Matrix`](../classes/Matrix.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/AbstractRenderer.d.ts:50

the transform to apply to the container.
