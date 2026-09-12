[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / GameTestingActions

# Interface: GameTestingActions\<T\>

Defined in: [src/core/testing.ts:118](https://github.com/DRincs-Productions/pixi-vn/blob/4b8909bd13b1cc1fa7efb0238c44a5af3767e61f/src/core/testing.ts#L118)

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

Defined in: [src/core/testing.ts:120](https://github.com/DRincs-Productions/pixi-vn/blob/4b8909bd13b1cc1fa7efb0238c44a5af3767e61f/src/core/testing.ts#L120)

#### Returns

`Promise`\<`void`\>

***

### call?

> `optional` **call?**: (`label`, `props?`) => `Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

Defined in: [src/core/testing.ts:130](https://github.com/DRincs-Productions/pixi-vn/blob/4b8909bd13b1cc1fa7efb0238c44a5af3767e61f/src/core/testing.ts#L130)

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

Defined in: [src/core/testing.ts:119](https://github.com/DRincs-Productions/pixi-vn/blob/4b8909bd13b1cc1fa7efb0238c44a5af3767e61f/src/core/testing.ts#L119)

#### Returns

`Promise`\<`void`\>

***

### jump?

> `optional` **jump?**: (`label`, `props?`) => `Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

Defined in: [src/core/testing.ts:126](https://github.com/DRincs-Productions/pixi-vn/blob/4b8909bd13b1cc1fa7efb0238c44a5af3767e61f/src/core/testing.ts#L126)

#### Parameters

##### label

`string` \| [`LabelAbstract`](../classes/LabelAbstract.md)\<`any`, `T`, `number`\>

##### props?

`T`

#### Returns

`Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

***

### selectChoice?

> `optional` **selectChoice?**: (`item`) => `Promise`\<`void`\>

Defined in: [src/core/testing.ts:121](https://github.com/DRincs-Productions/pixi-vn/blob/4b8909bd13b1cc1fa7efb0238c44a5af3767e61f/src/core/testing.ts#L121)

#### Parameters

##### item

[`StoredIndexedChoiceInterface`](../type-aliases/StoredIndexedChoiceInterface.md)

#### Returns

`Promise`\<`void`\>

***

### start?

> `optional` **start?**: (`label`, `props?`) => `Promise`\<`void`\>

Defined in: [src/core/testing.ts:122](https://github.com/DRincs-Productions/pixi-vn/blob/4b8909bd13b1cc1fa7efb0238c44a5af3767e61f/src/core/testing.ts#L122)

#### Parameters

##### label

`string` \| [`LabelAbstract`](../classes/LabelAbstract.md)\<`any`, `T`, `number`\>

##### props?

`T`

#### Returns

`Promise`\<`void`\>
