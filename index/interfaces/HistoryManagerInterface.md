[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / HistoryManagerInterface

# Interface: HistoryManagerInterface

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:12](https://github.com/DRincs-Productions/pixi-vn/blob/92a10d7481511296d22e17c43fbc1d4dd976bef8/src/history/interfaces/HistoryManagerInterface.ts#L12)

## Properties

### back

> **back**: (`props`, `options?`) => `Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:59](https://github.com/DRincs-Productions/pixi-vn/blob/92a10d7481511296d22e17c43fbc1d4dd976bef8/src/history/interfaces/HistoryManagerInterface.ts#L59)

Go back to the last step and add it to the history.

#### Parameters

##### props

`StepLabelProps`

The step label properties.

##### options?

The navigation options.

###### steps?

`number`

The number of steps to go back. Must be greater than 0.

**Default**

```ts
1
```

#### Returns

`Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

***

### canGoBack

> `readonly` **canGoBack**: `boolean`

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:75](https://github.com/DRincs-Productions/pixi-vn/blob/92a10d7481511296d22e17c43fbc1d4dd976bef8/src/history/interfaces/HistoryManagerInterface.ts#L75)

Return true if it is possible to go back.

***

### currentLabelHistory

> `readonly` **currentLabelHistory**: [`NarrationHistory`](NarrationHistory.md)[]

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:26](https://github.com/DRincs-Productions/pixi-vn/blob/92a10d7481511296d22e17c43fbc1d4dd976bef8/src/history/interfaces/HistoryManagerInterface.ts#L26)

Get the history of the latest steps belonging to the current label and its child labels.

This is effectively the current "page" of an interactive book: it starts over every time a
[NarrationManagerInterface.jump](NarrationManagerInterface.md#jump) is performed.

#### Returns

the history of the dialogues, choices and steps

***

### currentPageParagraphs

> `readonly` **currentPageParagraphs**: [`NarrationHistory`](NarrationHistory.md)[][]

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:36](https://github.com/DRincs-Productions/pixi-vn/blob/92a10d7481511296d22e17c43fbc1d4dd976bef8/src/history/interfaces/HistoryManagerInterface.ts#L36)

Get the current page ([HistoryManagerInterface.currentLabelHistory](#currentlabelhistory)) split into paragraphs.

A new paragraph starts every time the number of opened labels changes compared to the previous step
(i.e. a [NarrationManagerInterface.call](NarrationManagerInterface.md#call) was made, or a called label returned), using
[NarrationHistory.openedLabelsNumber](NarrationHistory.md#openedlabelsnumber).

#### Returns

the current page as an ordered list of paragraphs, each one a list of steps

***

### diffMap

> `readonly` **diffMap**: [`CachedMap`](../classes/CachedMap.md)\<`number`, `Difference`[]\>

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:135](https://github.com/DRincs-Productions/pixi-vn/blob/92a10d7481511296d22e17c43fbc1d4dd976bef8/src/history/interfaces/HistoryManagerInterface.ts#L135)

Map that contains all the differences between the steps in the history.
The differences will be used to restore a step.

**Don't edit unless you're sure what you're doing.**

***

### lastKey

> `readonly` **lastKey**: `number` \| `null`

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:104](https://github.com/DRincs-Productions/pixi-vn/blob/92a10d7481511296d22e17c43fbc1d4dd976bef8/src/history/interfaces/HistoryManagerInterface.ts#L104)

Get the last key (id) of the history.

***

### narrationMap

> `readonly` **narrationMap**: [`CachedMap`](../classes/CachedMap.md)\<`number`, [`NarrationHistory`](NarrationHistory.md)\>

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:141](https://github.com/DRincs-Productions/pixi-vn/blob/92a10d7481511296d22e17c43fbc1d4dd976bef8/src/history/interfaces/HistoryManagerInterface.ts#L141)

Map that contains all the narration history.

**Don't edit unless you're sure what you're doing.**

***

### narrativeHistory

> `readonly` **narrativeHistory**: [`NarrationHistory`](NarrationHistory.md)[]

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:17](https://github.com/DRincs-Productions/pixi-vn/blob/92a10d7481511296d22e17c43fbc1d4dd976bef8/src/history/interfaces/HistoryManagerInterface.ts#L17)

Get the narrative history.

#### Returns

the history of the dialogues, choices and steps

***

### size

> `readonly` **size**: `number`

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:100](https://github.com/DRincs-Productions/pixi-vn/blob/92a10d7481511296d22e17c43fbc1d4dd976bef8/src/history/interfaces/HistoryManagerInterface.ts#L100)

Number of items in the history.

***

### stepLimitSaved

> **stepLimitSaved**: `number`

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:47](https://github.com/DRincs-Productions/pixi-vn/blob/92a10d7481511296d22e17c43fbc1d4dd976bef8/src/history/interfaces/HistoryManagerInterface.ts#L47)

The number of steps to keep in the history into the save file.

The other older steps will be compressed will be used in [HistoryManagerInterface.narrativeHistory](#narrativehistory) to show the older dialogues.
In the compressed steps, the canvas and storage information will be removed.

This also means that a player, after saving and loading a save, will only be able to go back to NarrationManagerInterface.stepLimitSaved steps.

If you want to keep all steps in the history, you can set this value to Infinity.

***

### stepsInfoMap

> `readonly` **stepsInfoMap**: [`CachedMap`](../classes/CachedMap.md)\<`number`, `Omit`\<[`HistoryStep`](HistoryStep.md), `"diff"`\>\>

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:128](https://github.com/DRincs-Productions/pixi-vn/blob/92a10d7481511296d22e17c43fbc1d4dd976bef8/src/history/interfaces/HistoryManagerInterface.ts#L128)

Map that contains all information about the steps in the history.

**Don't edit unless you're sure what you're doing.**

## Methods

### add()

> **add**(`historyInfo?`, `opstions?`): `void`

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:84](https://github.com/DRincs-Productions/pixi-vn/blob/92a10d7481511296d22e17c43fbc1d4dd976bef8/src/history/interfaces/HistoryManagerInterface.ts#L84)

Add a step to the history.

#### Parameters

##### historyInfo?

`HistoryInfo`

Info about the step to add.

##### opstions?

Options to add the step.

###### ignoreSameStep?

`boolean`

If true, the step will not be added to the history if the current step is the same as the last step.

#### Returns

`void`

***

### blockGoBack()

> **blockGoBack**(): `void`

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:71](https://github.com/DRincs-Productions/pixi-vn/blob/92a10d7481511296d22e17c43fbc1d4dd976bef8/src/history/interfaces/HistoryManagerInterface.ts#L71)

Block the go back function.

#### Returns

`void`

***

### clear()

> **clear**(): `void`

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:96](https://github.com/DRincs-Productions/pixi-vn/blob/92a10d7481511296d22e17c43fbc1d4dd976bef8/src/history/interfaces/HistoryManagerInterface.ts#L96)

Clear the history.

#### Returns

`void`

***

### delete()

> **delete**(`stepIndex`): `void`

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:122](https://github.com/DRincs-Productions/pixi-vn/blob/92a10d7481511296d22e17c43fbc1d4dd976bef8/src/history/interfaces/HistoryManagerInterface.ts#L122)

Remove a step from the history.

#### Parameters

##### stepIndex

`number`

The key (id) of the step to remove.

#### Returns

`void`

True if the step was removed, false if it was not found.

***

### export()

> **export**(): [`HistoryGameState`](HistoryGameState.md)

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:149](https://github.com/DRincs-Productions/pixi-vn/blob/92a10d7481511296d22e17c43fbc1d4dd976bef8/src/history/interfaces/HistoryManagerInterface.ts#L149)

Export the history to an object.

#### Returns

[`HistoryGameState`](HistoryGameState.md)

The history in an object.

***

### get()

> **get**(`stepIndex`): [`NarrationHistory`](NarrationHistory.md) \| `undefined`

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:116](https://github.com/DRincs-Productions/pixi-vn/blob/92a10d7481511296d22e17c43fbc1d4dd976bef8/src/history/interfaces/HistoryManagerInterface.ts#L116)

Get a step from the history.

**Note:** If the step not contains any information, this method will return undefined.

#### Parameters

##### stepIndex

`number`

The key (id) of the step to get.

#### Returns

[`NarrationHistory`](NarrationHistory.md) \| `undefined`

The step.

***

### keys()

> **keys**(): `MapIterator`\<`number`\>

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:108](https://github.com/DRincs-Productions/pixi-vn/blob/92a10d7481511296d22e17c43fbc1d4dd976bef8/src/history/interfaces/HistoryManagerInterface.ts#L108)

Get all the keys (id) of the history.

#### Returns

`MapIterator`\<`number`\>

***

### removeNarrativeHistory()

> **removeNarrativeHistory**(`itemsNumber?`): `void`

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:52](https://github.com/DRincs-Productions/pixi-vn/blob/92a10d7481511296d22e17c43fbc1d4dd976bef8/src/history/interfaces/HistoryManagerInterface.ts#L52)

Delete the narrative history.

#### Parameters

##### itemsNumber?

`number`

The number of items to delete. If undefined, all items will be deleted.

#### Returns

`void`

***

### restore()

> **restore**(`data`): `Promise`\<`void`\>

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:154](https://github.com/DRincs-Productions/pixi-vn/blob/92a10d7481511296d22e17c43fbc1d4dd976bef8/src/history/interfaces/HistoryManagerInterface.ts#L154)

Restore the history from an object.

#### Parameters

##### data

`object`

The history in an object.

#### Returns

`Promise`\<`void`\>
