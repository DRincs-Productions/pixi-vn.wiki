[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / buildGlitchJitter

# Function: buildGlitchJitter()

> **buildGlitchJitter**(`peak`, `decay`, `bursts`): `number`[]

Defined in: [src/tickers/utility/filter-effect-utility.ts:12](https://github.com/DRincs-Productions/pixi-vn/blob/662a18eda36f740f0bb32fbcb4d8555e5b32342b/src/tickers/utility/filter-effect-utility.ts#L12)

Builds a jittery `[0, a, -0.6a, 0.3a, 0, ...]` glitch envelope: each burst snaps to `a`, kicks back
the other way, twitches and settles, with `a` shrinking by `decay` per burst. The sign flips reverse
the slice displacement mid-burst, which reads as a glitch rather than a smooth slide.

## Parameters

### peak

`number`

### decay

`number`

### bursts

`number`

## Returns

`number`[]
