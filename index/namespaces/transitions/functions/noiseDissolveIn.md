[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [transitions](../index.md) / noiseDissolveIn

# Function: noiseDissolveIn()

## Call Signature

> **noiseDissolveIn**(`target`, `props?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-transition.ts:3100](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/functions/canvas-transition.ts#L3100)

Show a image in the canvas with a noise dissolve: the image appears in organic, noise-shaped
blotches (or a cloudy fade with `edge: "soft"`) - the classic visual-novel image dissolve. See
[NoiseDissolveInOutProps](../../../interfaces/NoiseDissolveInOutProps.md).

### Parameters

#### target

[`TransitionTarget`](../../../type-aliases/TransitionTarget.md)

The alias of the canvas element, which is also the asset to show, or `{ alias, component }` to show a different asset (an asset alias or URL, an array of them for an [ImageContainer](../../../classes/ImageContainer.md), or an existing canvas element) under that alias. A video URL adds a [VideoSprite](../../../classes/VideoSprite.md).

#### props?

[`NoiseDissolveInOutProps`](../../../interfaces/NoiseDissolveInOutProps.md)

The properties of the effect

#### priority?

`UPDATE_PRIORITY`

The priority of the effect

### Returns

`Promise`\<`string`[] \| `undefined`\>

A promise that contains the ids of the tickers that are used in the effect. The promise is resolved when the image is loaded.

## Call Signature

> **noiseDissolveIn**(`alias`, `component?`, `props?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-transition.ts:3109](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/functions/canvas-transition.ts#L3109)

### Parameters

#### alias

`string`

#### component?

[`TransitionComponent`](../../../type-aliases/TransitionComponent.md)

#### props?

[`NoiseDissolveInOutProps`](../../../interfaces/NoiseDissolveInOutProps.md)

#### priority?

`UPDATE_PRIORITY`

### Returns

`Promise`\<`string`[] \| `undefined`\>

### Deprecated

Use `noiseDissolveIn({ alias, component }, props, priority)`, or `noiseDissolveIn(alias, props, priority)`
when the alias is also the asset.
