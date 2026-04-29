[**@drincs/pixi-vn**](../../../../README.md)

***

[@drincs/pixi-vn](../../../../README.md) / [index](../../../README.md) / [Game](../README.md) / onLoadingLabel

# Function: onLoadingLabel()

> **onLoadingLabel**(`value`): `void`

Defined in: [src/index.ts:400](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/index.ts#L400)

Is a function that will be executed in [Game.onStepStart](onStepStart.md) if the id of the step is 0
and when the user laods a save file.
When you load a save file, will be executed all onLoadingLabel functions of the [narrationUtils.narration](../../../variables/narration.md).openedLabels.
It is useful for example to make sure all images used have been cached

## Parameters

### value

(`stepId`, `label`) => `void` \| `Promise`\<`void`\>

## Returns

`void`

## Example

```typescript
Game.onLoadingLabel(async (stepId, label) => {
    await Assets.load('path/to/image1.png')
    await Assets.load('path/to/image2.png')
})
```
