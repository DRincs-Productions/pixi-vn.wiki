[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / OnRestoreGameStateOptions

# Interface: OnRestoreGameStateOptions

Defined in: [src/interfaces/GameStateHandlers.ts:41](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/interfaces/GameStateHandlers.ts#L41)

Options for `Game.addOnRestoreGameState` and `Game.addOnRestoreGameStepState`.

## Properties

### timing?

> `optional` **timing?**: [`GameStateHookTiming`](../type-aliases/GameStateHookTiming.md)

Defined in: [src/interfaces/GameStateHandlers.ts:46](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/interfaces/GameStateHandlers.ts#L46)

When the handler runs relative to the built-in restoration.

#### Default

```ts
"before"
```
