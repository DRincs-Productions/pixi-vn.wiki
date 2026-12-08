[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / GameStateHookTiming

# Type Alias: GameStateHookTiming

> **GameStateHookTiming** = `"before"` \| `"after"`

Defined in: [src/interfaces/GameStateHandlers.ts:22](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/interfaces/GameStateHandlers.ts#L22)

When a [OnRestoreGameStateHandler](OnRestoreGameStateHandler.md) runs relative to the built-in restoration:
- `"before"`: before any built-in module (history, narration, storage, canvas, sound) is restored.
- `"after"`: after every built-in module has been restored and navigation has completed.
