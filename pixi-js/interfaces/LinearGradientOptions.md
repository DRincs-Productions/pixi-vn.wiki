[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / LinearGradientOptions

# Interface: LinearGradientOptions

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/fill/FillGradient.d.ts:52

Options specific to linear gradients.
A linear gradient creates a smooth transition between colors along a straight line defined by start and end points.

## Standard

## Extends

- [`BaseGradientOptions`](BaseGradientOptions.md)

## Properties

### colorStops?

> `optional` **colorStops?**: `object`[]

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/fill/FillGradient.d.ts:26

Array of colors stops to use in the gradient

#### color

> **color**: [`ColorSource`](../type-aliases/ColorSource.md)

#### offset

> **offset**: `number`

#### Inherited from

[`BaseGradientOptions`](BaseGradientOptions.md).[`colorStops`](BaseGradientOptions.md#colorstops)

***

### end?

> `optional` **end?**: [`PointData`](PointData.md)

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/fill/FillGradient.d.ts:68

The end point of the gradient.
This point defines where the gradient ends.
It is represented as a PointData object containing x and y coordinates.
The coordinates are in local space by default (0-1), but can be in global space if specified.

***

### start?

> `optional` **start?**: [`PointData`](PointData.md)

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/fill/FillGradient.d.ts:61

The start point of the gradient.
This point defines where the gradient begins.
It is represented as a PointData object containing x and y coordinates.
The coordinates are in local space by default (0-1), but can be in global space if specified.

***

### textureSize?

> `optional` **textureSize?**: `number`

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/fill/FillGradient.d.ts:38

The size of the texture to use for the gradient - this is for advanced usage.
The texture size does not need to match the size of the object being drawn.
Due to GPU interpolation, gradient textures can be relatively small!
Consider using a larger texture size if your gradient has a lot of very tight color steps

#### Inherited from

[`BaseGradientOptions`](BaseGradientOptions.md).[`textureSize`](BaseGradientOptions.md#texturesize)

***

### textureSpace?

> `optional` **textureSpace?**: [`TextureSpace`](../type-aliases/TextureSpace.md)

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/fill/FillGradient.d.ts:31

Whether coordinates are 'global' or 'local'

#### Inherited from

[`BaseGradientOptions`](BaseGradientOptions.md).[`textureSpace`](BaseGradientOptions.md#texturespace)

***

### type?

> `optional` **type?**: `"linear"`

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/fill/FillGradient.d.ts:54

The type of gradient. Must be 'linear' for linear gradients.

#### Overrides

[`BaseGradientOptions`](BaseGradientOptions.md).[`type`](BaseGradientOptions.md#type)

***

### wrapMode?

> `optional` **wrapMode?**: [`WRAP_MODE`](../type-aliases/WRAP_MODE.md)

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/fill/FillGradient.d.ts:44

The wrap mode of the gradient.
This can be 'clamp-to-edge' or 'repeat'.

#### Default

```ts
'clamp-to-edge'
```

#### Inherited from

[`BaseGradientOptions`](BaseGradientOptions.md).[`wrapMode`](BaseGradientOptions.md#wrapmode)
