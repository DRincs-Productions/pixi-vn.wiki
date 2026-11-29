[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / HistoryStep

# Interface: HistoryStep

Defined in: [src/narration/interfaces/HistoryStep.ts:20](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/narration/interfaces/HistoryStep.ts#L20)

## Properties

### alreadyMadeChoices?

> `optional` **alreadyMadeChoices?**: `number`[]

Defined in: [src/narration/interfaces/HistoryStep.ts:52](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/narration/interfaces/HistoryStep.ts#L52)

List of choices already made by the player

***

### choiceIndexMade?

> `optional` **choiceIndexMade?**: `number`

Defined in: [src/narration/interfaces/HistoryStep.ts:65](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/narration/interfaces/HistoryStep.ts#L65)

The choice made by the player

***

### choices?

> `optional` **choices?**: [`StoredChoiceInterface`](../type-aliases/StoredChoiceInterface.md)[]

Defined in: [src/narration/interfaces/HistoryStep.ts:48](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/narration/interfaces/HistoryStep.ts#L48)

List of choices asked of the player

***

### currentLabel?

> `optional` **currentLabel?**: `string`

Defined in: [src/narration/interfaces/HistoryStep.ts:28](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/narration/interfaces/HistoryStep.ts#L28)

The label id of the current step.

***

### dialogue?

> `optional` **dialogue?**: `StoredDialogue`

Defined in: [src/narration/interfaces/HistoryStep.ts:44](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/narration/interfaces/HistoryStep.ts#L44)

Dialogue to be shown in the game

***

### diff?

> `optional` **diff?**: `Difference`[]

Defined in: [src/narration/interfaces/HistoryStep.ts:24](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/narration/interfaces/HistoryStep.ts#L24)

The difference between the previous step and the current step.

***

### index

> **index**: `number`

Defined in: [src/narration/interfaces/HistoryStep.ts:36](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/narration/interfaces/HistoryStep.ts#L36)

Equivalent to the narration.stepCounter

***

### inputValue?

> `optional` **inputValue?**: [`StorageElementType`](../type-aliases/StorageElementType.md)

Defined in: [src/narration/interfaces/HistoryStep.ts:56](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/narration/interfaces/HistoryStep.ts#L56)

The input value of the player

***

### isGlued?

> `optional` **isGlued?**: `boolean`

Defined in: [src/narration/interfaces/HistoryStep.ts:69](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/narration/interfaces/HistoryStep.ts#L69)

If true, the current dialogue will be glued to the previous one.

***

### isRequiredInput?

> `optional` **isRequiredInput?**: `boolean`

Defined in: [src/narration/interfaces/HistoryStep.ts:61](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/narration/interfaces/HistoryStep.ts#L61)

Whether this step requested an input from the player (regardless of whether a
default value was provided, unlike [inputValue](#inputvalue) which is only set when one is).

***

### labelStepIndex

> **labelStepIndex**: `number` \| `null`

Defined in: [src/narration/interfaces/HistoryStep.ts:40](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/narration/interfaces/HistoryStep.ts#L40)

The data of the step of the label.

***

### openedLabels?

> `optional` **openedLabels?**: [`OpenedLabel`](OpenedLabel.md)[]

Defined in: [src/narration/interfaces/HistoryStep.ts:73](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/narration/interfaces/HistoryStep.ts#L73)

Opened Labels in the current step.

***

### stepSha1

> **stepSha1**: `string`

Defined in: [src/narration/interfaces/HistoryStep.ts:32](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/narration/interfaces/HistoryStep.ts#L32)

The sha1 of the step function.
