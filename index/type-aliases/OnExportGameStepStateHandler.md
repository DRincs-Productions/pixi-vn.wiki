[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / OnExportGameStepStateHandler

# Type Alias: OnExportGameStepStateHandler

> **OnExportGameStepStateHandler** = (`state`) => `void` \| `Promise`\<`void`\>

Defined in: [src/interfaces/GameStateHandlers.ts:23](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/interfaces/GameStateHandlers.ts#L23)

Handler registered with `Game.addOnExportGameStepState`. It receives the state of a step being
recorded in the go-back history and can add properties to it (declared through
[GameStepStateData](../interfaces/GameStepStateData.md) module augmentation), which are then rewound by `stepHistory.back`.

## Parameters

### state

[`GameStepStateData`](../interfaces/GameStepStateData.md)

## Returns

`void` \| `Promise`\<`void`\>
