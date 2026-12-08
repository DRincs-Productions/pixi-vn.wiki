[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [transitions](../index.md) / glitchIn

# Function: glitchIn()

> **glitchIn**(`alias`, `component?`, `props?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-transition.ts:2469](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/functions/canvas-transition.ts#L2469)

Show a image in the canvas with a glitch effect: the image materializes out of jittery bursts of
digital-corruption slices with red/blue fringing, which settle as it appears. See
[GlitchInOutProps](../../../interfaces/GlitchInOutProps.md).
When replacing an existing component, waits for its out animation before starting the entrance.

## Parameters

### alias

`string`

The unique alias of the image. You can use this alias to refer to this image

### component?

`TComponent`

The imageUrl, array of imageUrl or the canvas component. If you don't provide the component, then the alias is used as the url.

### props?

[`GlitchInOutProps`](../../../interfaces/GlitchInOutProps.md) = `{}`

The properties of the effect

### priority?

`UPDATE_PRIORITY`

The priority of the effect

## Returns

`Promise`\<`string`[] \| `undefined`\>

A promise that contains the ids of the tickers that are used in the effect. The promise is resolved when the image is loaded.
