[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / OnRestoreGameStateOptions

# Interface: OnRestoreGameStateOptions

Defined in: [src/interfaces/GameStateHandlers.ts:41](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/interfaces/GameStateHandlers.ts#L41)

Options for `Game.addOnRestoreGameState` and `Game.addOnRestoreGameStepState`.

## Properties

### timing?

> `optional` **timing?**: [`GameStateHookTiming`](../type-aliases/GameStateHookTiming.md)

Defined in: [src/interfaces/GameStateHandlers.ts:46](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/interfaces/GameStateHandlers.ts#L46)

When the handler runs relative to the built-in restoration.

#### Default

```ts
"before"
```
