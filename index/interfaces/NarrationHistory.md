[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / NarrationHistory

# Interface: NarrationHistory

Defined in: [src/narration/interfaces/NarrationHistory.ts:4](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/narration/interfaces/NarrationHistory.ts#L4)

## Properties

### choices?

> `optional` **choices?**: [`HistoryChoiceMenuOption`](../type-aliases/HistoryChoiceMenuOption.md)[]

Defined in: [src/narration/interfaces/NarrationHistory.ts:12](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/narration/interfaces/NarrationHistory.ts#L12)

List of choices asked of the player

***

### dialogue?

> `optional` **dialogue?**: [`DialogueInterface`](DialogueInterface.md)

Defined in: [src/narration/interfaces/NarrationHistory.ts:8](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/narration/interfaces/NarrationHistory.ts#L8)

Dialogue to be shown in the game

***

### inputValue?

> `optional` **inputValue?**: [`StorageElementType`](../type-aliases/StorageElementType.md)

Defined in: [src/narration/interfaces/NarrationHistory.ts:24](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/narration/interfaces/NarrationHistory.ts#L24)

The input value of the player

***

### openedLabelsNumber?

> `optional` **openedLabelsNumber?**: `number`

Defined in: [src/narration/interfaces/NarrationHistory.ts:33](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/narration/interfaces/NarrationHistory.ts#L33)

The number of labels that were opened (via [NarrationManagerInterface.call](NarrationManagerInterface.md#call) or [NarrationManagerInterface.jump](NarrationManagerInterface.md#jump)) when this step ran.

This is the size of the label call-stack at this step, and can be used to split a page into paragraphs:
every time this number increases compared to the previous step, a `call` opened a new paragraph. A `jump`
instead starts a whole new page, so it is already reflected by [HistoryManagerInterface.currentLabelHistory](HistoryManagerInterface.md#currentlabelhistory)
starting over.

***

### playerMadeChoice?

> `optional` **playerMadeChoice?**: `boolean`

Defined in: [src/narration/interfaces/NarrationHistory.ts:16](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/narration/interfaces/NarrationHistory.ts#L16)

The player made a choice

***

### stepIndex

> **stepIndex**: `number`

Defined in: [src/narration/interfaces/NarrationHistory.ts:20](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/narration/interfaces/NarrationHistory.ts#L20)

The index of the step in the history.
