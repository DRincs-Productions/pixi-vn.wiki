[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [transitions](../index.md) / tvIn

# Function: tvIn()

## Call Signature

> **tvIn**(`target`, `props?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-transition.ts:3226](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/functions/canvas-transition.ts#L3226)

Show a image in the canvas like an old TV turning on: a bright dot stretches into a glowing
horizontal line, which then opens up into the full image, with CRT scanlines. The scale animates
around the component's own anchor/pivot, so a centered anchor looks best. See
[TvInOutProps](../../../interfaces/TvInOutProps.md).

### Parameters

#### target

[`TransitionTarget`](../../../type-aliases/TransitionTarget.md)

The alias of the canvas element, which is also the asset to show, or `{ alias, component }` to show a different asset (an asset alias or URL, an array of them for an [ImageContainer](../../../classes/ImageContainer.md), or an existing canvas element) under that alias. A video URL adds a [VideoSprite](../../../classes/VideoSprite.md).

#### props?

[`TvInOutProps`](../../../interfaces/TvInOutProps.md)

The properties of the effect

#### priority?

`UPDATE_PRIORITY`

The priority of the effect

### Returns

`Promise`\<`string`[] \| `undefined`\>

A promise that contains the ids of the tickers that are used in the effect. The promise is resolved when the image is loaded.

## Call Signature

> **tvIn**(`alias`, `component?`, `props?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-transition.ts:3235](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/functions/canvas-transition.ts#L3235)

### Parameters

#### alias

`string`

#### component?

[`TransitionComponent`](../../../type-aliases/TransitionComponent.md)

#### props?

[`TvInOutProps`](../../../interfaces/TvInOutProps.md)

#### priority?

`UPDATE_PRIORITY`

### Returns

`Promise`\<`string`[] \| `undefined`\>

### Deprecated

Use `tvIn({ alias, component }, props, priority)`, or `tvIn(alias, props, priority)`
when the alias is also the asset.
