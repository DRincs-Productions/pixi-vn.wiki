[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / generateTextureMatrix

# Function: generateTextureMatrix()

> **generateTextureMatrix**(`out`, `style`, `shape`, `matrix?`): [`Matrix`](../classes/Matrix.md)

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/utils/generateTextureFillMatrix.d.ts:23

**`Internal`**

Generates a texture matrix for mapping textures onto shapes.
This function handles both local and global texture space mapping.

In local space, the texture is mapped to fit exactly within the bounds of the shape.
In global space, the texture is mapped using its own dimensions and position.

## Parameters

### out

[`Matrix`](../classes/Matrix.md)

The matrix to store the result in

### style

[`FillStyle`](../interfaces/FillStyle.md) \| [`StrokeStyle`](../interfaces/StrokeStyle.md)

The fill style containing texture and mapping properties

### shape

[`ShapePrimitive`](../interfaces/ShapePrimitive.md)

The shape to map the texture onto

### matrix?

[`Matrix`](../classes/Matrix.md)

Optional transform matrix to apply

## Returns

[`Matrix`](../classes/Matrix.md)

The generated texture matrix for UV mapping

## Example

```ts
const matrix = new Matrix();
const textureMatrix = generateTextureMatrix(matrix, fillStyle, shape);
// textureMatrix now contains the proper UV mapping for the texture
```
