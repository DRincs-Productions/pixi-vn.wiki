[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / GameTestingState

# Interface: GameTestingState

Defined in: [src/core/testing.ts:22](https://github.com/DRincs-Productions/pixi-vn/blob/4d0ccdf42d8bd067b937b21f009a9bea5e3401d4/src/core/testing.ts#L22)

A read-only snapshot of everything a test session typically needs to decide its next
action, gathered from [narrationUtils.narration](../variables/narration.md) and [historyUtils.stepHistory](../variables/stepHistory.md)
in a single call instead of reading several properties one by one.

## Properties

### canContinue

> **canContinue**: `boolean`

Defined in: [src/core/testing.ts:31](https://github.com/DRincs-Productions/pixi-vn/blob/4d0ccdf42d8bd067b937b21f009a9bea5e3401d4/src/core/testing.ts#L31)

***

### canGoBack

> **canGoBack**: `boolean`

Defined in: [src/core/testing.ts:32](https://github.com/DRincs-Productions/pixi-vn/blob/4d0ccdf42d8bd067b937b21f009a9bea5e3401d4/src/core/testing.ts#L32)

***

### choices

> **choices**: [`StoredIndexedChoiceInterface`](../type-aliases/StoredIndexedChoiceInterface.md)[] \| `undefined`

Defined in: [src/core/testing.ts:25](https://github.com/DRincs-Productions/pixi-vn/blob/4d0ccdf42d8bd067b937b21f009a9bea5e3401d4/src/core/testing.ts#L25)

***

### currentLabelId

> **currentLabelId**: `string` \| `undefined`

Defined in: [src/core/testing.ts:34](https://github.com/DRincs-Productions/pixi-vn/blob/4d0ccdf42d8bd067b937b21f009a9bea5e3401d4/src/core/testing.ts#L34)

***

### dialogue

> **dialogue**: [`DialogueInterface`](DialogueInterface.md) \| `undefined`

Defined in: [src/core/testing.ts:23](https://github.com/DRincs-Productions/pixi-vn/blob/4d0ccdf42d8bd067b937b21f009a9bea5e3401d4/src/core/testing.ts#L23)

***

### dialogueGlue

> **dialogueGlue**: `boolean`

Defined in: [src/core/testing.ts:24](https://github.com/DRincs-Productions/pixi-vn/blob/4d0ccdf42d8bd067b937b21f009a9bea5e3401d4/src/core/testing.ts#L24)

***

### input

> **input**: `object`

Defined in: [src/core/testing.ts:26](https://github.com/DRincs-Productions/pixi-vn/blob/4d0ccdf42d8bd067b937b21f009a9bea5e3401d4/src/core/testing.ts#L26)

#### isRequired

> **isRequired**: `boolean`

#### type

> **type**: `string` \| `undefined`

#### value

> **value**: [`StorageElementType`](../type-aliases/StorageElementType.md)

***

### labelsOpened

> **labelsOpened**: [`OpenedLabel`](OpenedLabel.md)[]

Defined in: [src/core/testing.ts:33](https://github.com/DRincs-Productions/pixi-vn/blob/4d0ccdf42d8bd067b937b21f009a9bea5e3401d4/src/core/testing.ts#L33)

***

### stepCounter

> **stepCounter**: `number`

Defined in: [src/core/testing.ts:35](https://github.com/DRincs-Productions/pixi-vn/blob/4d0ccdf42d8bd067b937b21f009a9bea5e3401d4/src/core/testing.ts#L35)
