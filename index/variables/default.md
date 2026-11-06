[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / default

# Variable: default

> **default**: `object`

Defined in: [src/index.ts:683](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/index.ts#L683)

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

### tickers

> **tickers**: [`CanvasTickersInterface`](../interfaces/CanvasTickersInterface.md)

Namespace for operations on tickers - the frame-by-frame animation primitive every Pixi'VN
animation (`canvas.animate`, transitions, custom `TickerBase` subclasses) is built on.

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
