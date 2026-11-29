[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / GameStateMigrationOptions

# Interface: GameStateMigrationOptions

Defined in: [src/utils/game-state-migration.ts:14](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/utils/game-state-migration.ts#L14)

Options of [migrateGameState](../functions/migrateGameState.md).

## Properties

### canvasComponents?

> `optional` **canvasComponents?**: `IdRenames`

Defined in: [src/utils/game-state-migration.ts:20](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/utils/game-state-migration.ts#L20)

Renamed canvas component ids (the `name` passed to `canvasComponentDecorator`).

***

### characters?

> `optional` **characters?**: `IdRenames`

Defined in: [src/utils/game-state-migration.ts:18](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/utils/game-state-migration.ts#L18)

Renamed character ids (emotions, e.g. `"liam@happy"`, follow their character).

***

### filters?

> `optional` **filters?**: `IdRenames`

Defined in: [src/utils/game-state-migration.ts:24](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/utils/game-state-migration.ts#L24)

Renamed filter ids (the name the filter class was registered with).

***

### labels?

> `optional` **labels?**: `IdRenames`

Defined in: [src/utils/game-state-migration.ts:16](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/utils/game-state-migration.ts#L16)

Renamed label ids.

***

### tickers?

> `optional` **tickers?**: `IdRenames`

Defined in: [src/utils/game-state-migration.ts:22](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/utils/game-state-migration.ts#L22)

Renamed ticker ids (the name passed to `tickerDecorator`).

***

### transformStepState?

> `optional` **transformStepState?**: (`state`) => `void`

Defined in: [src/utils/game-state-migration.ts:30](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/utils/game-state-migration.ts#L30)

Custom migration of a complete step state: it is called for the current state of the save
and for every state saved in its go-back history (after the renames above), so it can change
anything, e.g. a storage variable that was renamed. Mutate the state in place.

#### Parameters

##### state

`GameStepState`

#### Returns

`void`
