[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / ensureIsBuffer

# Function: ensureIsBuffer()

> **ensureIsBuffer**(`buffer`, `index`): [`Buffer`](../classes/Buffer.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/geometry/utils/ensureIsBuffer.d.ts:13

**`Internal`**

Converts something into a buffer. If it is already a buffer it will pass it through
if it is a number array it will convert it to a float32 array before being passed into a buffer
the buffer will be created with the correct usage flags for geometry attributes

## Parameters

### buffer

`number`[] \| [`Buffer`](../classes/Buffer.md) \| [`TypedArray`](../type-aliases/TypedArray.md)

number array

### index

`boolean`

is this an index buffer?

## Returns

[`Buffer`](../classes/Buffer.md)

a buffer
