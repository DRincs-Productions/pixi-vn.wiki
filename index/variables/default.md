[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / default

# Variable: default

> **default**: `object`

Defined in: [src/index.ts:476](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/index.ts#L476)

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

### Pause

> **Pause**: (`duration`) => [`PauseType`](../type-aliases/PauseType.md)

Pause the tickers for a duration.

#### Parameters

##### duration

`number`

Duration in seconds

#### Returns

[`PauseType`](../type-aliases/PauseType.md)

The pause object

#### Deprecated

### PIXIVN\_VERSION

> **PIXIVN\_VERSION**: `string`

### ~~Repeat~~

> **Repeat**: `"repeat"`

#### Deprecated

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
