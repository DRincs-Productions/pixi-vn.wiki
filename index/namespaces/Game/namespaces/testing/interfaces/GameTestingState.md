[**@drincs/pixi-vn**](../../../../../../index.md)

***

[@drincs/pixi-vn](../../../../../../modules.md) / [index](../../../../../index.md) / [Game](../../../index.md) / [testing](../index.md) / GameTestingState

# Interface: GameTestingState

Defined in: [src/index.ts:493](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/index.ts#L493)

A read-only snapshot of everything a test session typically needs to decide its next
action, gathered from [narrationUtils.narration](../../../../../variables/narration.md) and [historyUtils.stepHistory](../../../../../variables/stepHistory.md)
in a single call instead of reading several properties one by one.

## Properties

### canContinue

> **canContinue**: `boolean`

Defined in: [src/index.ts:502](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/index.ts#L502)

***

### canGoBack

> **canGoBack**: `boolean`

Defined in: [src/index.ts:503](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/index.ts#L503)

***

### choices

> **choices**: [`StoredIndexedChoiceInterface`](../../../../../type-aliases/StoredIndexedChoiceInterface.md)[] \| `undefined`

Defined in: [src/index.ts:496](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/index.ts#L496)

***

### currentLabelId

> **currentLabelId**: `string` \| `undefined`

Defined in: [src/index.ts:505](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/index.ts#L505)

***

### dialogue

> **dialogue**: [`DialogueInterface`](../../../../../interfaces/DialogueInterface.md) \| `undefined`

Defined in: [src/index.ts:494](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/index.ts#L494)

***

### dialogueGlue

> **dialogueGlue**: `boolean`

Defined in: [src/index.ts:495](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/index.ts#L495)

***

### input

> **input**: `object`

Defined in: [src/index.ts:497](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/index.ts#L497)

#### isRequired

> **isRequired**: `boolean`

#### type

> **type**: `string` \| `undefined`

#### value

> **value**: [`StorageElementType`](../../../../../type-aliases/StorageElementType.md)

***

### labelsOpened

> **labelsOpened**: [`OpenedLabel`](../../../../../interfaces/OpenedLabel.md)[]

Defined in: [src/index.ts:504](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/index.ts#L504)

***

### stepCounter

> **stepCounter**: `number`

Defined in: [src/index.ts:506](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/index.ts#L506)
