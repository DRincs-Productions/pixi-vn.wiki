[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / getTemporaryCanvasFromImage

# Function: getTemporaryCanvasFromImage()

> **getTemporaryCanvasFromImage**(`image`, `resolution`): [`CanvasAndContext`](../interfaces/CanvasAndContext.md)

Defined in: node\_modules/pixi.js/lib/scene/text-html/utils/getTemporaryCanvasFromImage.d.ts:15

**`Internal`**

This function converts an image to a canvas, and returns the canvas.
It is used to convert images to canvases to work around a CORS issue where WebGPU cannot
upload an SVGImage to a texture.

It uses the CanvasPool to get an optimal canvas and context, and then draws the image onto it.
Remember to return this canvas is immediately to the CanvasPool for reuse when you are done with it.
(eg upload it to the GPU!)

## Parameters

### image

[`ImageLike`](../interfaces/ImageLike.md)

The image to convert to a canvas.

### resolution

`number`

The resolution of the canvas.

## Returns

[`CanvasAndContext`](../interfaces/CanvasAndContext.md)
