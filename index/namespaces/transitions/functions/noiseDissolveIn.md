[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [transitions](../index.md) / noiseDissolveIn

# Function: noiseDissolveIn()

> **noiseDissolveIn**(`alias`, `component?`, `props?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-transition.ts:2832](https://github.com/DRincs-Productions/pixi-vn/blob/4d0ccdf42d8bd067b937b21f009a9bea5e3401d4/src/canvas/functions/canvas-transition.ts#L2832)

Show a image in the canvas with a noise dissolve: the image appears in organic, noise-shaped
blotches (or a cloudy fade with `edge: "soft"`) - the classic visual-novel image dissolve. See
[NoiseDissolveInOutProps](../../../interfaces/NoiseDissolveInOutProps.md).

## Parameters

### alias

`string`

The unique alias of the image. You can use this alias to refer to this image

### component?

`TComponent`

The imageUrl, array of imageUrl or the canvas component. If you don't provide the component, then the alias is used as the url.

### props?

[`NoiseDissolveInOutProps`](../../../interfaces/NoiseDissolveInOutProps.md) = `{}`

The properties of the effect

### priority?

`UPDATE_PRIORITY`

The priority of the effect

## Returns

`Promise`\<`string`[] \| `undefined`\>

A promise that contains the ids of the tickers that are used in the effect. The promise is resolved when the image is loaded.
