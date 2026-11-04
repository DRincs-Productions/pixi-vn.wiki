[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [transitions](../index.md) / noiseDissolveOut

# Function: noiseDissolveOut()

> **noiseDissolveOut**(`alias`, `props?`, `priority?`): `string`[] \| `undefined`

Defined in: [src/canvas/functions/canvas-transition.ts:3000](https://github.com/DRincs-Productions/pixi-vn/blob/0076fe81aecc7b42558398e9407df9c016a655a5/src/canvas/functions/canvas-transition.ts#L3000)

Remove a image from the canvas with a noise dissolve: the image disappears in noise-shaped
blotches and is then removed. See [noiseDissolveIn](noiseDissolveIn.md) and [NoiseDissolveInOutProps](../../../interfaces/NoiseDissolveInOutProps.md).

## Parameters

### alias

`string`

The unique alias of the image. You can use this alias to refer to this image

### props?

[`NoiseDissolveInOutProps`](../../../interfaces/NoiseDissolveInOutProps.md) = `{}`

The properties of the effect

### priority?

`UPDATE_PRIORITY`

The priority of the effect

## Returns

`string`[] \| `undefined`

The ids of the tickers that are used in the effect.
