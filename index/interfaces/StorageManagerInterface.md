[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / StorageManagerInterface

# Interface: StorageManagerInterface

Defined in: [src/storage/interfaces/StorageManagerInterface.ts:8](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/storage/interfaces/StorageManagerInterface.ts#L8)

## Properties

### base

> `readonly` **base**: `Map`\<`string`, [`StorageElementType`](../type-aliases/StorageElementType.md)\>

Defined in: [src/storage/interfaces/StorageManagerInterface.ts:26](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/storage/interfaces/StorageManagerInterface.ts#L26)

The internal storage. **Do not modify this directly.**

ATTENTION: If you edit this directly, the [cache](#cache) will not be updated.

You can use Keyv with Pixi’VN by creating a new instance of Keyv and passing the storage object as a parameter.
```ts
import { storage } from '@drincs/pixi-vn'
import Keyv from 'keyv';

const keyvStorage = new Keyv({ store: storage.base });

keyvStorage.get<string>("myValue").then((value) => {
    console.log(value);
});
```

***

### cache

> `readonly` **cache**: `LRUCache`\<`string`, `any`, `unknown`\>

Defined in: [src/storage/interfaces/StorageManagerInterface.ts:30](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/storage/interfaces/StorageManagerInterface.ts#L30)

The internal cache. **Do not modify this directly.**

***

### flags

> `readonly` **flags**: [`StorageFlagsInterface`](StorageFlagsInterface.md)

Defined in: [src/storage/interfaces/StorageManagerInterface.ts:93](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/storage/interfaces/StorageManagerInterface.ts#L93)

Namespace for operations on flags.

***

### temp

> `readonly` **temp**: [`StorageTempInterface`](StorageTempInterface.md)

Defined in: [src/storage/interfaces/StorageManagerInterface.ts:74](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/storage/interfaces/StorageManagerInterface.ts#L74)

Namespace for operations on temporary storage variables, whose lifespan is expressed in number of opened labels.

## Accessors

### default

#### Set Signature

> **set** **default**(`value`): `void`

Defined in: [src/storage/interfaces/StorageManagerInterface.ts:36](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/storage/interfaces/StorageManagerInterface.ts#L36)

Set the starting storage. The starting storage that will be used when the game starts.
**If variables are defined inside it, they can be edited during the game, but if you delete them, they will be restored to the starting storage.**
By default, the starting storage is empty.

##### Parameters

###### value

\{\[`key`: `string`\]: [`StorageElementType`](../type-aliases/StorageElementType.md); \}

##### Returns

`void`

## Methods

### clear()

> **clear**(): `void`

Defined in: [src/storage/interfaces/StorageManagerInterface.ts:132](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/storage/interfaces/StorageManagerInterface.ts#L132)

Clear the storage and the oidsUsed

#### Returns

`void`

***

### export()

> **export**(): `Promise`\<[`StorageGameState`](StorageGameState.md)\>

Defined in: [src/storage/interfaces/StorageManagerInterface.ts:137](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/storage/interfaces/StorageManagerInterface.ts#L137)

Export the storage to an object

#### Returns

`Promise`\<[`StorageGameState`](StorageGameState.md)\>

The object

***

### get()

> **get**\<`T`\>(`key`): `T` \| `undefined`

Defined in: [src/storage/interfaces/StorageManagerInterface.ts:49](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/storage/interfaces/StorageManagerInterface.ts#L49)

Get a variable from the storage. If the variable is a temporary variable, it will return the temporary variable

#### Type Parameters

##### T

`T` = [`StorageElementType`](../type-aliases/StorageElementType.md)

#### Parameters

##### key

`string`

The key of the variable

#### Returns

`T` \| `undefined`

The value of the variable. If the variable does not exist, it will return undefined

***

### ~~getFlag()~~

> **getFlag**(`key`): `boolean`

Defined in: [src/storage/interfaces/StorageManagerInterface.ts:89](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/storage/interfaces/StorageManagerInterface.ts#L89)

Get the value of a flag

#### Parameters

##### key

`string`

The name of the flag

#### Returns

`boolean`

The value of the flag

#### Deprecated

Use [flags](#flags).get instead.

***

### remove()

> **remove**(`key`): `void`

Defined in: [src/storage/interfaces/StorageManagerInterface.ts:55](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/storage/interfaces/StorageManagerInterface.ts#L55)

Remove a variable from the storage

#### Parameters

##### key

`string`

The key of the variable

#### Returns

`void`

***

### ~~removeTempVariable()~~

> **removeTempVariable**(`key`): `void`

Defined in: [src/storage/interfaces/StorageManagerInterface.ts:70](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/storage/interfaces/StorageManagerInterface.ts#L70)

Remove a temporary variable

#### Parameters

##### key

`string`

The key of the temporary variable

#### Returns

`void`

#### Deprecated

Use [temp](#temp).remove instead.

***

### restore()

> **restore**(`data`): `void`

Defined in: [src/storage/interfaces/StorageManagerInterface.ts:142](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/storage/interfaces/StorageManagerInterface.ts#L142)

Restore the storage from an object

#### Parameters

##### data

[`StorageGameState`](StorageGameState.md)

The object

#### Returns

`void`

***

### set()

> **set**(`key`, `value`): `void`

Defined in: [src/storage/interfaces/StorageManagerInterface.ts:43](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/storage/interfaces/StorageManagerInterface.ts#L43)

Set a variable in the storage

#### Parameters

##### key

`string`

The key of the variable

##### value

[`StorageElementType`](../type-aliases/StorageElementType.md)

The value of the variable. If undefined, the variable will be removed

#### Returns

`void`

***

### ~~setFlag()~~

> **setFlag**(`key`, `value`): `void`

Defined in: [src/storage/interfaces/StorageManagerInterface.ts:82](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/storage/interfaces/StorageManagerInterface.ts#L82)

Set a flag to true or false.

#### Parameters

##### key

`string`

The name of the flag

##### value

`boolean`

The value of the flag.

#### Returns

`void`

#### Deprecated

Use [flags](#flags).set instead.

***

### setStorageHandler()

> **setStorageHandler**(`value?`): `void`

Defined in: [src/storage/interfaces/StorageManagerInterface.ts:127](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/storage/interfaces/StorageManagerInterface.ts#L127)

Configure the handler used to mirror game storage changes into an external reactive store.
Call this at any time to start/stop mirroring.

#### Parameters

##### value?

[`StorageExternalStoreHandler`](StorageExternalStoreHandler.md)

The handler to set. If undefined, the handler will be removed.

#### Returns

`void`

#### Example

```ts
import { Store } from '@tanstack/store'

// Create a TanStack store that mirrors the game storage variables
const gameStore = new Store<Record<string, unknown>>({})

storage.setStorageHandler({
    onSetVariable: (key, value) => {
        gameStore.setState((state) => ({ ...state, [key]: value }))
    },
    onRemoveVariable: (key) => {
        gameStore.setState((state) => {
            const next = { ...state }
            delete next[key]
            return next
        })
    },
    onClearOldTempVariable: (key) => {
        gameStore.setState((state) => {
            const next = { ...state }
            delete next[key]
            return next
        })
    },
})
```

***

### ~~setTempVariable()~~

> **setTempVariable**(`key`, `value`): `void`

Defined in: [src/storage/interfaces/StorageManagerInterface.ts:64](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/storage/interfaces/StorageManagerInterface.ts#L64)

Set a variable in the temporary storage. The lifespan of the variable is the number of opened labels.
To get the temporary variable, use [get](#get)

#### Parameters

##### key

`string`

The key of the temporary variable

##### value

[`StorageElementType`](../type-aliases/StorageElementType.md)

The value of the temporary variable. If undefined, the variable will be removed

#### Returns

`void`

#### Deprecated

Use [temp](#temp).set instead.
