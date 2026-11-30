[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [effects](../index.md) / chromaticAberrationEffect

# Function: chromaticAberrationEffect()

> **chromaticAberrationEffect**(`alias`, `options?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-effect.ts:543](https://github.com/DRincs-Productions/pixi-vn/blob/b450af27061cfdc46ff9f240d5c5b0f6bbcd6ee0/src/canvas/functions/canvas-effect.ts#L543)

Chromatic-aberration the canvas element: the red and blue color channels split apart in opposite
directions and snap back, in a decaying burst
([RGBSplitFilter](https://pixijs.io/filters/docs/RGBSplitFilter.html)).

## Parameters

### alias

`string`

The alias to identify the component.

### options?

[`ChromaticAberrationEffectProps`](../../../interfaces/ChromaticAberrationEffectProps.md) = `{}`

Animation options.

### priority?

`UPDATE_PRIORITY`

The priority of the PixiJS ticker.

## Returns

`Promise`\<`string`[] \| `undefined`\>
