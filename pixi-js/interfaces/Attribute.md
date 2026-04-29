[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / Attribute

# Interface: Attribute

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/geometry/Geometry.d.ts:20

The attribute data for a geometries attributes

## Advanced

## Properties

### buffer

> **buffer**: [`Buffer`](../classes/Buffer.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/geometry/Geometry.d.ts:22

the buffer that this attributes data belongs to

***

### divisor?

> `optional` **divisor?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/geometry/Geometry.d.ts:42

attribute divisor for instanced rendering. Note: this is a **WebGL-only** feature, the WebGPU renderer will
issue a warning if one of the attributes has divisor set.

***

### format?

> `optional` **format?**: [`VertexFormat`](../type-aliases/VertexFormat.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/geometry/Geometry.d.ts:24

the format of the attribute

***

### instance?

> `optional` **instance?**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/geometry/Geometry.d.ts:30

is this an instanced buffer? (defaults to false)

***

### offset?

> `optional` **offset?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/geometry/Geometry.d.ts:28

the offset of the attribute from the buffer, defaults to 0 - in bytes

***

### size?

> `optional` **size?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/geometry/Geometry.d.ts:32

the number of elements to be rendered. If not specified, all vertices after the starting vertex will be drawn.

***

### start?

> `optional` **start?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/geometry/Geometry.d.ts:37

the starting vertex in the geometry to start drawing from. If not specified,
 drawing will start from the first vertex.

***

### stride?

> `optional` **stride?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/geometry/Geometry.d.ts:26

the stride of the data in the buffer - in bytes
