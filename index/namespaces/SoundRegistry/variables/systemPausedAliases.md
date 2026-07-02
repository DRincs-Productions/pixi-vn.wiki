[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [SoundRegistry](../index.md) / systemPausedAliases

# Variable: systemPausedAliases

> `const` **systemPausedAliases**: `Set`\<`string`\>

Defined in: [src/sound/SoundRegistry.ts:19](https://github.com/DRincs-Productions/pixi-vn/blob/a12416379d7410c5c0b8d3192fb8a6bcfd036107/src/sound/SoundRegistry.ts#L19)

Aliases of [mediaInstances](mediaInstances.md) that were paused by `pauseUnsavedAll`.
Used by `resumeUnsavedAll` to only resume the instances it paused, leaving
any previously-paused instances untouched.
