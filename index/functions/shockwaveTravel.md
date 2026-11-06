[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / shockwaveTravel

# Function: shockwaveTravel()

> **shockwaveTravel**(`center`, `bounds`, `wavelength`, `radius`): `number`

Defined in: [src/tickers/utility/filter-effect-utility.ts:108](https://github.com/DRincs-Productions/pixi-vn/blob/3a84a00038827c6fe5d109c5e002200f9676af44/src/tickers/utility/filter-effect-utility.ts#L108)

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
