[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / default

# Variable: default

> **default**: `object`

Defined in: [src/index.ts:753](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/index.ts#L753)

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

### migrateGameState()

> **migrateGameState**(`save`, `options`): `void`

Migrates a save made with an older version of the game, so that it can be loaded by the current
one: renames the ids of labels, characters, canvas components, tickers and filters everywhere
they appear (current state, storage, canvas and the whole go-back history) and optionally applies
a custom transformation to every saved step state. The save is modified in place.

Call it from a [Game.addOnRestoreGameState](../namespaces/Game/functions/addOnRestoreGameState.md) handler (default `"before"` timing), so that it
runs on every loaded save before the engine restores it.

#### Parameters

##### save

[`GameState`](../interfaces/GameState.md)

##### options

[`GameStateMigrationOptions`](../interfaces/GameStateMigrationOptions.md)

#### Returns

`void`

#### Example

```ts
import { Game, migrateGameState } from "@drincs/pixi-vn";

Game.addOnRestoreGameState((save) =>
    migrateGameState(save, {
        labels: { old_intro: "intro" },
        characters: { mc: "liam" },
        canvasComponents: { OldAlienSprite: "AlienSprite" },
    }),
);
```
