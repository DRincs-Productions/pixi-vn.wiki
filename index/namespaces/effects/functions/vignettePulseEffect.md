[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [effects](../index.md) / vignettePulseEffect

# Function: vignettePulseEffect()

> **vignettePulseEffect**(`alias`, `options?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-effect.ts:738](https://github.com/DRincs-Productions/pixi-vn/blob/4d0ccdf42d8bd067b937b21f009a9bea5e3401d4/src/canvas/functions/canvas-effect.ts#L738)

Pulse a vignette on the canvas element: the edges darken and recover, in a repeated, decaying
pulse - built on [CRTFilter](https://pixijs.io/filters/docs/CRTFilter.html) with its
scanline/noise features turned off, isolating just the vignette.

The vignette darkens the corners of the element's own bounding rectangle, so it's meant for
backgrounds and other full-frame images; on a sprite with transparent corners (a character, a
shape) there's little to darken and it barely shows.

## Parameters

### alias

`string`

The alias to identify the component.

### options?

[`VignettePulseEffectProps`](../../../interfaces/VignettePulseEffectProps.md) = `{}`

Animation options.

### priority?

`UPDATE_PRIORITY`

The priority of the PixiJS ticker.

## Returns

`Promise`\<`string`[] \| `undefined`\>
