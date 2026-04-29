[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [index](../README.md) / HistoryStep

# Interface: HistoryStep

Defined in: [src/narration/interfaces/HistoryStep.ts:20](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/interfaces/HistoryStep.ts#L20)

## Properties

### alreadyMadeChoices?

> `optional` **alreadyMadeChoices?**: `number`[]

Defined in: [src/narration/interfaces/HistoryStep.ts:52](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/interfaces/HistoryStep.ts#L52)

List of choices already made by the player

***

### choiceIndexMade?

> `optional` **choiceIndexMade?**: `number`

Defined in: [src/narration/interfaces/HistoryStep.ts:60](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/interfaces/HistoryStep.ts#L60)

The choice made by the player

***

### choices?

> `optional` **choices?**: [`StoredChoiceInterface`](../type-aliases/StoredChoiceInterface.md)[]

Defined in: [src/narration/interfaces/HistoryStep.ts:48](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/interfaces/HistoryStep.ts#L48)

List of choices asked of the player

***

### currentLabel?

> `optional` **currentLabel?**: `string`

Defined in: [src/narration/interfaces/HistoryStep.ts:28](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/interfaces/HistoryStep.ts#L28)

The label id of the current step.

***

### dialogue?

> `optional` **dialogue?**: `StoredDialogue`

Defined in: [src/narration/interfaces/HistoryStep.ts:44](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/interfaces/HistoryStep.ts#L44)

Dialogue to be shown in the game

***

### diff?

> `optional` **diff?**: `Difference`[]

Defined in: [src/narration/interfaces/HistoryStep.ts:24](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/interfaces/HistoryStep.ts#L24)

The difference between the previous step and the current step.

***

### index

> **index**: `number`

Defined in: [src/narration/interfaces/HistoryStep.ts:36](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/interfaces/HistoryStep.ts#L36)

Equivalent to the narration.stepCounter

***

### inputValue?

> `optional` **inputValue?**: [`StorageElementType`](../type-aliases/StorageElementType.md)

Defined in: [src/narration/interfaces/HistoryStep.ts:56](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/interfaces/HistoryStep.ts#L56)

The input value of the player

***

### isGlued?

> `optional` **isGlued?**: `boolean`

Defined in: [src/narration/interfaces/HistoryStep.ts:64](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/interfaces/HistoryStep.ts#L64)

If true, the current dialogue will be glued to the previous one.

***

### labelStepIndex

> **labelStepIndex**: `number` \| `null`

Defined in: [src/narration/interfaces/HistoryStep.ts:40](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/interfaces/HistoryStep.ts#L40)

The data of the step of the label.

***

### openedLabels?

> `optional` **openedLabels?**: [`OpenedLabel`](OpenedLabel.md)[]

Defined in: [src/narration/interfaces/HistoryStep.ts:68](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/interfaces/HistoryStep.ts#L68)

Opened Labels in the current step.

***

### stepSha1

> **stepSha1**: `string`

Defined in: [src/narration/interfaces/HistoryStep.ts:32](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/interfaces/HistoryStep.ts#L32)

The sha1 of the step function.
