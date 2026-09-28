[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / GameTestingAPI

# Interface: GameTestingAPI\<TGame, T\>

Defined in: [src/core/testing.ts:46](https://github.com/DRincs-Productions/pixi-vn/blob/5bb5bb1f92e38998ea2f477b600168d8da3ece19/src/core/testing.ts#L46)

The object attached to `window` (and returned) by `enable`. Every action method
merges the most recent props passed to `setProps` with any `extraProps` given here,
then delegates to the matching narration/history call — so calling these behaves exactly
like a real player action (the same `navigate`/`t`/`toast`/etc. the real UI uses).

`narration`, `storage`, `stepHistory` and `Game` are also exposed directly for anything not
covered by the action methods (e.g. `storage.set(...)`, `Game.exportGameState()`).

## Type Parameters

### TGame

`TGame`

### T

`T` *extends* `object` = \{ \}

## Properties

### errors

> `readonly` **errors**: [`GameTestingErrorEntry`](GameTestingErrorEntry.md)[]

Defined in: [src/core/testing.ts:101](https://github.com/DRincs-Productions/pixi-vn/blob/5bb5bb1f92e38998ea2f477b600168d8da3ece19/src/core/testing.ts#L101)

Errors caught via `Game.addOnError` since `enable()` was called (or since the last [clearErrors](#clearerrors)).

***

### Game

> `readonly` **Game**: `TGame`

Defined in: [src/core/testing.ts:47](https://github.com/DRincs-Productions/pixi-vn/blob/5bb5bb1f92e38998ea2f477b600168d8da3ece19/src/core/testing.ts#L47)

***

### narration

> `readonly` **narration**: [`NarrationManagerInterface`](NarrationManagerInterface.md)

Defined in: [src/core/testing.ts:48](https://github.com/DRincs-Productions/pixi-vn/blob/5bb5bb1f92e38998ea2f477b600168d8da3ece19/src/core/testing.ts#L48)

***

### props

> `readonly` **props**: [`StepLabelPropsType`](../type-aliases/StepLabelPropsType.md)\<`T`\>

Defined in: [src/core/testing.ts:57](https://github.com/DRincs-Productions/pixi-vn/blob/5bb5bb1f92e38998ea2f477b600168d8da3ece19/src/core/testing.ts#L57)

The most recent props passed to `setProps` — whatever your app's `StepLabelProps`
augmentation defines (e.g. `navigate`, `toast`). Useful to drive the app's UI directly
during a test session — e.g. `pixiVN.props.navigate("/settings")` — not just narration,
for full control over what's on screen.

***

### stepHistory

> `readonly` **stepHistory**: [`HistoryManagerInterface`](HistoryManagerInterface.md)

Defined in: [src/core/testing.ts:50](https://github.com/DRincs-Productions/pixi-vn/blob/5bb5bb1f92e38998ea2f477b600168d8da3ece19/src/core/testing.ts#L50)

***

### storage

> `readonly` **storage**: [`StorageManagerInterface`](StorageManagerInterface.md)

Defined in: [src/core/testing.ts:49](https://github.com/DRincs-Productions/pixi-vn/blob/5bb5bb1f92e38998ea2f477b600168d8da3ece19/src/core/testing.ts#L49)

## Methods

### call()

> **call**(`label`, `extraProps?`): `Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

Defined in: [src/core/testing.ts:69](https://github.com/DRincs-Productions/pixi-vn/blob/5bb5bb1f92e38998ea2f477b600168d8da3ece19/src/core/testing.ts#L69)

[narrationUtils.NarrationManagerInterface.call](NarrationManagerInterface.md#call) using the live props plus any `extraProps`.

#### Parameters

##### label

`string` \| [`LabelAbstract`](../classes/LabelAbstract.md)\<`any`, `T`, `number`\>

##### extraProps?

`Partial`\<`T`\>

#### Returns

`Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

***

### clearErrors()

> **clearErrors**(): `void`

Defined in: [src/core/testing.ts:102](https://github.com/DRincs-Productions/pixi-vn/blob/5bb5bb1f92e38998ea2f477b600168d8da3ece19/src/core/testing.ts#L102)

#### Returns

`void`

***

### closeAllLabels()

> **closeAllLabels**(): `void`

Defined in: [src/core/testing.ts:97](https://github.com/DRincs-Productions/pixi-vn/blob/5bb5bb1f92e38998ea2f477b600168d8da3ece19/src/core/testing.ts#L97)

[narrationUtils.NarrationLabelsInterface.closeAll](NarrationLabelsInterface.md#closeall). **Can end the game.**

#### Returns

`void`

***

### closeCurrentLabel()

> **closeCurrentLabel**(): `void`

Defined in: [src/core/testing.ts:95](https://github.com/DRincs-Productions/pixi-vn/blob/5bb5bb1f92e38998ea2f477b600168d8da3ece19/src/core/testing.ts#L95)

[narrationUtils.NarrationLabelsInterface.closeCurrent](NarrationLabelsInterface.md#closecurrent)

#### Returns

`void`

***

### continue()

> **continue**(`extraProps?`, `options?`): `Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

Defined in: [src/core/testing.ts:64](https://github.com/DRincs-Productions/pixi-vn/blob/5bb5bb1f92e38998ea2f477b600168d8da3ece19/src/core/testing.ts#L64)

[narrationUtils.NarrationManagerInterface.continue](NarrationManagerInterface.md#continue) using the live props plus any `extraProps`.

#### Parameters

##### extraProps?

`Partial`\<`T`\>

##### options?

###### runNow?

`boolean`

###### steps?

`number`

#### Returns

`Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

***

### getState()

> **getState**(): [`GameTestingState`](GameTestingState.md)

Defined in: [src/core/testing.ts:99](https://github.com/DRincs-Productions/pixi-vn/blob/5bb5bb1f92e38998ea2f477b600168d8da3ece19/src/core/testing.ts#L99)

A snapshot of dialogue/choices/input/canContinue/canGoBack/labels — see [GameTestingState](GameTestingState.md).

#### Returns

[`GameTestingState`](GameTestingState.md)

***

### goBack()

> **goBack**(`extraProps?`, `options?`): `Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

Defined in: [src/core/testing.ts:90](https://github.com/DRincs-Productions/pixi-vn/blob/5bb5bb1f92e38998ea2f477b600168d8da3ece19/src/core/testing.ts#L90)

[historyUtils.HistoryManagerInterface.back](HistoryManagerInterface.md#back) using the live props plus any `extraProps`.

#### Parameters

##### extraProps?

`Partial`\<`T`\>

##### options?

###### steps?

`number`

#### Returns

`Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

***

### jump()

> **jump**(`label`, `extraProps?`): `Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

Defined in: [src/core/testing.ts:74](https://github.com/DRincs-Productions/pixi-vn/blob/5bb5bb1f92e38998ea2f477b600168d8da3ece19/src/core/testing.ts#L74)

[narrationUtils.NarrationManagerInterface.jump](NarrationManagerInterface.md#jump) using the live props plus any `extraProps`.

#### Parameters

##### label

`string` \| [`LabelAbstract`](../classes/LabelAbstract.md)\<`any`, `T`, `number`\>

##### extraProps?

`Partial`\<`T`\>

#### Returns

`Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

***

### selectChoice()

> **selectChoice**(`choiceIndex`, `extraProps?`): `Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

Defined in: [src/core/testing.ts:83](https://github.com/DRincs-Productions/pixi-vn/blob/5bb5bb1f92e38998ea2f477b600168d8da3ece19/src/core/testing.ts#L83)

Selects the currently open choice with this `choiceIndex` (as seen in
`getState().choices`), using the live props plus any `extraProps`.

#### Parameters

##### choiceIndex

`number`

##### extraProps?

`Partial`\<`T`\>

#### Returns

`Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

#### Throws

when no open choice has that index.

***

### setInput()

> **setInput**(`value`): `void`

Defined in: [src/core/testing.ts:88](https://github.com/DRincs-Productions/pixi-vn/blob/5bb5bb1f92e38998ea2f477b600168d8da3ece19/src/core/testing.ts#L88)

Resolves a pending `narration.input.request(...)` with `value`, exactly like the player typing an answer and confirming.

#### Parameters

##### value

[`StorageElementType`](../type-aliases/StorageElementType.md)

#### Returns

`void`

***

### start()

> **start**(`label`, `extraProps?`): `Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

Defined in: [src/core/testing.ts:59](https://github.com/DRincs-Productions/pixi-vn/blob/5bb5bb1f92e38998ea2f477b600168d8da3ece19/src/core/testing.ts#L59)

`Game.start` using the live props plus any `extraProps`.

#### Parameters

##### label

`string` \| [`LabelAbstract`](../classes/LabelAbstract.md)\<`any`, `T`, `number`\>

##### extraProps?

`Partial`\<`T`\>

#### Returns

`Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>
