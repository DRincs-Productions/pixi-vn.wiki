[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / OnRestoreGameStepStateHandler

# Type Alias: OnRestoreGameStepStateHandler

> **OnRestoreGameStepStateHandler** = (`state`) => `void` \| `Promise`\<`void`\>

Defined in: [src/interfaces/GameStateHandlers.ts:29](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/interfaces/GameStateHandlers.ts#L29)

Handler registered with `Game.addOnRestoreGameStepState`. It receives the step state restored by
`stepHistory.back`, so an external library can read back the data it added during step export.

## Parameters

### state

[`GameStepStateData`](../interfaces/GameStepStateData.md)

## Returns

`void` \| `Promise`\<`void`\>
