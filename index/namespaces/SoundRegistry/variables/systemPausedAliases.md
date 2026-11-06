[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [SoundRegistry](../index.md) / systemPausedAliases

# Variable: systemPausedAliases

> `const` **systemPausedAliases**: `Set`\<`string`\>

Defined in: [src/sound/SoundRegistry.ts:19](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/sound/SoundRegistry.ts#L19)

Aliases of [mediaInstances](mediaInstances.md) that were paused by `unsaved.pauseAll`.
Used by `unsaved.resumeAll` to only resume the instances it paused, leaving
any previously-paused instances untouched.
