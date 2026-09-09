[**@drincs/pixi-vn**](../../../../../../index.md)

***

[@drincs/pixi-vn](../../../../../../modules.md) / [index](../../../../../index.md) / [Game](../../../index.md) / [testing](../index.md) / setProps

# Function: setProps()

> **setProps**\<`T`\>(`props`): `void`

Defined in: [src/index.ts:599](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/index.ts#L599)

Updates the live props every [GameTestingAPI](../interfaces/GameTestingAPI.md) action merges `extraProps` on top of.
Call this unconditionally from wherever your app builds its `StepLabelProps` (e.g. the end
of a `useGameProps()`-style hook that already runs throughout the app) — it's a cheap
assignment, safe to call whether or not testing is currently [enable](enable.md)d.

## Type Parameters

### T

`T` *extends* `object` = \{ \}

## Parameters

### props

[`StepLabelPropsType`](../../../../../type-aliases/StepLabelPropsType.md)\<`T`\>

The app's current `StepLabelProps` (the same object your UI passes to
`narration.continue`/`Game.start`).

## Returns

`void`
