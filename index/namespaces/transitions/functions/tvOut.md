[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [transitions](../index.md) / tvOut

# Function: tvOut()

> **tvOut**(`alias`, `props?`, `priority?`): `string`[] \| `undefined`

Defined in: [src/canvas/functions/canvas-transition.ts:2974](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/canvas/functions/canvas-transition.ts#L2974)

Remove a image from the canvas like an old TV turning off: the image collapses into a glowing
horizontal line, then into a dot, and is removed. The scale animates around the component's own
anchor/pivot, so a centered anchor looks best. See [tvIn](tvIn.md) and [TvInOutProps](../../../interfaces/TvInOutProps.md).

## Parameters

### alias

`string`

The unique alias of the image. You can use this alias to refer to this image

### props?

[`TvInOutProps`](../../../interfaces/TvInOutProps.md) = `{}`

The properties of the effect

### priority?

`UPDATE_PRIORITY`

The priority of the effect

## Returns

`string`[] \| `undefined`

The ids of the tickers that are used in the effect.
