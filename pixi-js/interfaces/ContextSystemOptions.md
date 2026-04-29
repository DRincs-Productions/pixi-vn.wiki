[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / ContextSystemOptions

# Interface: ContextSystemOptions

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/context/GlContextSystem.d.ts:24

Options for the context system.

## Advanced

## Properties

### antialias?

> `optional` **antialias?**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/context/GlContextSystem.d.ts:49

Whether to enable antialiasing.

***

### context

> **context**: `WebGL2RenderingContext` \| `null`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/context/GlContextSystem.d.ts:29

User-provided WebGL rendering context object.

***

### multiView

> **multiView**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/context/GlContextSystem.d.ts:60

Whether to enable multi-view rendering. Set to true when rendering to multiple
canvases on the dom.

#### Default

```ts
false
```

***

### powerPreference?

> `optional` **powerPreference?**: [`GpuPowerPreference`](../type-aliases/GpuPowerPreference.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/context/GlContextSystem.d.ts:37

An optional hint indicating what configuration
of GPU is suitable for the WebGL context, can be `'high-performance'` or `'low-power'`. Setting to `'high-performance'`
will prioritize rendering performance over power consumption, while setting to `'low-power'` will prioritize power saving
over rendering performance.

***

### preferWebGLVersion?

> `optional` **preferWebGLVersion?**: `1` \| `2`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/context/GlContextSystem.d.ts:54

The preferred WebGL version to use.

***

### premultipliedAlpha

> **premultipliedAlpha**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/context/GlContextSystem.d.ts:42

Whether the compositor will assume the drawing buffer contains
colors with premultiplied alpha.

***

### preserveDrawingBuffer

> **preserveDrawingBuffer**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/context/GlContextSystem.d.ts:48

Whether to enable drawing buffer preservation.
If enabled, the drawing buffer will preserve
its value until cleared or overwritten. Enable this if you need to call `toDataUrl` on the WebGL context.
