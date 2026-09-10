[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / NarrationManagerStatic

# Class: NarrationManagerStatic

Defined in: [src/narration/NarrationManagerStatic.ts:27](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/narration/NarrationManagerStatic.ts#L27)

## Properties

### \_stepCounter

> `static` **\_stepCounter**: `number` = `0`

Defined in: [src/narration/NarrationManagerStatic.ts:202](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/narration/NarrationManagerStatic.ts#L202)

***

### choiceMadeTemp

> `static` **choiceMadeTemp**: `number` \| `undefined` = `undefined`

Defined in: [src/narration/NarrationManagerStatic.ts:29](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/narration/NarrationManagerStatic.ts#L29)

***

### lastHistoryStep

> `static` **lastHistoryStep**: `Omit`\<[`HistoryStep`](../interfaces/HistoryStep.md), `"diff"`\> \| `null` = `null`

Defined in: [src/narration/NarrationManagerStatic.ts:30](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/narration/NarrationManagerStatic.ts#L30)

***

### onLabelClosing?

> `static` `optional` **onLabelClosing?**: (`labelId`, `props`, `defaultClose`) => [`StepLabelResultType`](../type-aliases/StepLabelResultType.md) \| `Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

Defined in: [src/narration/NarrationManagerStatic.ts:396](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/narration/NarrationManagerStatic.ts#L396)

Is a function that will be executed every time the current label is about to close because it
naturally ran out of steps - either control is returning to the label that called it, or, if
there's no parent label left on the stack, the game is about to end (see [Game.onEnd](../namespaces/Game/functions/onEnd.md)).

By default (when this is not set), the label is closed immediately, exactly like before this
hook existed. If you set it, you take control: call `defaultClose()` yourself whenever you want
the label to actually close (right away, or later, e.g. from a subsequent `next()`-like action in
your template). Until `defaultClose()` is called, the label stays open: it is not popped off the
opened labels stack, narration does not continue into the parent label, and the game does not end
even if this was the last label - this is what lets an app show the final paragraph of a story
before actually ending it, instead of both happening within the same `continue()` call.

This does not fire for a `jump` or a choice's `closeCurrentLabel` option - those close the
current label explicitly as part of starting a new one, so [onLabelStarting](#onlabelstarting) already
covers deferring them.

#### Parameters

##### labelId

`string`

##### props

`StepLabelProps`

##### defaultClose

() => `Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

#### Returns

[`StepLabelResultType`](../type-aliases/StepLabelResultType.md) \| `Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

***

### onLabelStarting?

> `static` `optional` **onLabelStarting?**: (`labelId`, `props`, `options`, `defaultStart`) => [`StepLabelResultType`](../type-aliases/StepLabelResultType.md) \| `Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

Defined in: [src/narration/NarrationManagerStatic.ts:369](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/narration/NarrationManagerStatic.ts#L369)

Is a function that will be executed every time a label is about to be started, either via
`call` or `jump` (this includes labels started through a choice of type `"call"` or `"jump"`).

By default (when this is not set), the label is started immediately, exactly like before this
hook existed. If you set it, you take control: call `defaultStart()` yourself whenever you want
the label to actually run (right away, or later, e.g. from a subsequent `next()`-like action in
your template). Until `defaultStart()` is called, nothing about the label happens: it is not
added to the history and no step of it runs.

#### Parameters

##### labelId

`string`

##### props

`StepLabelProps`

##### options

###### choiceMade?

`number`

###### closeCurrentLabel?

`boolean`

###### type

`string`

##### defaultStart

() => `Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

#### Returns

[`StepLabelResultType`](../type-aliases/StepLabelResultType.md) \| `Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

***

### onLoadingLabel?

> `static` `optional` **onLoadingLabel?**: (`stepId`, `label`) => `void` \| `Promise`\<`void`\>

Defined in: [src/narration/NarrationManagerStatic.ts:357](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/narration/NarrationManagerStatic.ts#L357)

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

Defined in: [src/narration/NarrationManagerStatic.ts:358](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/narration/NarrationManagerStatic.ts#L358)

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

Defined in: [src/narration/NarrationManagerStatic.ts:223](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/narration/NarrationManagerStatic.ts#L223)

##### Returns

[`Label`](Label.md)\<\{ \}\> \| `undefined`

***

### allChoicesMade

#### Get Signature

> **get** `static` **allChoicesMade**(): `ChoicesMadeType`[]

Defined in: [src/narration/NarrationManagerStatic.ts:187](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/narration/NarrationManagerStatic.ts#L187)

is a list of all choices made by the player during the progression of the steps.

##### Returns

`ChoicesMadeType`[]

#### Set Signature

> **set** `static` **allChoicesMade**(`value`): `void`

Defined in: [src/narration/NarrationManagerStatic.ts:195](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/narration/NarrationManagerStatic.ts#L195)

##### Parameters

###### value

`ChoicesMadeType`[]

##### Returns

`void`

***

### allOpenedLabels

#### Get Signature

> **get** `static` **allOpenedLabels**(): `AllOpenedLabelsType`

Defined in: [src/narration/NarrationManagerStatic.ts:35](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/narration/NarrationManagerStatic.ts#L35)

is a list of all labels that have been opened during the progression of the steps.
the key is the label id and the biggest step opened.

##### Returns

`AllOpenedLabelsType`

#### Set Signature

> **set** `static` **allOpenedLabels**(`value`): `void`

Defined in: [src/narration/NarrationManagerStatic.ts:43](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/narration/NarrationManagerStatic.ts#L43)

##### Parameters

###### value

`AllOpenedLabelsType`

##### Returns

`void`

***

### currentLabelId

#### Get Signature

> **get** `static` **currentLabelId**(): `string` \| `undefined`

Defined in: [src/narration/NarrationManagerStatic.ts:232](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/narration/NarrationManagerStatic.ts#L232)

currentLabelId is the current label id that occurred during the progression of the steps.

##### Returns

`string` \| `undefined`

***

### currentLabelStepIndex

#### Get Signature

> **get** `static` **currentLabelStepIndex**(): `number` \| `null`

Defined in: [src/narration/NarrationManagerStatic.ts:242](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/narration/NarrationManagerStatic.ts#L242)

##### Returns

`number` \| `null`

***

### onStepStart

#### Get Signature

> **get** `static` **onStepStart**(): ((`stepId`, `label`) => `Promise`\<`void`[]\>) \| `undefined`

Defined in: [src/narration/NarrationManagerStatic.ts:343](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/narration/NarrationManagerStatic.ts#L343)

##### Returns

((`stepId`, `label`) => `Promise`\<`void`[]\>) \| `undefined`

#### Set Signature

> **set** `static` **onStepStart**(`value`): `void`

Defined in: [src/narration/NarrationManagerStatic.ts:337](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/narration/NarrationManagerStatic.ts#L337)

##### Parameters

###### value

(`stepId`, `label`) => `void` \| `Promise`\<`void`\>

##### Returns

`void`

***

### openedLabels

#### Get Signature

> **get** `static` **openedLabels**(): [`OpenedLabel`](../interfaces/OpenedLabel.md)[]

Defined in: [src/narration/NarrationManagerStatic.ts:210](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/narration/NarrationManagerStatic.ts#L210)

##### Returns

[`OpenedLabel`](../interfaces/OpenedLabel.md)[]

#### Set Signature

> **set** `static` **openedLabels**(`value`): `void`

Defined in: [src/narration/NarrationManagerStatic.ts:213](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/narration/NarrationManagerStatic.ts#L213)

##### Parameters

###### value

[`OpenedLabel`](../interfaces/OpenedLabel.md)[]

##### Returns

`void`

***

### originalOpenedLabels

#### Get Signature

> **get** `static` **originalOpenedLabels**(): [`OpenedLabel`](../interfaces/OpenedLabel.md)[]

Defined in: [src/narration/NarrationManagerStatic.ts:217](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/narration/NarrationManagerStatic.ts#L217)

##### Returns

[`OpenedLabel`](../interfaces/OpenedLabel.md)[]

#### Set Signature

> **set** `static` **originalOpenedLabels**(`value`): `void`

Defined in: [src/narration/NarrationManagerStatic.ts:220](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/narration/NarrationManagerStatic.ts#L220)

##### Parameters

###### value

[`OpenedLabel`](../interfaces/OpenedLabel.md)[]

##### Returns

`void`

## Methods

### addChoicesMade()

> `static` **addChoicesMade**(`label`, `stepIndex`, `stepSha`, `choiceMade`): `void`

Defined in: [src/narration/NarrationManagerStatic.ts:269](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/narration/NarrationManagerStatic.ts#L269)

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

Defined in: [src/narration/NarrationManagerStatic.ts:260](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/narration/NarrationManagerStatic.ts#L260)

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

Defined in: [src/narration/NarrationManagerStatic.ts:110](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/narration/NarrationManagerStatic.ts#L110)

#### Parameters

##### nestedId?

`string` = `""`

#### Returns

`number`

***

### getCurrentStepTimesCounterData()

> `static` **getCurrentStepTimesCounterData**(`nestedId?`): `CurrentStepTimesCounterMemotyData` \| `null`

Defined in: [src/narration/NarrationManagerStatic.ts:50](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/narration/NarrationManagerStatic.ts#L50)

#### Parameters

##### nestedId?

`string` = `""`

#### Returns

`CurrentStepTimesCounterMemotyData` \| `null`

***

### getRandomNumber()

> `static` **getRandomNumber**(`min`, `max`, `options?`): `number` \| `undefined`

Defined in: [src/narration/NarrationManagerStatic.ts:126](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/narration/NarrationManagerStatic.ts#L126)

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

Defined in: [src/narration/NarrationManagerStatic.ts:319](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/narration/NarrationManagerStatic.ts#L319)

Increase the current step index of the current label.

#### Returns

`void`

***

### increaseStepCounter()

> `static` **increaseStepCounter**(): `void`

Defined in: [src/narration/NarrationManagerStatic.ts:206](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/narration/NarrationManagerStatic.ts#L206)

Increase the last step index that occurred during the progression of the steps.

#### Returns

`void`

***

### pushNewLabel()

> `static` **pushNewLabel**(`label`): `void`

Defined in: [src/narration/NarrationManagerStatic.ts:301](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/narration/NarrationManagerStatic.ts#L301)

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

Defined in: [src/narration/NarrationManagerStatic.ts:161](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/narration/NarrationManagerStatic.ts#L161)

#### Parameters

##### nestedId?

`string` = `""`

#### Returns

`void`
