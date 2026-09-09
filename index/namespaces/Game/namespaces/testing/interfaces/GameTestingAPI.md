[**@drincs/pixi-vn**](../../../../../../index.md)

***

[@drincs/pixi-vn](../../../../../../modules.md) / [index](../../../../../index.md) / [Game](../../../index.md) / [testing](../index.md) / GameTestingAPI

# Interface: GameTestingAPI\<T\>

Defined in: [src/index.ts:518](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/index.ts#L518)

The object attached to `window` (and returned) by [enable](../functions/enable.md). Every action method
merges the most recent props passed to [setProps](../functions/setProps.md) with any `extraProps` given here,
then delegates to the matching narration/history call — so calling these behaves exactly
like a real player action (the same `navigate`/`t`/`toast`/etc. the real UI uses).

`narration`, `storage`, `stepHistory` and `Game` are also exposed directly for anything not
covered by the action methods (e.g. `storage.set(...)`, `Game.exportGameState()`).

## Type Parameters

### T

`T` *extends* `object` = \{ \}

## Properties

### errors

> `readonly` **errors**: [`GameTestingErrorEntry`](GameTestingErrorEntry.md)[]

Defined in: [src/index.ts:573](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/index.ts#L573)

Errors caught via [Game.addOnError](../../../functions/addOnError.md) since `enable()` was called (or since the last [clearErrors](#clearerrors)).

***

### Game

> `readonly` **Game**: *typeof* [`Game`](../../../index.md)

Defined in: [src/index.ts:519](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/index.ts#L519)

***

### narration

> `readonly` **narration**: [`NarrationManagerInterface`](../../../../../interfaces/NarrationManagerInterface.md)

Defined in: [src/index.ts:520](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/index.ts#L520)

***

### props

> `readonly` **props**: [`StepLabelPropsType`](../../../../../type-aliases/StepLabelPropsType.md)\<`T`\>

Defined in: [src/index.ts:529](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/index.ts#L529)

The most recent props passed to [setProps](../functions/setProps.md) — whatever your app's `StepLabelProps`
augmentation defines (e.g. `navigate`, `toast`). Useful to drive the app's UI directly
during a test session — e.g. `pixiVN.props.navigate("/settings")` — not just narration,
for full control over what's on screen.

***

### stepHistory

> `readonly` **stepHistory**: [`HistoryManagerInterface`](../../../../../interfaces/HistoryManagerInterface.md)

Defined in: [src/index.ts:522](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/index.ts#L522)

***

### storage

> `readonly` **storage**: [`StorageManagerInterface`](../../../../../interfaces/StorageManagerInterface.md)

Defined in: [src/index.ts:521](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/index.ts#L521)

## Methods

### call()

> **call**(`label`, `extraProps?`): `Promise`\<[`StepLabelResultType`](../../../../../type-aliases/StepLabelResultType.md)\>

Defined in: [src/index.ts:541](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/index.ts#L541)

[narrationUtils.NarrationManagerInterface.call](../../../../../interfaces/NarrationManagerInterface.md#call) using the live props plus any `extraProps`.

#### Parameters

##### label

`string` \| [`LabelAbstract`](../../../../../classes/LabelAbstract.md)\<`any`, `T`, `number`\>

##### extraProps?

`Partial`\<`T`\>

#### Returns

`Promise`\<[`StepLabelResultType`](../../../../../type-aliases/StepLabelResultType.md)\>

***

### clearErrors()

> **clearErrors**(): `void`

Defined in: [src/index.ts:574](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/index.ts#L574)

#### Returns

`void`

***

### closeAllLabels()

> **closeAllLabels**(): `void`

Defined in: [src/index.ts:569](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/index.ts#L569)

[narrationUtils.NarrationLabelsInterface.closeAll](../../../../../interfaces/NarrationLabelsInterface.md#closeall). **Can end the game.**

#### Returns

`void`

***

### closeCurrentLabel()

> **closeCurrentLabel**(): `void`

Defined in: [src/index.ts:567](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/index.ts#L567)

[narrationUtils.NarrationLabelsInterface.closeCurrent](../../../../../interfaces/NarrationLabelsInterface.md#closecurrent)

#### Returns

`void`

***

### continue()

> **continue**(`extraProps?`, `options?`): `Promise`\<[`StepLabelResultType`](../../../../../type-aliases/StepLabelResultType.md)\>

Defined in: [src/index.ts:536](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/index.ts#L536)

[narrationUtils.NarrationManagerInterface.continue](../../../../../interfaces/NarrationManagerInterface.md#continue) using the live props plus any `extraProps`.

#### Parameters

##### extraProps?

`Partial`\<`T`\>

##### options?

###### runNow?

`boolean`

###### steps?

`number`

#### Returns

`Promise`\<[`StepLabelResultType`](../../../../../type-aliases/StepLabelResultType.md)\>

***

### getState()

> **getState**(): [`GameTestingState`](GameTestingState.md)

Defined in: [src/index.ts:571](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/index.ts#L571)

A snapshot of dialogue/choices/input/canContinue/canGoBack/labels — see [GameTestingState](GameTestingState.md).

#### Returns

[`GameTestingState`](GameTestingState.md)

***

### goBack()

> **goBack**(`extraProps?`, `options?`): `Promise`\<[`StepLabelResultType`](../../../../../type-aliases/StepLabelResultType.md)\>

Defined in: [src/index.ts:562](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/index.ts#L562)

[historyUtils.HistoryManagerInterface.back](../../../../../interfaces/HistoryManagerInterface.md#back) using the live props plus any `extraProps`.

#### Parameters

##### extraProps?

`Partial`\<`T`\>

##### options?

###### steps?

`number`

#### Returns

`Promise`\<[`StepLabelResultType`](../../../../../type-aliases/StepLabelResultType.md)\>

***

### jump()

> **jump**(`label`, `extraProps?`): `Promise`\<[`StepLabelResultType`](../../../../../type-aliases/StepLabelResultType.md)\>

Defined in: [src/index.ts:546](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/index.ts#L546)

[narrationUtils.NarrationManagerInterface.jump](../../../../../interfaces/NarrationManagerInterface.md#jump) using the live props plus any `extraProps`.

#### Parameters

##### label

`string` \| [`LabelAbstract`](../../../../../classes/LabelAbstract.md)\<`any`, `T`, `number`\>

##### extraProps?

`Partial`\<`T`\>

#### Returns

`Promise`\<[`StepLabelResultType`](../../../../../type-aliases/StepLabelResultType.md)\>

***

### selectChoice()

> **selectChoice**(`choiceIndex`, `extraProps?`): `Promise`\<[`StepLabelResultType`](../../../../../type-aliases/StepLabelResultType.md)\>

Defined in: [src/index.ts:555](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/index.ts#L555)

Selects the currently open choice with this `choiceIndex` (as seen in
`getState().choices`), using the live props plus any `extraProps`.

#### Parameters

##### choiceIndex

`number`

##### extraProps?

`Partial`\<`T`\>

#### Returns

`Promise`\<[`StepLabelResultType`](../../../../../type-aliases/StepLabelResultType.md)\>

#### Throws

when no open choice has that index.

***

### setInput()

> **setInput**(`value`): `void`

Defined in: [src/index.ts:560](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/index.ts#L560)

Resolves a pending `narration.input.request(...)` with `value`, exactly like the player typing an answer and confirming.

#### Parameters

##### value

[`StorageElementType`](../../../../../type-aliases/StorageElementType.md)

#### Returns

`void`

***

### start()

> **start**(`label`, `extraProps?`): `Promise`\<[`StepLabelResultType`](../../../../../type-aliases/StepLabelResultType.md)\>

Defined in: [src/index.ts:531](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/index.ts#L531)

[Game.start](../../../functions/start.md) using the live props plus any `extraProps`.

#### Parameters

##### label

`string` \| [`LabelAbstract`](../../../../../classes/LabelAbstract.md)\<`any`, `T`, `number`\>

##### extraProps?

`Partial`\<`T`\>

#### Returns

`Promise`\<[`StepLabelResultType`](../../../../../type-aliases/StepLabelResultType.md)\>
