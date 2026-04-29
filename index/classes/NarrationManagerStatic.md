[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [index](../README.md) / NarrationManagerStatic

# Class: NarrationManagerStatic

Defined in: [src/narration/NarrationManagerStatic.ts:26](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/NarrationManagerStatic.ts#L26)

## Properties

### \_stepCounter

> `static` **\_stepCounter**: `number` = `0`

Defined in: [src/narration/NarrationManagerStatic.ts:201](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/NarrationManagerStatic.ts#L201)

***

### choiceMadeTemp

> `static` **choiceMadeTemp**: `number` \| `undefined` = `undefined`

Defined in: [src/narration/NarrationManagerStatic.ts:28](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/NarrationManagerStatic.ts#L28)

***

### lastHistoryStep

> `static` **lastHistoryStep**: `Omit`\<[`HistoryStep`](../interfaces/HistoryStep.md), `"diff"`\> \| `null` = `null`

Defined in: [src/narration/NarrationManagerStatic.ts:29](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/NarrationManagerStatic.ts#L29)

***

### onLoadingLabel?

> `static` `optional` **onLoadingLabel?**: (`stepId`, `label`) => `void` \| `Promise`\<`void`\>

Defined in: [src/narration/NarrationManagerStatic.ts:356](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/NarrationManagerStatic.ts#L356)

#### Parameters

##### stepId

`number`

##### label

[`LabelAbstract`](LabelAbstract.md)\<`any`\>

#### Returns

`void` \| `Promise`\<`void`\>

***

### onStepEnd?

> `static` `optional` **onStepEnd?**: (`stepId`, `label`) => `void` \| `Promise`\<`void`\>

Defined in: [src/narration/NarrationManagerStatic.ts:357](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/NarrationManagerStatic.ts#L357)

#### Parameters

##### stepId

`number`

##### label

[`LabelAbstract`](LabelAbstract.md)\<`any`\>

#### Returns

`void` \| `Promise`\<`void`\>

## Accessors

### \_currentLabel

#### Get Signature

> **get** `static` **\_currentLabel**(): [`Label`](Label.md)\<\{ \}\> \| `undefined`

Defined in: [src/narration/NarrationManagerStatic.ts:222](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/NarrationManagerStatic.ts#L222)

##### Returns

[`Label`](Label.md)\<\{ \}\> \| `undefined`

***

### allChoicesMade

#### Get Signature

> **get** `static` **allChoicesMade**(): `ChoicesMadeType`[]

Defined in: [src/narration/NarrationManagerStatic.ts:186](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/NarrationManagerStatic.ts#L186)

is a list of all choices made by the player during the progression of the steps.

##### Returns

`ChoicesMadeType`[]

#### Set Signature

> **set** `static` **allChoicesMade**(`value`): `void`

Defined in: [src/narration/NarrationManagerStatic.ts:194](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/NarrationManagerStatic.ts#L194)

##### Parameters

###### value

`ChoicesMadeType`[]

##### Returns

`void`

***

### allOpenedLabels

#### Get Signature

> **get** `static` **allOpenedLabels**(): `AllOpenedLabelsType`

Defined in: [src/narration/NarrationManagerStatic.ts:34](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/NarrationManagerStatic.ts#L34)

is a list of all labels that have been opened during the progression of the steps.
the key is the label id and the biggest step opened.

##### Returns

`AllOpenedLabelsType`

#### Set Signature

> **set** `static` **allOpenedLabels**(`value`): `void`

Defined in: [src/narration/NarrationManagerStatic.ts:42](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/NarrationManagerStatic.ts#L42)

##### Parameters

###### value

`AllOpenedLabelsType`

##### Returns

`void`

***

### currentLabelId

#### Get Signature

> **get** `static` **currentLabelId**(): `string` \| `undefined`

Defined in: [src/narration/NarrationManagerStatic.ts:231](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/NarrationManagerStatic.ts#L231)

currentLabelId is the current label id that occurred during the progression of the steps.

##### Returns

`string` \| `undefined`

***

### currentLabelStepIndex

#### Get Signature

> **get** `static` **currentLabelStepIndex**(): `number` \| `null`

Defined in: [src/narration/NarrationManagerStatic.ts:241](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/NarrationManagerStatic.ts#L241)

##### Returns

`number` \| `null`

***

### onStepStart

#### Get Signature

> **get** `static` **onStepStart**(): ((`stepId`, `label`) => `Promise`\<`void`[]\>) \| `undefined`

Defined in: [src/narration/NarrationManagerStatic.ts:342](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/NarrationManagerStatic.ts#L342)

##### Returns

((`stepId`, `label`) => `Promise`\<`void`[]\>) \| `undefined`

#### Set Signature

> **set** `static` **onStepStart**(`value`): `void`

Defined in: [src/narration/NarrationManagerStatic.ts:336](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/NarrationManagerStatic.ts#L336)

##### Parameters

###### value

(`stepId`, `label`) => `void` \| `Promise`\<`void`\>

##### Returns

`void`

***

### openedLabels

#### Get Signature

> **get** `static` **openedLabels**(): [`OpenedLabel`](../interfaces/OpenedLabel.md)[]

Defined in: [src/narration/NarrationManagerStatic.ts:209](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/NarrationManagerStatic.ts#L209)

##### Returns

[`OpenedLabel`](../interfaces/OpenedLabel.md)[]

#### Set Signature

> **set** `static` **openedLabels**(`value`): `void`

Defined in: [src/narration/NarrationManagerStatic.ts:212](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/NarrationManagerStatic.ts#L212)

##### Parameters

###### value

[`OpenedLabel`](../interfaces/OpenedLabel.md)[]

##### Returns

`void`

***

### originalOpenedLabels

#### Get Signature

> **get** `static` **originalOpenedLabels**(): [`OpenedLabel`](../interfaces/OpenedLabel.md)[]

Defined in: [src/narration/NarrationManagerStatic.ts:216](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/NarrationManagerStatic.ts#L216)

##### Returns

[`OpenedLabel`](../interfaces/OpenedLabel.md)[]

#### Set Signature

> **set** `static` **originalOpenedLabels**(`value`): `void`

Defined in: [src/narration/NarrationManagerStatic.ts:219](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/NarrationManagerStatic.ts#L219)

##### Parameters

###### value

[`OpenedLabel`](../interfaces/OpenedLabel.md)[]

##### Returns

`void`

## Methods

### addChoicesMade()

> `static` **addChoicesMade**(`label`, `stepIndex`, `stepSha`, `choiceMade`): `void`

Defined in: [src/narration/NarrationManagerStatic.ts:268](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/NarrationManagerStatic.ts#L268)

#### Parameters

##### label

`string`

##### stepIndex

`number`

##### stepSha

`string`

##### choiceMade

`number`

#### Returns

`void`

***

### addLabelHistory()

> `static` **addLabelHistory**(`label`, `stepIndex`): `void`

Defined in: [src/narration/NarrationManagerStatic.ts:259](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/NarrationManagerStatic.ts#L259)

Add a label to the history.

#### Parameters

##### label

`string`

The label to add to the history.

##### stepIndex

`number`

The step index of the label.

#### Returns

`void`

***

### getCurrentStepTimesCounter()

> `static` **getCurrentStepTimesCounter**(`nestedId?`): `number`

Defined in: [src/narration/NarrationManagerStatic.ts:109](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/NarrationManagerStatic.ts#L109)

#### Parameters

##### nestedId?

`string` = `""`

#### Returns

`number`

***

### getCurrentStepTimesCounterData()

> `static` **getCurrentStepTimesCounterData**(`nestedId?`): `CurrentStepTimesCounterMemotyData` \| `null`

Defined in: [src/narration/NarrationManagerStatic.ts:49](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/NarrationManagerStatic.ts#L49)

#### Parameters

##### nestedId?

`string` = `""`

#### Returns

`CurrentStepTimesCounterMemotyData` \| `null`

***

### getRandomNumber()

> `static` **getRandomNumber**(`min`, `max`, `options?`): `number` \| `undefined`

Defined in: [src/narration/NarrationManagerStatic.ts:125](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/NarrationManagerStatic.ts#L125)

#### Parameters

##### min

`number`

##### max

`number`

##### options?

###### nestedId?

`string`

###### onceOnly?

`boolean`

#### Returns

`number` \| `undefined`

***

### increaseCurrentStepIndex()

> `static` **increaseCurrentStepIndex**(): `void`

Defined in: [src/narration/NarrationManagerStatic.ts:318](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/NarrationManagerStatic.ts#L318)

Increase the current step index of the current label.

#### Returns

`void`

***

### increaseStepCounter()

> `static` **increaseStepCounter**(): `void`

Defined in: [src/narration/NarrationManagerStatic.ts:205](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/NarrationManagerStatic.ts#L205)

Increase the last step index that occurred during the progression of the steps.

#### Returns

`void`

***

### pushNewLabel()

> `static` **pushNewLabel**(`label`): `void`

Defined in: [src/narration/NarrationManagerStatic.ts:300](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/NarrationManagerStatic.ts#L300)

Add a label to the history.

#### Parameters

##### label

`string`

The label to add to the history.

#### Returns

`void`

#### Throws

when the label is not found in the registered labels.

***

### resetCurrentStepTimesCounter()

> `static` **resetCurrentStepTimesCounter**(`nestedId?`): `void`

Defined in: [src/narration/NarrationManagerStatic.ts:160](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/NarrationManagerStatic.ts#L160)

#### Parameters

##### nestedId?

`string` = `""`

#### Returns

`void`
