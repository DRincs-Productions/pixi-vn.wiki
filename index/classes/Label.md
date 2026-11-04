[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / Label

# Class: Label\<T\>

Defined in: [src/narration/classes/Label.ts:33](https://github.com/DRincs-Productions/pixi-vn/blob/0076fe81aecc7b42558398e9407df9c016a655a5/src/narration/classes/Label.ts#L33)

Label is a class that contains a list of steps, which will be performed as the game continues.
For Ren'py this is the equivalent of a label.

## Example

```ts
const START_LABEL_ID = "StartLabel"

export const startLabel = newLabel(START_LABEL_ID,
    [
        (props) => {
            canvas.clear()
            narration.dialogue = { character: liam, text: "Which test do you want to perform?" }
            narration.choices = [
                newChoiceOption("Events Test", eventsTestLabel),
                newChoiceOption("Show Image Test", showImageTest),
            ]
        },
        (props) => narration.jump(START_LABEL_ID, props),
    ]
)

narration.call(StartLabel)
```

## Extends

- [`LabelAbstract`](LabelAbstract.md)\<`Label`\<`T`\>, `T`\>

## Type Parameters

### T

`T` *extends* `object` = \{ \}

## Constructors

### Constructor

> **new Label**\<`T`\>(`id`, `steps`, `props?`): `Label`\<`T`\>

Defined in: [src/narration/classes/Label.ts:45](https://github.com/DRincs-Productions/pixi-vn/blob/0076fe81aecc7b42558398e9407df9c016a655a5/src/narration/classes/Label.ts#L45)

#### Parameters

##### id

`string`

is the id of the label

##### steps

[`StepLabelType`](../type-aliases/StepLabelType.md)\<`T`\>[] \| (() => [`StepLabelType`](../type-aliases/StepLabelType.md)\<`T`\>[])

is the list of steps that the label will perform

##### props?

[`LabelProps`](../interfaces/LabelProps.md)\<`Label`\<`T`\>, `number`\>

is the properties of the label

#### Returns

`Label`\<`T`\>

#### Overrides

[`LabelAbstract`](LabelAbstract.md).[`constructor`](LabelAbstract.md#constructor)

## Properties

### id

> `readonly` **id**: `string`

Defined in: [src/narration/classes/LabelAbstract.ts:22](https://github.com/DRincs-Productions/pixi-vn/blob/0076fe81aecc7b42558398e9407df9c016a655a5/src/narration/classes/LabelAbstract.ts#L22)

Get the id of the label. This variable is used in the system to get the label by id, [RegisteredLabels.get](../namespaces/RegisteredLabels/functions/get.md)

#### Inherited from

[`LabelAbstract`](LabelAbstract.md).[`id`](LabelAbstract.md#id)

## Accessors

### onLoadingLabel

#### Get Signature

> **get** **onLoadingLabel**(): ((`stepId`, `label`) => `void` \| `Promise`\<`void`\>) \| `undefined`

Defined in: [src/narration/classes/LabelAbstract.ts:60](https://github.com/DRincs-Productions/pixi-vn/blob/0076fe81aecc7b42558398e9407df9c016a655a5/src/narration/classes/LabelAbstract.ts#L60)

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

#### Inherited from

[`LabelAbstract`](LabelAbstract.md).[`onLoadingLabel`](LabelAbstract.md#onloadinglabel)

***

### onStepEnd

#### Get Signature

> **get** **onStepEnd**(): ((`stepId`, `label`) => `void` \| `Promise`\<`void`\>) \| `undefined`

Defined in: [src/narration/classes/LabelAbstract.ts:67](https://github.com/DRincs-Productions/pixi-vn/blob/0076fe81aecc7b42558398e9407df9c016a655a5/src/narration/classes/LabelAbstract.ts#L67)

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

#### Inherited from

[`LabelAbstract`](LabelAbstract.md).[`onStepEnd`](LabelAbstract.md#onstepend)

***

### onStepStart

#### Get Signature

> **get** **onStepStart**(): ((`stepId`, `label`) => `void` \| `Promise`\<`void`\>) \| `undefined`

Defined in: [src/narration/classes/LabelAbstract.ts:44](https://github.com/DRincs-Productions/pixi-vn/blob/0076fe81aecc7b42558398e9407df9c016a655a5/src/narration/classes/LabelAbstract.ts#L44)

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

#### Inherited from

[`LabelAbstract`](LabelAbstract.md).[`onStepStart`](LabelAbstract.md#onstepstart)

***

### stepCount

#### Get Signature

> **get** **stepCount**(): `number`

Defined in: [src/narration/classes/Label.ts:34](https://github.com/DRincs-Productions/pixi-vn/blob/0076fe81aecc7b42558398e9407df9c016a655a5/src/narration/classes/Label.ts#L34)

Get the number of steps in the label. This variable is used in the system to get the number of steps in the label.

##### Returns

`number`

The number of steps in the label

#### Overrides

[`LabelAbstract`](LabelAbstract.md).[`stepCount`](LabelAbstract.md#stepcount)

***

### steps

#### Get Signature

> **get** **steps**(): [`StepLabelType`](../type-aliases/StepLabelType.md)\<`T`\>[]

Defined in: [src/narration/classes/Label.ts:58](https://github.com/DRincs-Productions/pixi-vn/blob/0076fe81aecc7b42558398e9407df9c016a655a5/src/narration/classes/Label.ts#L58)

Get the steps of the label.

##### Returns

[`StepLabelType`](../type-aliases/StepLabelType.md)\<`T`\>[]

## Methods

### getStepById()

> **getStepById**(`stepId`): [`StepLabelType`](../type-aliases/StepLabelType.md)\<`T`\> \| `undefined`

Defined in: [src/narration/classes/Label.ts:37](https://github.com/DRincs-Productions/pixi-vn/blob/0076fe81aecc7b42558398e9407df9c016a655a5/src/narration/classes/Label.ts#L37)

Get the step by id

#### Parameters

##### stepId

`number`

Id of the step

#### Returns

[`StepLabelType`](../type-aliases/StepLabelType.md)\<`T`\> \| `undefined`

The step or undefined if it does not exist

#### Overrides

[`LabelAbstract`](LabelAbstract.md).[`getStepById`](LabelAbstract.md#getstepbyid)

***

### getStepSha()

> **getStepSha**(`index`): `string`

Defined in: [src/narration/classes/Label.ts:65](https://github.com/DRincs-Productions/pixi-vn/blob/0076fe81aecc7b42558398e9407df9c016a655a5/src/narration/classes/Label.ts#L65)

Get the sha of the step

#### Parameters

##### index

`number`

Index of the step

#### Returns

`string`

#### Overrides

[`LabelAbstract`](LabelAbstract.md).[`getStepSha`](LabelAbstract.md#getstepsha)
