[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [index](../README.md) / StorageExternalStoreHandler

# Interface: StorageExternalStoreHandler

Defined in: [src/storage/interfaces/StorageExternalStoreHandler.ts:3](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/storage/interfaces/StorageExternalStoreHandler.ts#L3)

## Properties

### onClearOldTempVariable?

> `optional` **onClearOldTempVariable?**: (`key`) => `void`

Defined in: [src/storage/interfaces/StorageExternalStoreHandler.ts:13](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/storage/interfaces/StorageExternalStoreHandler.ts#L13)

Triggered when a temp variable is removed by [StorageManagerStatic.clearOldTempVariables](../namespaces/StorageManagerStatic/functions/clearOldTempVariables.md).
The key is provided without any storage prefix.

#### Parameters

##### key

`string`

#### Returns

`void`

***

### onRemoveVariable?

> `optional` **onRemoveVariable?**: (`key`) => `void`

Defined in: [src/storage/interfaces/StorageExternalStoreHandler.ts:18](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/storage/interfaces/StorageExternalStoreHandler.ts#L18)

Triggered when [StorageManagerStatic.removeVariable](../namespaces/StorageManagerStatic/functions/removeVariable.md) is called.
The key is provided without any storage prefix.

#### Parameters

##### key

`string`

#### Returns

`void`

***

### onSetVariable?

> `optional` **onSetVariable?**: (`key`, `value`) => `void`

Defined in: [src/storage/interfaces/StorageExternalStoreHandler.ts:8](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/storage/interfaces/StorageExternalStoreHandler.ts#L8)

Triggered when [StorageManagerStatic.setVariable](../namespaces/StorageManagerStatic/functions/setVariable.md) is called.
The key is provided without any storage prefix.

#### Parameters

##### key

`string`

##### value

[`StorageElementType`](../type-aliases/StorageElementType.md)

#### Returns

`void`
