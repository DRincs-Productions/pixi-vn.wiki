[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / NarrationQueriesInterface

# Interface: NarrationQueriesInterface

Defined in: [src/narration/interfaces/NarrationQueriesInterface.ts:4](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/narration/interfaces/NarrationQueriesInterface.ts#L4)

## Properties

### alreadyCurrentStepMadeChoices

> `readonly` **alreadyCurrentStepMadeChoices**: `number`[] \| `undefined`

Defined in: [src/narration/interfaces/NarrationQueriesInterface.ts:22](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/narration/interfaces/NarrationQueriesInterface.ts#L22)

Get the choices already made in the current step. **Attention**: if the choice step index is edited or the code of choice step is edited, the result will be wrong.

#### Returns

The choices already made in the current step. If there are no choices, it will return undefined.

***

### isCurrentStepAlreadyOpened

> `readonly` **isCurrentStepAlreadyOpened**: `boolean`

Defined in: [src/narration/interfaces/NarrationQueriesInterface.ts:27](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/narration/interfaces/NarrationQueriesInterface.ts#L27)

Check if the current step is already completed.

#### Returns

True if the current step is already completed.

## Methods

### isLabelAlreadyCompleted()

> **isLabelAlreadyCompleted**(`label`): `boolean`

Defined in: [src/narration/interfaces/NarrationQueriesInterface.ts:17](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/narration/interfaces/NarrationQueriesInterface.ts#L17)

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

Defined in: [src/narration/interfaces/NarrationQueriesInterface.ts:39](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/narration/interfaces/NarrationQueriesInterface.ts#L39)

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

Defined in: [src/narration/interfaces/NarrationQueriesInterface.ts:33](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/narration/interfaces/NarrationQueriesInterface.ts#L33)

Get times a label has been opened.

#### Parameters

##### label

`string`

The label to check.

#### Returns

`number`

times a label has been opened.
