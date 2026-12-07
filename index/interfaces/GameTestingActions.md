[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / GameTestingActions

# Interface: GameTestingActions\<T\>

Defined in: [src/core/testing.ts:125](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/core/testing.ts#L125)

Per-action overrides an app can register via `setActions` so `Game.testing`'s
window-exposed actions run the app's own narration functions — with whatever UI-only side
effects they add (loading state, blocking while a menu is open, refreshing cached interface
data, ...) — instead of calling [narrationUtils.narration](../variables/narration.md) / historyUtils.stepHistory directly. Any action left undefined keeps the default behavior.

`continue`/`back` take no arguments: the `extraProps`/`options` a caller passes to the
corresponding [GameTestingAPI](GameTestingAPI.md) method are ignored when an override is registered,
since the override already has its own way to gather props (and typically doesn't support
stepped/replay options). `selectChoice` receives the resolved choice item instead of the
raw `choiceIndex`, since looking it up is already handled before the override runs.

## Type Parameters

### T

`T` *extends* `object` = \{ \}

## Properties

### back?

> `optional` **back?**: () => `Promise`\<`void`\>

Defined in: [src/core/testing.ts:129](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/core/testing.ts#L129)

#### Returns

`Promise`\<`void`\>

***

### call?

> `optional` **call?**: (`label`, `props?`) => `Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

Defined in: [src/core/testing.ts:139](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/core/testing.ts#L139)

#### Parameters

##### label

`string` \| [`LabelAbstract`](../classes/LabelAbstract.md)\<`any`, `T`, `number`\>

##### props?

`T`

#### Returns

`Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

***

### continue?

> `optional` **continue?**: () => `Promise`\<`void`\>

Defined in: [src/core/testing.ts:128](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/core/testing.ts#L128)

#### Returns

`Promise`\<`void`\>

***

### jump?

> `optional` **jump?**: (`label`, `props?`) => `Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

Defined in: [src/core/testing.ts:135](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/core/testing.ts#L135)

#### Parameters

##### label

`string` \| [`LabelAbstract`](../classes/LabelAbstract.md)\<`any`, `T`, `number`\>

##### props?

`T`

#### Returns

`Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

***

### navigate?

> `optional` **navigate?**: (`screen`) => `Promise`\<`void`\>

Defined in: [src/core/testing.ts:127](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/core/testing.ts#L127)

Optional router-independent screen navigation supplied by the application.

#### Parameters

##### screen

`string`

#### Returns

`Promise`\<`void`\>

***

### selectChoice?

> `optional` **selectChoice?**: (`item`) => `Promise`\<`void`\>

Defined in: [src/core/testing.ts:130](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/core/testing.ts#L130)

#### Parameters

##### item

[`StoredIndexedChoiceInterface`](../type-aliases/StoredIndexedChoiceInterface.md)

#### Returns

`Promise`\<`void`\>

***

### start?

> `optional` **start?**: (`label`, `props?`) => `Promise`\<`void`\>

Defined in: [src/core/testing.ts:131](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/core/testing.ts#L131)

#### Parameters

##### label

`string` \| [`LabelAbstract`](../classes/LabelAbstract.md)\<`any`, `T`, `number`\>

##### props?

`T`

#### Returns

`Promise`\<`void`\>
