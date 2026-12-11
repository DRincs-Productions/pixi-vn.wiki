[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / OnRestoreGameStateOptions

# Interface: OnRestoreGameStateOptions

Defined in: [src/interfaces/GameStateHandlers.ts:41](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/interfaces/GameStateHandlers.ts#L41)

Options for `Game.addOnRestoreGameState` and `Game.addOnRestoreGameStepState`.

## Properties

### timing?

> `optional` **timing?**: [`GameStateHookTiming`](../type-aliases/GameStateHookTiming.md)

Defined in: [src/interfaces/GameStateHandlers.ts:46](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/interfaces/GameStateHandlers.ts#L46)

When the handler runs relative to the built-in restoration.

#### Default

```ts
"before"
```
