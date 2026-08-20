[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / NarrationLabelsInterface

# Interface: NarrationLabelsInterface

Defined in: [src/narration/interfaces/NarrationLabelsInterface.ts:3](https://github.com/DRincs-Productions/pixi-vn/blob/a78981eca078f6e0d4aca1b04858adf515a77821/src/narration/interfaces/NarrationLabelsInterface.ts#L3)

## Properties

### current

> `readonly` **current**: [`LabelAbstract`](../classes/LabelAbstract.md)\<`any`, \{ \}, `number`\> \| `undefined`

Defined in: [src/narration/interfaces/NarrationLabelsInterface.ts:11](https://github.com/DRincs-Productions/pixi-vn/blob/a78981eca078f6e0d4aca1b04858adf515a77821/src/narration/interfaces/NarrationLabelsInterface.ts#L11)

currentLabel is the current label that occurred during the progression of the steps.

***

### opened

> `readonly` **opened**: [`OpenedLabel`](OpenedLabel.md)[]

Defined in: [src/narration/interfaces/NarrationLabelsInterface.ts:7](https://github.com/DRincs-Productions/pixi-vn/blob/a78981eca078f6e0d4aca1b04858adf515a77821/src/narration/interfaces/NarrationLabelsInterface.ts#L7)

The stack of the opened labels.

## Methods

### closeAll()

> **closeAll**(): `void`

Defined in: [src/narration/interfaces/NarrationLabelsInterface.ts:19](https://github.com/DRincs-Productions/pixi-vn/blob/a78981eca078f6e0d4aca1b04858adf515a77821/src/narration/interfaces/NarrationLabelsInterface.ts#L19)

Close all labels and add them to the history. **Attention: This method can cause an unhandled game ending.**

#### Returns

`void`

***

### closeCurrent()

> **closeCurrent**(): `void`

Defined in: [src/narration/interfaces/NarrationLabelsInterface.ts:15](https://github.com/DRincs-Productions/pixi-vn/blob/a78981eca078f6e0d4aca1b04858adf515a77821/src/narration/interfaces/NarrationLabelsInterface.ts#L15)

Close the current label and add it to the history.

#### Returns

`void`
