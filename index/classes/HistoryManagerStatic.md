[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / HistoryManagerStatic

# Class: HistoryManagerStatic

Defined in: [src/history/HistoryManagerStatic.ts:16](https://github.com/DRincs-Productions/pixi-vn/blob/662a18eda36f740f0bb32fbcb4d8555e5b32342b/src/history/HistoryManagerStatic.ts#L16)

## Constructors

### Constructor

> **new HistoryManagerStatic**(): `HistoryManagerStatic`

#### Returns

`HistoryManagerStatic`

## Properties

### \_diffHistory

> `static` **\_diffHistory**: [`CachedMap`](CachedMap.md)\<`number`, `Difference`[]\>

Defined in: [src/history/HistoryManagerStatic.ts:17](https://github.com/DRincs-Productions/pixi-vn/blob/662a18eda36f740f0bb32fbcb4d8555e5b32342b/src/history/HistoryManagerStatic.ts#L17)

***

### \_narrationHistory

> `static` **\_narrationHistory**: [`CachedMap`](CachedMap.md)\<`number`, [`NarrationHistory`](../interfaces/NarrationHistory.md)\>

Defined in: [src/history/HistoryManagerStatic.ts:21](https://github.com/DRincs-Productions/pixi-vn/blob/662a18eda36f740f0bb32fbcb4d8555e5b32342b/src/history/HistoryManagerStatic.ts#L21)

***

### \_originalStepData

> `static` **\_originalStepData**: `GameStepState` \| `undefined` = `undefined`

Defined in: [src/history/HistoryManagerStatic.ts:24](https://github.com/DRincs-Productions/pixi-vn/blob/662a18eda36f740f0bb32fbcb4d8555e5b32342b/src/history/HistoryManagerStatic.ts#L24)

***

### \_stepsInfoHistory

> `static` **\_stepsInfoHistory**: [`CachedMap`](CachedMap.md)\<`number`, `Omit`\<[`HistoryStep`](../interfaces/HistoryStep.md), `"diff"`\>\>

Defined in: [src/history/HistoryManagerStatic.ts:20](https://github.com/DRincs-Productions/pixi-vn/blob/662a18eda36f740f0bb32fbcb4d8555e5b32342b/src/history/HistoryManagerStatic.ts#L20)

***

### goBackMode

> `static` **goBackMode**: [`HistoryGoBackModeType`](../type-aliases/HistoryGoBackModeType.md) = `"step"`

Defined in: [src/history/HistoryManagerStatic.ts:23](https://github.com/DRincs-Productions/pixi-vn/blob/662a18eda36f740f0bb32fbcb4d8555e5b32342b/src/history/HistoryManagerStatic.ts#L23)

***

### stepLimitSaved

> `static` **stepLimitSaved**: `number` = `20`

Defined in: [src/history/HistoryManagerStatic.ts:22](https://github.com/DRincs-Productions/pixi-vn/blob/662a18eda36f740f0bb32fbcb4d8555e5b32342b/src/history/HistoryManagerStatic.ts#L22)

## Accessors

### originalStepData

#### Get Signature

> **get** `static` **originalStepData**(): `GameStepState`

Defined in: [src/history/HistoryManagerStatic.ts:25](https://github.com/DRincs-Productions/pixi-vn/blob/662a18eda36f740f0bb32fbcb4d8555e5b32342b/src/history/HistoryManagerStatic.ts#L25)

##### Returns

`GameStepState`

#### Set Signature

> **set** `static` **originalStepData**(`value`): `void`

Defined in: [src/history/HistoryManagerStatic.ts:55](https://github.com/DRincs-Productions/pixi-vn/blob/662a18eda36f740f0bb32fbcb4d8555e5b32342b/src/history/HistoryManagerStatic.ts#L55)

##### Parameters

###### value

`GameStepState`

##### Returns

`void`
