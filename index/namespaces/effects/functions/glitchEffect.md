[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [effects](../index.md) / glitchEffect

# Function: glitchEffect()

> **glitchEffect**(`alias`, `options?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-effect.ts:476](https://github.com/DRincs-Productions/pixi-vn/blob/febe30b69b05960b9b53c55c6afceea002ea5c27/src/canvas/functions/canvas-effect.ts#L476)

Glitch the canvas element: decaying, jittery bursts of digital-corruption slice displacement
([GlitchFilter](https://pixijs.io/filters/docs/GlitchFilter.html)) - each burst snaps,
kicks back the other way and settles - with a matching red/blue channel split layered on top
([RGBSplitFilter](https://pixijs.io/filters/docs/RGBSplitFilter.html), see
[GlitchEffectProps.rgbSplit](../../../interfaces/GlitchEffectProps.md#rgbsplit)). Both filters are removed once done. Returns one ticker id
per filter.

Known cosmetic quirk: `GlitchFilter`'s own `destroy()` (called once this effect completes, to
clean up its displacement texture) can log a harmless `PixiJS Warning: [BindGroup] a
'textureSource'/'textureSampler' was destroyed while still bound to a shader` in the console -
this comes from `pixi-filters`' own implementation, not from this effect, doesn't affect the
component's rendering or state, and every property is still correctly restored/detached.

## Parameters

### alias

`string`

The alias to identify the component.

### options?

[`GlitchEffectProps`](../../../interfaces/GlitchEffectProps.md) = `{}`

Animation options.

### priority?

`UPDATE_PRIORITY`

The priority of the PixiJS ticker.

## Returns

`Promise`\<`string`[] \| `undefined`\>
