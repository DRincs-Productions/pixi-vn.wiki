[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [index](../README.md) / LabelProps

# Interface: LabelProps\<T, StepIdType\>

Defined in: [src/narration/interfaces/LabelProps.ts:3](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/interfaces/LabelProps.ts#L3)

## Type Parameters

### T

`T`

### StepIdType

`StepIdType` = `number`

## Properties

### onLoadingLabel?

> `optional` **onLoadingLabel?**: (`stepId`, `label`) => `void` \| `Promise`\<`void`\>

Defined in: [src/narration/interfaces/LabelProps.ts:29](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/interfaces/LabelProps.ts#L29)

Is a function that will be executed in [Label.onStepStart](../classes/Label.md#onstepstart) if the id of the step is 0
and when the user laods a save file.
When you load a save file, will be executed all onLoadingLabel functions of the [narration.openedLabels](NarrationManagerInterface.md#openedlabels).
It is useful for example to make sure all images used have been cached

#### Parameters

##### stepId

`StepIdType`

Step id

##### label

`T`

Label

#### Returns

`void` \| `Promise`\<`void`\>

#### Example

```typescript
newLabel("id", [], {
    onLoadingLabel: async (stepId, label) => {
        await Assets.load('path/to/image1.png')
        await Assets.load('path/to/image2.png')
    }
})
```

***

### onStepEnd?

> `optional` **onStepEnd?**: (`stepId`, `label`) => `void` \| `Promise`\<`void`\>

Defined in: [src/narration/interfaces/LabelProps.ts:36](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/interfaces/LabelProps.ts#L36)

Is a function that will be executed when the step ends.

#### Parameters

##### stepId

`StepIdType`

Step id

##### label

`T`

Label

#### Returns

`void` \| `Promise`\<`void`\>

***

### onStepStart?

> `optional` **onStepStart?**: (`stepId`, `label`) => `void` \| `Promise`\<`void`\>

Defined in: [src/narration/interfaces/LabelProps.ts:10](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/interfaces/LabelProps.ts#L10)

Is a function that will be executed before any step is executed.

#### Parameters

##### stepId

`StepIdType`

Step id

##### label

`T`

Label

#### Returns

`void` \| `Promise`\<`void`\>
