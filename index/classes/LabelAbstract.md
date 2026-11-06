[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / LabelAbstract

# Abstract Class: LabelAbstract\<TLabel, TProps, StepIdType\>

Defined in: [src/narration/classes/LabelAbstract.ts:5](https://github.com/DRincs-Productions/pixi-vn/blob/f55707110b4a4bd56fb1c8547285a9aea26fda31/src/narration/classes/LabelAbstract.ts#L5)

## Extended by

- [`Label`](Label.md)

## Type Parameters

### TLabel

`TLabel`

### TProps

`TProps` *extends* `object` = \{ \}

### StepIdType

`StepIdType` = `number`

## Implements

- [`LabelProps`](../interfaces/LabelProps.md)\<`TLabel`, `StepIdType`\>

## Constructors

### Constructor

> **new LabelAbstract**\<`TLabel`, `TProps`, `StepIdType`\>(`id`, `props?`): `LabelAbstract`\<`TLabel`, `TProps`, `StepIdType`\>

Defined in: [src/narration/classes/LabelAbstract.ts:12](https://github.com/DRincs-Productions/pixi-vn/blob/f55707110b4a4bd56fb1c8547285a9aea26fda31/src/narration/classes/LabelAbstract.ts#L12)

#### Parameters

##### id

`string`

is the id of the label

##### props?

[`LabelProps`](../interfaces/LabelProps.md)\<`TLabel`, `StepIdType`\>

is the properties of the label

#### Returns

`LabelAbstract`\<`TLabel`, `TProps`, `StepIdType`\>

## Properties

### id

> `readonly` **id**: `string`

Defined in: [src/narration/classes/LabelAbstract.ts:22](https://github.com/DRincs-Productions/pixi-vn/blob/f55707110b4a4bd56fb1c8547285a9aea26fda31/src/narration/classes/LabelAbstract.ts#L22)

Get the id of the label. This variable is used in the system to get the label by id, [RegisteredLabels.get](../namespaces/RegisteredLabels/functions/get.md)

## Accessors

### onLoadingLabel

#### Get Signature

> **get** **onLoadingLabel**(): ((`stepId`, `label`) => `void` \| `Promise`\<`void`\>) \| `undefined`

Defined in: [src/narration/classes/LabelAbstract.ts:60](https://github.com/DRincs-Productions/pixi-vn/blob/f55707110b4a4bd56fb1c8547285a9aea26fda31/src/narration/classes/LabelAbstract.ts#L60)

Is a function that will be executed in [onStepStart](../interfaces/LabelProps.md#onstepstart) if the id of the step is 0
and when the user laods a save file.
When you load a save file, will be executed all onLoadingLabel functions of the [narration.openedLabels](../interfaces/NarrationManagerInterface.md#openedlabels).
It is useful for example to make sure all images used have been cached

##### Example

```ts title="content/labels/start.label.ts"
newLabel("start", [], {
    onLoadingLabel: async (stepId, label) => {
        await Assets.load('path/to/image1.png')
        await Assets.load('path/to/image2.png')
    }
})
```

##### Returns

((`stepId`, `label`) => `void` \| `Promise`\<`void`\>) \| `undefined`

Is a function that will be executed in [onStepStart](../interfaces/LabelProps.md#onstepstart) if the id of the step is 0
and when the user laods a save file.
When you load a save file, will be executed all onLoadingLabel functions of the [narration.openedLabels](../interfaces/NarrationManagerInterface.md#openedlabels).
It is useful for example to make sure all images used have been cached

#### Example

```ts title="content/labels/start.label.ts"
newLabel("start", [], {
    onLoadingLabel: async (stepId, label) => {
        await Assets.load('path/to/image1.png')
        await Assets.load('path/to/image2.png')
    }
})
```

#### Implementation of

[`LabelProps`](../interfaces/LabelProps.md).[`onLoadingLabel`](../interfaces/LabelProps.md#onloadinglabel)

***

### onStepEnd

#### Get Signature

> **get** **onStepEnd**(): ((`stepId`, `label`) => `void` \| `Promise`\<`void`\>) \| `undefined`

Defined in: [src/narration/classes/LabelAbstract.ts:67](https://github.com/DRincs-Productions/pixi-vn/blob/f55707110b4a4bd56fb1c8547285a9aea26fda31/src/narration/classes/LabelAbstract.ts#L67)

A function executed after each `step`. See more <DynamicLink href="/start/labels-advanced#onstepend">here</DynamicLink>.

##### Example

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

##### Returns

((`stepId`, `label`) => `void` \| `Promise`\<`void`\>) \| `undefined`

A function executed after each `step`. See more <DynamicLink href="/start/labels-advanced#onstepend">here</DynamicLink>.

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

#### Implementation of

[`LabelProps`](../interfaces/LabelProps.md).[`onStepEnd`](../interfaces/LabelProps.md#onstepend)

***

### onStepStart

#### Get Signature

> **get** **onStepStart**(): ((`stepId`, `label`) => `void` \| `Promise`\<`void`\>) \| `undefined`

Defined in: [src/narration/classes/LabelAbstract.ts:44](https://github.com/DRincs-Productions/pixi-vn/blob/f55707110b4a4bd56fb1c8547285a9aea26fda31/src/narration/classes/LabelAbstract.ts#L44)

A function executed before each `step`.

##### Example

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

##### Returns

((`stepId`, `label`) => `void` \| `Promise`\<`void`\>) \| `undefined`

A function executed before each `step`.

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

#### Implementation of

[`LabelProps`](../interfaces/LabelProps.md).[`onStepStart`](../interfaces/LabelProps.md#onstepstart)

***

### stepCount

#### Get Signature

> **get** `abstract` **stepCount**(): `number`

Defined in: [src/narration/classes/LabelAbstract.ts:28](https://github.com/DRincs-Productions/pixi-vn/blob/f55707110b4a4bd56fb1c8547285a9aea26fda31/src/narration/classes/LabelAbstract.ts#L28)

Get the number of steps in the label. This variable is used in the system to get the number of steps in the label.

##### Returns

`number`

The number of steps in the label

## Methods

### getStepById()

> `abstract` **getStepById**(`stepId`): [`StepLabelType`](../type-aliases/StepLabelType.md)\<`TProps`\> \| `undefined`

Defined in: [src/narration/classes/LabelAbstract.ts:41](https://github.com/DRincs-Productions/pixi-vn/blob/f55707110b4a4bd56fb1c8547285a9aea26fda31/src/narration/classes/LabelAbstract.ts#L41)

Get the step by id

#### Parameters

##### stepId

`StepIdType`

Id of the step

#### Returns

[`StepLabelType`](../type-aliases/StepLabelType.md)\<`TProps`\> \| `undefined`

The step or undefined if it does not exist

***

### getStepSha()

> `abstract` **getStepSha**(`stepId`): `string` \| `undefined`

Defined in: [src/narration/classes/LabelAbstract.ts:34](https://github.com/DRincs-Productions/pixi-vn/blob/f55707110b4a4bd56fb1c8547285a9aea26fda31/src/narration/classes/LabelAbstract.ts#L34)

Get the sha of the step

#### Parameters

##### stepId

`StepIdType`

#### Returns

`string` \| `undefined`
