[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / zoomBlurPadding

# Function: zoomBlurPadding()

> **zoomBlurPadding**(`center`, `strength`, `width`, `height`): `number`

Defined in: [src/tickers/utility/filter-effect-utility.ts:89](https://github.com/DRincs-Productions/pixi-vn/blob/a3053a596d52534859cb1021678da3281872a079/src/tickers/utility/filter-effect-utility.ts#L89)

Padding a `ZoomBlurFilter` needs for its streaks to extend past the component instead of being cut:
a pixel at distance `d` from the center samples back to `d * (1 - strength)`, so content at distance
`D` reaches `D / (1 - strength)`. `strength` is capped at 0.5 (padding at most `D`) - the outermost
streaks are faint anyway.

## Parameters

### center

#### x

`number`

#### y

`number`

### strength

`number`

### width

`number`

### height

`number`

## Returns

`number`
