[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / StorageExternalStoreHandler

# Interface: StorageExternalStoreHandler

Defined in: [src/storage/interfaces/StorageExternalStoreHandler.ts:3](https://github.com/DRincs-Productions/pixi-vn/blob/cc970eb44e37780c344ae5de77b41cd3530df4e6/src/storage/interfaces/StorageExternalStoreHandler.ts#L3)

## Properties

### onClearOldTempVariable?

> `optional` **onClearOldTempVariable?**: (`key`) => `void`

Defined in: [src/storage/interfaces/StorageExternalStoreHandler.ts:13](https://github.com/DRincs-Productions/pixi-vn/blob/cc970eb44e37780c344ae5de77b41cd3530df4e6/src/storage/interfaces/StorageExternalStoreHandler.ts#L13)

Triggered when a temp variable is removed by [StorageRegistry.clearOldTempVariables](../namespaces/StorageRegistry/functions/clearOldTempVariables.md).
The key is provided without any storage prefix.

#### Parameters

##### key

`string`

#### Returns

`void`

***

### onRemoveVariable?

> `optional` **onRemoveVariable?**: (`key`) => `void`

Defined in: [src/storage/interfaces/StorageExternalStoreHandler.ts:18](https://github.com/DRincs-Productions/pixi-vn/blob/cc970eb44e37780c344ae5de77b41cd3530df4e6/src/storage/interfaces/StorageExternalStoreHandler.ts#L18)

Triggered when [StorageRegistry.removeVariable](../namespaces/StorageRegistry/functions/removeVariable.md) is called.
The key is provided without any storage prefix.

#### Parameters

##### key

`string`

#### Returns

`void`

***

### onSetVariable?

> `optional` **onSetVariable?**: (`key`, `value`) => `void`

Defined in: [src/storage/interfaces/StorageExternalStoreHandler.ts:8](https://github.com/DRincs-Productions/pixi-vn/blob/cc970eb44e37780c344ae5de77b41cd3530df4e6/src/storage/interfaces/StorageExternalStoreHandler.ts#L8)

Triggered when [StorageRegistry.setVariable](../namespaces/StorageRegistry/functions/setVariable.md) is called.
The key is provided without any storage prefix.

#### Parameters

##### key

`string`

##### value

[`StorageElementType`](../type-aliases/StorageElementType.md)

#### Returns

`void`
