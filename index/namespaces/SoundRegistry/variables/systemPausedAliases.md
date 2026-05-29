[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [SoundRegistry](../index.md) / systemPausedAliases

# Variable: systemPausedAliases

> `const` **systemPausedAliases**: `Set`\<`string`\>

Defined in: [src/sound/SoundRegistry.ts:19](https://github.com/DRincs-Productions/pixi-vn/blob/f23b19de5082f4b4e25f9d3eca6e269b8cca5408/src/sound/SoundRegistry.ts#L19)

Aliases of [mediaInstances](mediaInstances.md) that were paused by `pauseUnsavedAll`.
Used by `resumeUnsavedAll` to only resume the instances it paused, leaving
any previously-paused instances untouched.
