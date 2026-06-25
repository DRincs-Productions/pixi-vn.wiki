[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / LabelProps

# Interface: LabelProps\<T, StepIdType\>

Defined in: [src/narration/interfaces/LabelProps.ts:3](https://github.com/DRincs-Productions/pixi-vn/blob/d0efd7c946674f38c83fedbe455cec6ef8d4fb5a/src/narration/interfaces/LabelProps.ts#L3)

## Type Parameters

### T

`T`

### StepIdType

`StepIdType` = `number`

## Properties

### onLoadingLabel?

> `optional` **onLoadingLabel?**: (`stepId`, `label`) => `void` \| `Promise`\<`void`\>

Defined in: [src/narration/interfaces/LabelProps.ts:44](https://github.com/DRincs-Productions/pixi-vn/blob/d0efd7c946674f38c83fedbe455cec6ef8d4fb5a/src/narration/interfaces/LabelProps.ts#L44)

Is a function that will be executed in [onStepStart](#onstepstart) if the id of the step is 0
and when the user laods a save file.
When you load a save file, will be executed all onLoadingLabel functions of the [narration.openedLabels](NarrationManagerInterface.md#openedlabels).
It is useful for example to make sure all images used have been cached

#### Parameters

##### stepId

`StepIdType`

The index of the `step` being executed

##### label

`T`

The `label` being executed

#### Returns

`void` \| `Promise`\<`void`\>

#### Example

```ts title="content/labels/start.label.ts"
newLabel("start", [], {
    onLoadingLabel: async (stepId, label) => {
        await Assets.load('path/to/image1.png')
        await Assets.load('path/to/image2.png')
    }
})
```

***

### onStepEnd?

> `optional` **onStepEnd?**: (`stepId`, `label`) => `void` \| `Promise`\<`void`\>

Defined in: [src/narration/interfaces/LabelProps.ts:65](https://github.com/DRincs-Productions/pixi-vn/blob/d0efd7c946674f38c83fedbe455cec6ef8d4fb5a/src/narration/interfaces/LabelProps.ts#L65)

A function executed after each `step`. See more <DynamicLink href="/start/labels-advanced#onstepend">here</DynamicLink>.

#### Parameters

##### stepId

`StepIdType`

The index of the `step` that ended

##### label

`T`

The `label` containing the `step`

#### Returns

`void` \| `Promise`\<`void`\>

#### Example

```ts
const startLabel = newLabel("start", [
    async () => {
        await showImage("image1", "path/to/image1.png")
        await showImage("image2", "path/to/image2.png")
    }
], {
    onLoadingLabel: async (stepIndex, label) => {
        await Assets.load("path/to/image1.png")
        await Assets.load("path/to/image2.png")
    }
})
```

***

### onStepStart?

> `optional` **onStepStart?**: (`stepId`, `label`) => `void` \| `Promise`\<`void`\>

Defined in: [src/narration/interfaces/LabelProps.ts:25](https://github.com/DRincs-Productions/pixi-vn/blob/d0efd7c946674f38c83fedbe455cec6ef8d4fb5a/src/narration/interfaces/LabelProps.ts#L25)

A function executed before each `step`.

#### Parameters

##### stepId

`StepIdType`

The index of the `step` being executed

##### label

`T`

The `label` containing the `step`

#### Returns

`void` \| `Promise`\<`void`\>

#### Example

```ts
const startLabel = newLabel("start", [
    () => {
        narration.dialogue = "Step 1"
    },
    () => {
        narration.dialogue = "Step 2"
    }
], {
    onStepStart: (stepIndex, label) => {
        console.log(`Step ${stepIndex} started`)
    }
})
```
