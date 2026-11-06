[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / shockwaveTravel

# Function: shockwaveTravel()

> **shockwaveTravel**(`center`, `bounds`, `wavelength`, `radius`): `number`

Defined in: [src/tickers/utility/filter-effect-utility.ts:108](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/tickers/utility/filter-effect-utility.ts#L108)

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
