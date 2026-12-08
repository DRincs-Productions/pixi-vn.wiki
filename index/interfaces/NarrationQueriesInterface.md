[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / NarrationQueriesInterface

# Interface: NarrationQueriesInterface

Defined in: [src/narration/interfaces/NarrationQueriesInterface.ts:4](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/narration/interfaces/NarrationQueriesInterface.ts#L4)

## Properties

### alreadyCurrentStepMadeChoices

> `readonly` **alreadyCurrentStepMadeChoices**: `number`[] \| `undefined`

Defined in: [src/narration/interfaces/NarrationQueriesInterface.ts:29](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/narration/interfaces/NarrationQueriesInterface.ts#L29)

Get the choices already made in the current step. **Attention**: if the choice step index is edited or the code of choice step is edited, the result will be wrong.

#### Returns

The choices already made in the current step. If there are no choices, it will return undefined.

***

### isCurrentLabelAlreadyCompleted

> `readonly` **isCurrentLabelAlreadyCompleted**: `boolean`

Defined in: [src/narration/interfaces/NarrationQueriesInterface.ts:24](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/narration/interfaces/NarrationQueriesInterface.ts#L24)

Check if the current label is already completed. Shortcut for
[isLabelAlreadyCompleted](#islabelalreadycompleted) applied to the current label ([NarrationManagerInterface.labels](NarrationManagerInterface.md#labels).current).

#### Since

1.9.11

#### Returns

True if there is a current label and it is already completed, false otherwise.

***

### isCurrentStepAlreadyOpened

> `readonly` **isCurrentStepAlreadyOpened**: `boolean`

Defined in: [src/narration/interfaces/NarrationQueriesInterface.ts:34](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/narration/interfaces/NarrationQueriesInterface.ts#L34)

Check if the current step is already completed.

#### Returns

True if the current step is already completed.

## Methods

### isLabelAlreadyCompleted()

> **isLabelAlreadyCompleted**(`label`): `boolean`

Defined in: [src/narration/interfaces/NarrationQueriesInterface.ts:17](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/narration/interfaces/NarrationQueriesInterface.ts#L17)

Check if the label is already completed, that is if its current version has already run out of
steps. Closing a label explicitly (`labels.closeCurrent`, `jump`, a choice's
`closeCurrentLabel`) does not complete it.

If the label was edited (one of its steps was changed, added or removed) after it completed, it
is not completed until it runs out of steps again. This check is skipped for labels with
dynamic steps ([LabelAbstract.hasDynamicSteps](../classes/LabelAbstract.md#hasdynamicsteps)) and when a step sha is not available.
Saves made with older versions, which don't record completions, keep the previous behavior.

#### Parameters

##### label

`string` \| [`LabelAbstract`](../classes/LabelAbstract.md)\<`any`, \{ \}, `number`\>

The label to check.

#### Returns

`boolean`

True if the label is already completed.

***

### timesChoiceMade()

> **timesChoiceMade**(`index`): `number`

Defined in: [src/narration/interfaces/NarrationQueriesInterface.ts:46](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/narration/interfaces/NarrationQueriesInterface.ts#L46)

Get times a choice has been made in the current step.

#### Parameters

##### index

`number`

The index of the choice.

#### Returns

`number`

The number of times the choice has been made.

***

### timesLabelOpened()

> **timesLabelOpened**(`label`): `number`

Defined in: [src/narration/interfaces/NarrationQueriesInterface.ts:40](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/narration/interfaces/NarrationQueriesInterface.ts#L40)

Get times a label has been opened.

#### Parameters

##### label

`string`

The label to check.

#### Returns

`number`

times a label has been opened.
