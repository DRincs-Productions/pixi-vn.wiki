[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / getCanvasFillStyle

# Function: getCanvasFillStyle()

> **getCanvasFillStyle**(`fillStyle`, `context`, `textMetrics?`, `padding?`, `offsetX?`, `offsetY?`): `string` \| `CanvasPattern` \| `CanvasGradient`

Defined in: node\_modules/pixi.js/lib/scene/text/canvas/utils/getCanvasFillStyle.d.ts:16

**`Internal`**

Converts a PixiJS fill style into a Canvas-compatible fill style.
Handles solid colors, textures, patterns, and gradients.

## Parameters

### fillStyle

[`ConvertedFillStyle`](../interfaces/ConvertedFillStyle.md)

The PixiJS fill style to convert

### context

[`ICanvasRenderingContext2D`](../interfaces/ICanvasRenderingContext2D.md)

The canvas rendering context

### textMetrics?

[`CanvasTextMetrics`](../classes/CanvasTextMetrics.md)

Metrics about the text being rendered

### padding?

`number`

Padding to add to the text metrics (used to ensure that the gradient accommodates the stroke width)

### offsetX?

`number`

X offset for gradient positioning (used for tagged text runs)

### offsetY?

`number`

Y offset for gradient positioning (used for tagged text runs)

## Returns

`string` \| `CanvasPattern` \| `CanvasGradient`

Canvas-compatible fill style (string, CanvasGradient, or CanvasPattern)
