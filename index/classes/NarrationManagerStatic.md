[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / NarrationManagerStatic

# Class: NarrationManagerStatic

Defined in: [src/narration/NarrationManagerStatic.ts:42](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L42)

## Properties

### \_stepCounter

> `static` **\_stepCounter**: `number` = `0`

Defined in: [src/narration/NarrationManagerStatic.ts:217](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L217)

***

### choiceMadeTemp

> `static` **choiceMadeTemp**: `number` \| `undefined` = `undefined`

Defined in: [src/narration/NarrationManagerStatic.ts:44](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L44)

***

### lastHistoryStep

> `static` **lastHistoryStep**: `Omit`\<[`HistoryStep`](../interfaces/HistoryStep.md), `"diff"`\> \| `null` = `null`

Defined in: [src/narration/NarrationManagerStatic.ts:45](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L45)

***

### onLabelClosing?

> `static` `optional` **onLabelClosing?**: (`labelId`, `props`, `defaultClose`) => [`StepLabelResultType`](../type-aliases/StepLabelResultType.md) \| `Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

Defined in: [src/narration/NarrationManagerStatic.ts:657](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L657)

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

Defined in: [src/narration/NarrationManagerStatic.ts:630](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L630)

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

Defined in: [src/narration/NarrationManagerStatic.ts:618](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L618)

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

Defined in: [src/narration/NarrationManagerStatic.ts:619](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L619)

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

Defined in: [src/narration/NarrationManagerStatic.ts:238](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L238)

##### Returns

[`Label`](Label.md)\<\{ \}\> \| `undefined`

***

### allChoicesMade

#### Get Signature

> **get** `static` **allChoicesMade**(): `ChoicesMadeType`[]

Defined in: [src/narration/NarrationManagerStatic.ts:202](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L202)

is a list of all choices made by the player during the progression of the steps.

##### Returns

`ChoicesMadeType`[]

#### Set Signature

> **set** `static` **allChoicesMade**(`value`): `void`

Defined in: [src/narration/NarrationManagerStatic.ts:210](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L210)

##### Parameters

###### value

`ChoicesMadeType`[]

##### Returns

`void`

***

### allOpenedLabels

#### Get Signature

> **get** `static` **allOpenedLabels**(): `AllOpenedLabelsType`

Defined in: [src/narration/NarrationManagerStatic.ts:50](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L50)

is a list of all labels that have been opened during the progression of the steps.
the key is the label id and the biggest step opened.

##### Returns

`AllOpenedLabelsType`

#### Set Signature

> **set** `static` **allOpenedLabels**(`value`): `void`

Defined in: [src/narration/NarrationManagerStatic.ts:58](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L58)

##### Parameters

###### value

`AllOpenedLabelsType`

##### Returns

`void`

***

### currentLabelId

#### Get Signature

> **get** `static` **currentLabelId**(): `string` \| `undefined`

Defined in: [src/narration/NarrationManagerStatic.ts:247](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L247)

currentLabelId is the current label id that occurred during the progression of the steps.

##### Returns

`string` \| `undefined`

***

### currentLabelStepIndex

#### Get Signature

> **get** `static` **currentLabelStepIndex**(): `number` \| `null`

Defined in: [src/narration/NarrationManagerStatic.ts:257](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L257)

##### Returns

`number` \| `null`

***

### onStepStart

#### Get Signature

> **get** `static` **onStepStart**(): ((`stepId`, `label`) => `Promise`\<`void`[]\>) \| `undefined`

Defined in: [src/narration/NarrationManagerStatic.ts:604](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L604)

##### Returns

((`stepId`, `label`) => `Promise`\<`void`[]\>) \| `undefined`

#### Set Signature

> **set** `static` **onStepStart**(`value`): `void`

Defined in: [src/narration/NarrationManagerStatic.ts:598](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L598)

##### Parameters

###### value

(`stepId`, `label`) => `void` \| `Promise`\<`void`\>

##### Returns

`void`

***

### openedLabels

#### Get Signature

> **get** `static` **openedLabels**(): [`OpenedLabel`](../interfaces/OpenedLabel.md)[]

Defined in: [src/narration/NarrationManagerStatic.ts:225](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L225)

##### Returns

[`OpenedLabel`](../interfaces/OpenedLabel.md)[]

#### Set Signature

> **set** `static` **openedLabels**(`value`): `void`

Defined in: [src/narration/NarrationManagerStatic.ts:228](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L228)

##### Parameters

###### value

[`OpenedLabel`](../interfaces/OpenedLabel.md)[]

##### Returns

`void`

***

### originalOpenedLabels

#### Get Signature

> **get** `static` **originalOpenedLabels**(): [`OpenedLabel`](../interfaces/OpenedLabel.md)[]

Defined in: [src/narration/NarrationManagerStatic.ts:232](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L232)

##### Returns

[`OpenedLabel`](../interfaces/OpenedLabel.md)[]

#### Set Signature

> **set** `static` **originalOpenedLabels**(`value`): `void`

Defined in: [src/narration/NarrationManagerStatic.ts:235](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L235)

##### Parameters

###### value

[`OpenedLabel`](../interfaces/OpenedLabel.md)[]

##### Returns

`void`

## Methods

### addChoicesMade()

> `static` **addChoicesMade**(`label`, `stepIndex`, `stepSha`, `choiceMade`): `void`

Defined in: [src/narration/NarrationManagerStatic.ts:288](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L288)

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

Defined in: [src/narration/NarrationManagerStatic.ts:275](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L275)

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

Defined in: [src/narration/NarrationManagerStatic.ts:125](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L125)

#### Parameters

##### nestedId?

`string` = `""`

#### Returns

`number`

***

### getCurrentStepTimesCounterData()

> `static` **getCurrentStepTimesCounterData**(`nestedId?`): `CurrentStepTimesCounterMemotyData` \| `null`

Defined in: [src/narration/NarrationManagerStatic.ts:65](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L65)

#### Parameters

##### nestedId?

`string` = `""`

#### Returns

`CurrentStepTimesCounterMemotyData` \| `null`

***

### getLabelFingerprint()

> `static` **getLabelFingerprint**(`label`): `string` \| `undefined`

Defined in: [src/narration/NarrationManagerStatic.ts:412](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L412)

Get the fingerprint of the current version of a label: the sha1 of the ordered sha1s of all its
steps. It is computed at most once per label instance.

#### Parameters

##### label

[`LabelAbstract`](LabelAbstract.md)\<`any`\>

#### Returns

`string` \| `undefined`

The fingerprint, or `undefined` if the label has dynamic steps or a step has no
usable sha1.

***

### getRandomNumber()

> `static` **getRandomNumber**(`min`, `max`, `options?`): `number` \| `undefined`

Defined in: [src/narration/NarrationManagerStatic.ts:141](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L141)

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

Defined in: [src/narration/NarrationManagerStatic.ts:437](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L437)

Increase the current step index of the current label.

#### Returns

`void`

***

### increaseStepCounter()

> `static` **increaseStepCounter**(): `void`

Defined in: [src/narration/NarrationManagerStatic.ts:221](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L221)

Increase the last step index that occurred during the progression of the steps.

#### Returns

`void`

***

### isLabelCompleted()

> `static` **isLabelCompleted**(`labelId`): `boolean`

Defined in: [src/narration/NarrationManagerStatic.ts:376](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L376)

Check whether the current version of the given label has already run out of steps.

- A label that ran out of steps in another version (a step was edited, added or removed) is not
  completed until it runs out of steps again.
- If either the recorded or the current version has no usable fingerprint (e.g. a label with
  [LabelAbstract.hasDynamicSteps](LabelAbstract.md#hasdynamicsteps)), the version can't be checked and the label is
  considered completed.
- Without a recorded fingerprint (saves made with older versions), the legacy check based on the
  biggest step reached is used.

#### Parameters

##### labelId

`string`

The id of the label to check.

#### Returns

`boolean`

***

### markLabelCompleted()

> `static` **markLabelCompleted**(`labelId`): `void`

Defined in: [src/narration/NarrationManagerStatic.ts:345](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L345)

Record that the given label ran out of steps, together with the fingerprint of its current
version. Only the natural end of a label counts: closing it explicitly (`closeCurrent`, `jump`,
a choice's `closeCurrentLabel`) does not.

#### Parameters

##### labelId

`string`

The id of the label that ran out of steps.

#### Returns

`void`

***

### pushNewLabel()

> `static` **pushNewLabel**(`label`): `void`

Defined in: [src/narration/NarrationManagerStatic.ts:320](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L320)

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

### repairOpenedLabels()

> `static` **repairOpenedLabels**(`openedLabels`): [`OpenedLabel`](../interfaces/OpenedLabel.md)[]

Defined in: [src/narration/NarrationManagerStatic.ts:532](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L532)

Best-effort repair of an opened-labels stack that [validateOpenedLabels](#validateopenedlabels) rejected,
touching only the narration pointer (used when the history can't rewind to a valid state):
- entries whose label is no longer registered are removed;
- if the top label's current step was changed or removed, its index is moved back by one, so
  that the next `continue()` runs the step now at that position;
- a parent whose step was changed keeps its index, so narration resumes after it once the
  labels above it close.

#### Parameters

##### openedLabels

[`OpenedLabel`](../interfaces/OpenedLabel.md)[]

#### Returns

[`OpenedLabel`](../interfaces/OpenedLabel.md)[]

The repaired stack; empty when nothing usable is left.

***

### resetCurrentStepTimesCounter()

> `static` **resetCurrentStepTimesCounter**(`nestedId?`): `void`

Defined in: [src/narration/NarrationManagerStatic.ts:176](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L176)

#### Parameters

##### nestedId?

`string` = `""`

#### Returns

`void`

***

### setCurrentStepSha()

> `static` **setCurrentStepSha**(`stepSha`): `void`

Defined in: [src/narration/NarrationManagerStatic.ts:455](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L455)

Record the sha1 of the step the current label is about to run.

#### Parameters

##### stepSha

`string`

The sha1 of the step at the current label's `currentStepIndex`.

#### Returns

`void`

***

### validateOpenedLabels()

> `static` **validateOpenedLabels**(`openedLabels`): [`OpenedLabelsValidation`](../interfaces/OpenedLabelsValidation.md)

Defined in: [src/narration/NarrationManagerStatic.ts:482](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/NarrationManagerStatic.ts#L482)

Check an opened-labels stack (usually from a save) against the labels currently registered,
to detect labels that were edited, renamed or deleted after the stack was recorded.

For every entry of the stack:
- if its label is no longer registered, the stack is invalid from that entry onward;
- if the sha1 of the step at `currentStepIndex` still matches the recorded one, it is kept;
- if the same step is found at another index (steps were added or removed before it),
  `currentStepIndex` is relocated there (the closest match to the old index wins);
- otherwise (the step was changed or removed) the stack is invalid from that entry onward.

An entry with no usable recorded sha1 (saves made with older versions, a label closing, or a
label that doesn't provide step sha1s) is accepted as-is.

#### Parameters

##### openedLabels

[`OpenedLabel`](../interfaces/OpenedLabel.md)[]

The stack to check. It is not modified.

#### Returns

[`OpenedLabelsValidation`](../interfaces/OpenedLabelsValidation.md)

The status and the stack to use: relocated when needed, the given one unchanged when
invalid.
