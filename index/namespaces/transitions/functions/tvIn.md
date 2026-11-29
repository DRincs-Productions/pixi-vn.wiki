[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [transitions](../index.md) / tvIn

# Function: tvIn()

> **tvIn**(`alias`, `component?`, `props?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-transition.ts:3087](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/canvas/functions/canvas-transition.ts#L3087)

Show a image in the canvas like an old TV turning on: a bright dot stretches into a glowing
horizontal line, which then opens up into the full image, with CRT scanlines. The scale animates
around the component's own anchor/pivot, so a centered anchor looks best. See
[TvInOutProps](../../../interfaces/TvInOutProps.md).

## Parameters

### alias

`string`

The unique alias of the image. You can use this alias to refer to this image

### component?

`TComponent`

The imageUrl, array of imageUrl or the canvas component. If you don't provide the component, then the alias is used as the url.

### props?

[`TvInOutProps`](../../../interfaces/TvInOutProps.md) = `{}`

The properties of the effect

### priority?

`UPDATE_PRIORITY`

The priority of the effect

## Returns

`Promise`\<`string`[] \| `undefined`\>

A promise that contains the ids of the tickers that are used in the effect. The promise is resolved when the image is loaded.
