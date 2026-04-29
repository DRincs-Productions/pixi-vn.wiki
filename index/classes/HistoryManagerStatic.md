[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [index](../README.md) / HistoryManagerStatic

# Class: HistoryManagerStatic

Defined in: [src/history/HistoryManagerStatic.ts:7](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/history/HistoryManagerStatic.ts#L7)

## Constructors

### Constructor

> **new HistoryManagerStatic**(): `HistoryManagerStatic`

#### Returns

`HistoryManagerStatic`

## Properties

### \_diffHistory

> `static` **\_diffHistory**: [`CachedMap`](CachedMap.md)\<`number`, `Difference`[]\>

Defined in: [src/history/HistoryManagerStatic.ts:8](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/history/HistoryManagerStatic.ts#L8)

***

### \_narrationHistory

> `static` **\_narrationHistory**: [`CachedMap`](CachedMap.md)\<`number`, [`NarrationHistory`](../interfaces/NarrationHistory.md)\>

Defined in: [src/history/HistoryManagerStatic.ts:12](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/history/HistoryManagerStatic.ts#L12)

***

### \_originalStepData

> `static` **\_originalStepData**: `GameStepState` \| `undefined` = `undefined`

Defined in: [src/history/HistoryManagerStatic.ts:14](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/history/HistoryManagerStatic.ts#L14)

***

### \_stepsInfoHistory

> `static` **\_stepsInfoHistory**: [`CachedMap`](CachedMap.md)\<`number`, `Omit`\<[`HistoryStep`](../interfaces/HistoryStep.md), `"diff"`\>\>

Defined in: [src/history/HistoryManagerStatic.ts:11](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/history/HistoryManagerStatic.ts#L11)

***

### stepLimitSaved

> `static` **stepLimitSaved**: `number` = `20`

Defined in: [src/history/HistoryManagerStatic.ts:13](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/history/HistoryManagerStatic.ts#L13)

## Accessors

### originalStepData

#### Get Signature

> **get** `static` **originalStepData**(): `GameStepState`

Defined in: [src/history/HistoryManagerStatic.ts:15](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/history/HistoryManagerStatic.ts#L15)

##### Returns

`GameStepState`

#### Set Signature

> **set** `static` **originalStepData**(`value`): `void`

Defined in: [src/history/HistoryManagerStatic.ts:41](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/history/HistoryManagerStatic.ts#L41)

##### Parameters

###### value

`GameStepState`

##### Returns

`void`
