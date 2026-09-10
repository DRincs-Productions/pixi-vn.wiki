[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / default

# Variable: default

> **default**: `object`

Defined in: [src/index.ts:494](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/index.ts#L494)

## Type Declaration

### canvas

> **canvas**: [`CanvasManagerInterface`](../interfaces/CanvasManagerInterface.md) = `canvasUtils.canvas`

### CANVAS\_APP\_GAME\_LAYER\_ALIAS

> **CANVAS\_APP\_GAME\_LAYER\_ALIAS**: `string`

Is a special alias to indicate the game layer.

### canvasUtils

> **canvasUtils**: `__module`

### characterUtils

> **characterUtils**: `__module`

### Game

> **Game**: *typeof* [`Game`](../namespaces/Game/index.md)

### GameUnifier

> **GameUnifier**: *typeof* [`GameUnifier`](../classes/GameUnifier.md)

### history

> **history**: [`HistoryManagerInterface`](../interfaces/HistoryManagerInterface.md) = `historyUtils.stepHistory`

### narration

> **narration**: [`NarrationManagerInterface`](../interfaces/NarrationManagerInterface.md) = `narrationUtils.narration`

### narrationUtils

> **narrationUtils**: `__module`

### PIXIVN\_VERSION

> **PIXIVN\_VERSION**: `string`

### sound

> **sound**: [`SoundManagerInterface`](../interfaces/SoundManagerInterface.md) = `soundUtils.sound`

### soundUtils

> **soundUtils**: `__module`

### storage

> **storage**: [`StorageManagerInterface`](../interfaces/StorageManagerInterface.md) = `storageUtils.storage`

### createExportableElement()

> **createExportableElement**\<`T`\>(`element`): `T`

This function is used to create a deep copy of the element

#### Type Parameters

##### T

`T`

#### Parameters

##### element

`T`

The element to be copied

#### Returns

`T`

The copied element

#### Throws

when the element is not JSON serializable (e.g. contains functions or class instances).
