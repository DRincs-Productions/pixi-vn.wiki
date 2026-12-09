[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [transitions](../index.md) / glitchOut

# Function: glitchOut()

> **glitchOut**(`alias`, `props?`, `priority?`): `string`[] \| `undefined`

Defined in: [src/canvas/functions/canvas-transition.ts:2497](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/canvas/functions/canvas-transition.ts#L2497)

Remove a image from the canvas with a glitch effect: digital-corruption bursts build up until the
image is removed. See [glitchIn](glitchIn.md) and [GlitchInOutProps](../../../interfaces/GlitchInOutProps.md).

## Parameters

### alias

`string`

The unique alias of the image. You can use this alias to refer to this image

### props?

[`GlitchInOutProps`](../../../interfaces/GlitchInOutProps.md) = `{}`

The properties of the effect

### priority?

`UPDATE_PRIORITY`

The priority of the effect

## Returns

`string`[] \| `undefined`

The ids of the tickers that are used in the effect.
