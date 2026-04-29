[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / RenderTargetOptions

# Interface: RenderTargetOptions

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTarget.d.ts:8

Options for creating a render target.

## Advanced

## Properties

### antialias?

> `optional` **antialias?**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTarget.d.ts:24

should this render target be antialiased?

***

### colorTextures?

> `optional` **colorTextures?**: `number` \| [`BindableTexture`](BindableTexture.md)[]

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTarget.d.ts:16

an array of textures, or a number indicating how many color textures there should be

***

### depth?

> `optional` **depth?**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTarget.d.ts:20

should this render target have a depth buffer?

***

### depthStencilTexture?

> `optional` **depthStencilTexture?**: `boolean` \| [`BindableTexture`](BindableTexture.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTarget.d.ts:22

a depth stencil texture that the depth and stencil outputs will be written to

***

### height?

> `optional` **height?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTarget.d.ts:12

the height of the RenderTarget

***

### isRoot?

> `optional` **isRoot?**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTarget.d.ts:26

is this a root element, true if this is gl context owners render target

***

### resolution?

> `optional` **resolution?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTarget.d.ts:14

the resolution of the RenderTarget

***

### stencil?

> `optional` **stencil?**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTarget.d.ts:18

should this render target have a stencil buffer?

***

### width?

> `optional` **width?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/RenderTarget.d.ts:10

the width of the RenderTarget
