[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [transitions](../index.md) / noiseDissolveOut

# Function: noiseDissolveOut()

> **noiseDissolveOut**(`alias`, `props?`, `priority?`): `string`[] \| `undefined`

Defined in: [src/canvas/functions/canvas-transition.ts:2859](https://github.com/DRincs-Productions/pixi-vn/blob/4d0ccdf42d8bd067b937b21f009a9bea5e3401d4/src/canvas/functions/canvas-transition.ts#L2859)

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
