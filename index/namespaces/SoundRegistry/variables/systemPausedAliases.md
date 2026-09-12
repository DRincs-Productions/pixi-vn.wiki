[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [SoundRegistry](../index.md) / systemPausedAliases

# Variable: systemPausedAliases

> `const` **systemPausedAliases**: `Set`\<`string`\>

Defined in: [src/sound/SoundRegistry.ts:19](https://github.com/DRincs-Productions/pixi-vn/blob/42740243bb158d7dd90787eac6f766a8866b6d14/src/sound/SoundRegistry.ts#L19)

Aliases of [mediaInstances](mediaInstances.md) that were paused by `unsaved.pauseAll`.
Used by `unsaved.resumeAll` to only resume the instances it paused, leaving
any previously-paused instances untouched.
