[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / OpenedLabel

# Interface: OpenedLabel

Defined in: [src/narration/interfaces/OpenedLabel.ts:3](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/narration/interfaces/OpenedLabel.ts#L3)

## Properties

### currentStepIndex

> **currentStepIndex**: `number`

Defined in: [src/narration/interfaces/OpenedLabel.ts:5](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/narration/interfaces/OpenedLabel.ts#L5)

***

### label

> **label**: `string`

Defined in: [src/narration/interfaces/OpenedLabel.ts:4](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/narration/interfaces/OpenedLabel.ts#L4)

***

### stepSha1?

> `optional` **stepSha1?**: `string`

Defined in: [src/narration/interfaces/OpenedLabel.ts:14](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/narration/interfaces/OpenedLabel.ts#L14)

The sha1 of the step at [currentStepIndex](#currentstepindex), recorded when that step starts running.
When a save is loaded it is compared with the sha1 of the same step in the current version
of the label, to detect labels that were edited after the save was made.

It is absent in saves made with older versions of Pixi'VN and while a label is closing
(after its last step).
