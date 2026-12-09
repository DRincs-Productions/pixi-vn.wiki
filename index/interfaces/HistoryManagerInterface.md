[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / HistoryManagerInterface

# Interface: HistoryManagerInterface

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:13](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/history/interfaces/HistoryManagerInterface.ts#L13)

## Properties

### back

> **back**: (`props`, `options?`) => `Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:73](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/history/interfaces/HistoryManagerInterface.ts#L73)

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

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:107](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/history/interfaces/HistoryManagerInterface.ts#L107)

Return true if it is possible to go back.

***

### currentLabelHistory

> `readonly` **currentLabelHistory**: [`NarrationHistory`](NarrationHistory.md)[]

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:40](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/history/interfaces/HistoryManagerInterface.ts#L40)

Get the history of the latest steps belonging to the current label and its child labels.

This is effectively the current "page" of an interactive book: it starts over every time a
[NarrationManagerInterface.jump](NarrationManagerInterface.md#jump) is performed.

#### Returns

the history of the dialogues, choices and steps

***

### currentPageParagraphs

> `readonly` **currentPageParagraphs**: [`NarrationHistory`](NarrationHistory.md)[][]

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:50](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/history/interfaces/HistoryManagerInterface.ts#L50)

Get the current page ([HistoryManagerInterface.currentLabelHistory](#currentlabelhistory)) split into paragraphs.

A new paragraph starts every time the number of opened labels changes compared to the previous step
(i.e. a [NarrationManagerInterface.call](NarrationManagerInterface.md#call) was made, or a called label returned), using
[NarrationHistory.openedLabelsNumber](NarrationHistory.md#openedlabelsnumber).

#### Returns

the current page as an ordered list of paragraphs, each one a list of steps

***

### diffMap

> `readonly` **diffMap**: [`CachedMap`](../classes/CachedMap.md)\<`number`, `Difference`[]\>

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:167](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/history/interfaces/HistoryManagerInterface.ts#L167)

Map that contains all the differences between the steps in the history.
The differences will be used to restore a step.

**Don't edit unless you're sure what you're doing.**

***

### goBackMode

> **goBackMode**: [`HistoryGoBackModeType`](../type-aliases/HistoryGoBackModeType.md)

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:26](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/history/interfaces/HistoryManagerInterface.ts#L26)

How often a go-back-able checkpoint is recorded.

#### Default

"step"
- `"step"`: every single narration step, matching visual-novel-style games where
  the player may want to undo one line/sprite change at a time.
- `"paragraph"`: only when a new paragraph starts ([HistoryManagerInterface.currentPageParagraphs](#currentpageparagraphs)),
  a choice is proposed, or an input is requested - matching book-style narrations
  where undoing mid-paragraph doesn't make sense to the player. Every step within a
  paragraph is merged into the checkpoint that closes it out: `back()` from anywhere
  inside paragraph N jumps all the way to the *start* of paragraph N-1, not to
  wherever you were right before N began - the whole of paragraph N-1 gets replayed.

***

### lastKey

> `readonly` **lastKey**: `number` \| `null`

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:136](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/history/interfaces/HistoryManagerInterface.ts#L136)

Get the last key (id) of the history.

***

### narrationMap

> `readonly` **narrationMap**: [`CachedMap`](../classes/CachedMap.md)\<`number`, [`NarrationHistory`](NarrationHistory.md)\>

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:173](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/history/interfaces/HistoryManagerInterface.ts#L173)

Map that contains all the narration history.

**Don't edit unless you're sure what you're doing.**

***

### narrativeHistory

> `readonly` **narrativeHistory**: [`NarrationHistory`](NarrationHistory.md)[]

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:31](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/history/interfaces/HistoryManagerInterface.ts#L31)

Get the narrative history.

#### Returns

the history of the dialogues, choices and steps

***

### size

> `readonly` **size**: `number`

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:132](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/history/interfaces/HistoryManagerInterface.ts#L132)

Number of items in the history.

***

### stepLimitSaved

> **stepLimitSaved**: `number`

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:61](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/history/interfaces/HistoryManagerInterface.ts#L61)

The number of steps to keep in the history into the save file.

The other older steps will be compressed will be used in [HistoryManagerInterface.narrativeHistory](#narrativehistory) to show the older dialogues.
In the compressed steps, the canvas and storage information will be removed.

This also means that a player, after saving and loading a save, will only be able to go back to NarrationManagerInterface.stepLimitSaved steps.

If you want to keep all steps in the history, you can set this value to Infinity.

***

### stepsInfoMap

> `readonly` **stepsInfoMap**: [`CachedMap`](../classes/CachedMap.md)\<`number`, `Omit`\<[`HistoryStep`](HistoryStep.md), `"diff"`\>\>

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:160](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/history/interfaces/HistoryManagerInterface.ts#L160)

Map that contains all information about the steps in the history.

**Don't edit unless you're sure what you're doing.**

## Methods

### add()

> **add**(`historyInfo?`, `opstions?`): `Promise`\<`void`\>

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:116](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/history/interfaces/HistoryManagerInterface.ts#L116)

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

`Promise`\<`void`\>

***

### blockGoBack()

> **blockGoBack**(): `void`

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:85](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/history/interfaces/HistoryManagerInterface.ts#L85)

Block the go back function.

#### Returns

`void`

***

### clear()

> **clear**(): `void`

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:128](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/history/interfaces/HistoryManagerInterface.ts#L128)

Clear the history.

#### Returns

`void`

***

### delete()

> **delete**(`stepIndex`): `void`

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:154](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/history/interfaces/HistoryManagerInterface.ts#L154)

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

> **export**(): `Promise`\<[`HistoryGameState`](HistoryGameState.md)\>

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:181](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/history/interfaces/HistoryManagerInterface.ts#L181)

Export the history to an object.

#### Returns

`Promise`\<[`HistoryGameState`](HistoryGameState.md)\>

The history in an object.

***

### get()

> **get**(`stepIndex`): [`NarrationHistory`](NarrationHistory.md) \| `undefined`

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:148](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/history/interfaces/HistoryManagerInterface.ts#L148)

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

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:140](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/history/interfaces/HistoryManagerInterface.ts#L140)

Get all the keys (id) of the history.

#### Returns

`MapIterator`\<`number`\>

***

### removeNarrativeHistory()

> **removeNarrativeHistory**(`itemsNumber?`): `void`

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:66](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/history/interfaces/HistoryManagerInterface.ts#L66)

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

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:186](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/history/interfaces/HistoryManagerInterface.ts#L186)

Restore the history from an object.

#### Parameters

##### data

`object`

The history in an object.

#### Returns

`Promise`\<`void`\>

***

### rewindUntil()

> **rewindUntil**(`isValid`): `Promise`\<`GameStepState` \| `undefined`\>

Defined in: [src/history/interfaces/HistoryManagerInterface.ts:98](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/history/interfaces/HistoryManagerInterface.ts#L98)

Walk the recorded history backwards, checkpoint by checkpoint, applying the diffs in memory
only (nothing is restored in the live game), until `isValid` accepts a state. Used when
loading a save whose current step no longer exists in this version of the game.

When a state is accepted, every history step after it is deleted and the step counter is
moved back to it; the caller is responsible for restoring the returned state. When none is
accepted, the history is left untouched and `undefined` is returned.

#### Parameters

##### isValid

(`state`, `stepInfo`) => `boolean` \| `Promise`\<`boolean`\>

Called with each candidate state (most recent first) and the history step it
corresponds to, if still recorded.

#### Returns

`Promise`\<`GameStepState` \| `undefined`\>

The accepted state, or `undefined`.
