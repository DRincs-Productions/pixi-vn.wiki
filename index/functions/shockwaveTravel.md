[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / shockwaveTravel

# Function: shockwaveTravel()

> **shockwaveTravel**(`center`, `bounds`, `wavelength`, `radius`): `number`

Defined in: [src/tickers/utility/filter-effect-utility.ts:108](https://github.com/DRincs-Productions/pixi-vn/blob/a271a0f2a35e2155f1180e6c0914dffe71bc855f/src/tickers/utility/filter-effect-utility.ts#L108)

How far (pixels) a `ShockwaveFilter` ring has to travel to fully leave the component: from `center`
to the farthest corner of `bounds`, plus half a `wavelength` - or just `radius` when the ring is
capped (`radius > 0`).

## Parameters

### center

#### x

`number`

#### y

`number`

### bounds

#### height

`number`

#### width

`number`

### wavelength

`number`

### radius

`number`

## Returns

`number`
