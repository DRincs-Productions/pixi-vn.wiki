[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / OnClearHandler

# Type Alias: OnClearHandler

> **OnClearHandler** = () => `void`

Defined in: [src/interfaces/GameStateHandlers.ts:54](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/interfaces/GameStateHandlers.ts#L54)

Handler registered with `Game.addOnClear`. It runs synchronously every time `Game.clear` resets
the game (including at the beginning of `Game.start`), after the built-in modules have been
cleared, so an external library can reset its own state too.

## Returns

`void`
