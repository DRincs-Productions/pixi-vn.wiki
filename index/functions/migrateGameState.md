[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / migrateGameState

# Function: migrateGameState()

> **migrateGameState**(`save`, `options`): `void`

Defined in: [src/utils/game-state-migration.ts:63](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/utils/game-state-migration.ts#L63)

Migrates a save made with an older version of the game, so that it can be loaded by the current
one: renames the ids of labels, characters, canvas components, tickers and filters everywhere
they appear (current state, storage, canvas and the whole go-back history) and optionally applies
a custom transformation to every saved step state. The save is modified in place.

Call it from a [Game.addOnRestoreGameState](../namespaces/Game/functions/addOnRestoreGameState.md) handler (default `"before"` timing), so that it
runs on every loaded save before the engine restores it.

## Parameters

### save

[`GameState`](../interfaces/GameState.md)

### options

[`GameStateMigrationOptions`](../interfaces/GameStateMigrationOptions.md)

## Returns

`void`

## Example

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
