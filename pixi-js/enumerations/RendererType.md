[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / RendererType

# Enumeration: RendererType

Defined in: node\_modules/pixi.js/lib/rendering/renderers/types.d.ts:40

**`Internal`**

Ids for the different render types.
The idea is that you can use bitwise operations to filter whether or not you want to do something
in a certain render type.
Filters for example can be compatible for both webGL or WebGPU but not compatible with canvas.
So internally if it works with both we set filter.compatibleRenderers = RendererType.WEBGL | RendererType.WEBGPU
if it only works with webgl we set filter.compatibleRenderers = RendererType.WEBGL

## Enumeration Members

### BOTH

> **BOTH**: `3`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/types.d.ts:48

Either WebGL or WebGPU renderer

***

### CANVAS

> **CANVAS**: `4`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/types.d.ts:46

The Canvas renderer

***

### WEBGL

> **WEBGL**: `1`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/types.d.ts:42

The WebGL renderer

***

### WEBGPU

> **WEBGPU**: `2`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/types.d.ts:44

The WebGPU renderer
