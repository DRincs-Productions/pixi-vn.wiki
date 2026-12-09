[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / OnClearHandler

# Type Alias: OnClearHandler

> **OnClearHandler** = () => `void`

Defined in: [src/interfaces/GameStateHandlers.ts:40](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/interfaces/GameStateHandlers.ts#L40)

Handler registered with `Game.addOnClear`. It runs synchronously every time `Game.clear` resets
the game (including at the beginning of `Game.start`), after the built-in modules have been
cleared, so an external library can reset its own state too.

## Returns

`void`
