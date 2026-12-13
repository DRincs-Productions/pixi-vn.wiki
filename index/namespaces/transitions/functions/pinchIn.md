[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [transitions](../index.md) / pinchIn

# Function: pinchIn()

## Call Signature

> **pinchIn**(`target`, `props?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-transition.ts:3326](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/functions/canvas-transition.ts#L3326)

Show a image in the canvas with a pinch effect: the image emerges from a single point, deforming
outward as it settles (or puffs out of it with `mode: "bulge"`). See [PinchInOutProps](../../../interfaces/PinchInOutProps.md).

### Parameters

#### target

[`TransitionTarget`](../../../type-aliases/TransitionTarget.md)

The alias of the canvas element, which is also the asset to show, or `{ alias, component }` to show a different asset (an asset alias or URL, an array of them for an [ImageContainer](../../../classes/ImageContainer.md), or an existing canvas element) under that alias. A video URL adds a [VideoSprite](../../../classes/VideoSprite.md).

#### props?

[`PinchInOutProps`](../../../interfaces/PinchInOutProps.md)

The properties of the effect

#### priority?

`UPDATE_PRIORITY`

The priority of the effect

### Returns

`Promise`\<`string`[] \| `undefined`\>

A promise that contains the ids of the tickers that are used in the effect. The promise is resolved when the image is loaded.

## Call Signature

> **pinchIn**(`alias`, `component?`, `props?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-transition.ts:3335](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/functions/canvas-transition.ts#L3335)

### Parameters

#### alias

`string`

#### component?

[`TransitionComponent`](../../../type-aliases/TransitionComponent.md)

#### props?

[`PinchInOutProps`](../../../interfaces/PinchInOutProps.md)

#### priority?

`UPDATE_PRIORITY`

### Returns

`Promise`\<`string`[] \| `undefined`\>

### Deprecated

Use `pinchIn({ alias, component }, props, priority)`, or `pinchIn(alias, props, priority)`
when the alias is also the asset.
