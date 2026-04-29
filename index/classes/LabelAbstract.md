[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [index](../README.md) / LabelAbstract

# Abstract Class: LabelAbstract\<TLabel, TProps, StepIdType\>

Defined in: [src/narration/classes/LabelAbstract.ts:6](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/classes/LabelAbstract.ts#L6)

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

Defined in: [src/narration/classes/LabelAbstract.ts:13](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/classes/LabelAbstract.ts#L13)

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

Defined in: [src/narration/classes/LabelAbstract.ts:23](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/classes/LabelAbstract.ts#L23)

Get the id of the label. This variable is used in the system to get the label by id, [RegisteredLabels.get](../namespaces/RegisteredLabels/functions/get.md)

## Accessors

### onLoadingLabel

#### Get Signature

> **get** **onLoadingLabel**(): ((`stepId`, `label`) => `void` \| `Promise`\<`void`\>) \| `undefined`

Defined in: [src/narration/classes/LabelAbstract.ts:61](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/classes/LabelAbstract.ts#L61)

Is a function that will be executed in [Label.onStepStart](Label.md#onstepstart) if the id of the step is 0
and when the user laods a save file.
When you load a save file, will be executed all onLoadingLabel functions of the [narration.openedLabels](../interfaces/NarrationManagerInterface.md#openedlabels).
It is useful for example to make sure all images used have been cached

##### Example

```typescript
newLabel("id", [], {
    onLoadingLabel: async (stepId, label) => {
        await Assets.load('path/to/image1.png')
        await Assets.load('path/to/image2.png')
    }
})
```

##### Returns

((`stepId`, `label`) => `void` \| `Promise`\<`void`\>) \| `undefined`

Is a function that will be executed in [Label.onStepStart](Label.md#onstepstart) if the id of the step is 0
and when the user laods a save file.
When you load a save file, will be executed all onLoadingLabel functions of the [narration.openedLabels](../interfaces/NarrationManagerInterface.md#openedlabels).
It is useful for example to make sure all images used have been cached

#### Example

```typescript
newLabel("id", [], {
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

Defined in: [src/narration/classes/LabelAbstract.ts:68](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/classes/LabelAbstract.ts#L68)

Is a function that will be executed when the step ends.

##### Returns

((`stepId`, `label`) => `void` \| `Promise`\<`void`\>) \| `undefined`

Is a function that will be executed when the step ends.

#### Implementation of

[`LabelProps`](../interfaces/LabelProps.md).[`onStepEnd`](../interfaces/LabelProps.md#onstepend)

***

### onStepStart

#### Get Signature

> **get** **onStepStart**(): ((`stepId`, `label`) => `void` \| `Promise`\<`void`\>) \| `undefined`

Defined in: [src/narration/classes/LabelAbstract.ts:45](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/classes/LabelAbstract.ts#L45)

Is a function that will be executed before any step is executed.

##### Returns

((`stepId`, `label`) => `void` \| `Promise`\<`void`\>) \| `undefined`

Is a function that will be executed before any step is executed.

#### Implementation of

[`LabelProps`](../interfaces/LabelProps.md).[`onStepStart`](../interfaces/LabelProps.md#onstepstart)

***

### stepCount

#### Get Signature

> **get** `abstract` **stepCount**(): `number`

Defined in: [src/narration/classes/LabelAbstract.ts:29](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/classes/LabelAbstract.ts#L29)

Get the number of steps in the label. This variable is used in the system to get the number of steps in the label.

##### Returns

`number`

The number of steps in the label

## Methods

### getStepById()

> `abstract` **getStepById**(`stepId`): [`StepLabelType`](../type-aliases/StepLabelType.md)\<`TProps`\> \| `undefined`

Defined in: [src/narration/classes/LabelAbstract.ts:42](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/classes/LabelAbstract.ts#L42)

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

Defined in: [src/narration/classes/LabelAbstract.ts:35](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/classes/LabelAbstract.ts#L35)

Get the sha of the step

#### Parameters

##### stepId

`StepIdType`

#### Returns

`string` \| `undefined`
