[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / mapViewDimensionToGlTarget

# Function: mapViewDimensionToGlTarget()

> **mapViewDimensionToGlTarget**(`gl`): `Record`\<[`TextureSource`](../classes/TextureSource.md)\[`"viewDimension"`\], `number` \| `null`\>

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/texture/utils/mapViewDimensionToGlTarget.d.ts:10

**`Internal`**

Builds a lookup table that maps Pixi's texture view dimension to the appropriate WebGL texture target.

This is about how the texture is *bound/viewed* in shaders, not about how pixel data is uploaded.

## Parameters

### gl

`WebGL2RenderingContext`

WebGL context.

## Returns

`Record`\<[`TextureSource`](../classes/TextureSource.md)\[`"viewDimension"`\], `number` \| `null`\>
