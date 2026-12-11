[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / GameStateHookTiming

# Type Alias: GameStateHookTiming

> **GameStateHookTiming** = `"before"` \| `"after"`

Defined in: [src/interfaces/GameStateHandlers.ts:36](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/interfaces/GameStateHandlers.ts#L36)

When a [OnRestoreGameStateHandler](OnRestoreGameStateHandler.md) runs relative to the built-in restoration:
- `"before"`: before any built-in module (history, narration, storage, canvas, sound) is restored.
- `"after"`: after every built-in module has been restored and navigation has completed.
