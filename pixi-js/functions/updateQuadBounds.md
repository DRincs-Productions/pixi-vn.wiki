[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / updateQuadBounds

# Function: updateQuadBounds()

> **updateQuadBounds**(`bounds`, `anchor`, `texture`): `void`

Defined in: node\_modules/pixi.js/lib/utils/data/updateQuadBounds.d.ts:14

**`Internal`**

Updates the bounds of a quad (a rectangular area) based on the provided texture and anchor point.

This function calculates the minimum and maximum x and y coordinates of the bounds, taking into
account the texture's original dimensions and any trimming that may have been applied to it.

## Parameters

### bounds

[`BoundsData`](../interfaces/BoundsData.md)

The bounds object to be updated. It contains minX, maxX, minY, and maxY properties.

### anchor

[`ObservablePoint`](../classes/ObservablePoint.md)

The anchor point of the texture, which affects the positioning of the bounds.

### texture

[`Texture`](../classes/Texture.md)

The texture whose dimensions and trimming information are used to update the bounds.

## Returns

`void`
