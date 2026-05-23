[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / CharacterBaseModel

# Class: CharacterBaseModel

Defined in: [src/characters/classes/CharacterBaseModel.ts:33](https://github.com/DRincs-Productions/pixi-vn/blob/ed0f0ca19c57c417ef4ad39b8f907aa4aee2e554/src/characters/classes/CharacterBaseModel.ts#L33)

CharacterBaseModel is a class that is used to create a character model.
You must use the [RegisteredCharacters.add](../namespaces/RegisteredCharacters/functions/add.md) function to save the character in the game.
It is raccomended to create your own class Character, read more here: https://pixi-vn.web.app/start/character.html#custom-character

## Example

```ts
import { CharacterBaseModel, RegisteredCharacters } from "@drincs/pixi-vn";

export const liam = new CharacterBaseModel("liam", {
    name: "Liam",
    surname: "Smith",
    age: 25,
    icon: "https://example.com/liam.png",
    color: "#9e2e12",
});

export const emma = new CharacterBaseModel("emma", {
    name: "Emma",
    surname: "Johnson",
    age: 23,
    icon: "https://example.com/emma.png",
    color: "#9e2e12",
});

RegisteredCharacters.add([liam, emma]);
```

## Extends

- [`CharacterStoredClass`](CharacterStoredClass.md)

## Constructors

### Constructor

> **new CharacterBaseModel**(`id`, `props`): `CharacterBaseModel`

Defined in: [src/characters/classes/CharacterBaseModel.ts:38](https://github.com/DRincs-Productions/pixi-vn/blob/ed0f0ca19c57c417ef4ad39b8f907aa4aee2e554/src/characters/classes/CharacterBaseModel.ts#L38)

#### Parameters

##### id

`string` \| [`CharacterEmotionId`](../interfaces/CharacterEmotionId.md)

A unique identifier (string). It is used to reference the character in the game (must be unique). If you want to create a character with an "emotion", you can pass an object.

##### props

`CharacterBaseModelProps`

The properties of the character.

#### Returns

`CharacterBaseModel`

#### Overrides

[`CharacterStoredClass`](CharacterStoredClass.md).[`constructor`](CharacterStoredClass.md#constructor)

## Properties

### color?

> `readonly` `optional` **color?**: `string`

Defined in: [src/characters/classes/CharacterBaseModel.ts:86](https://github.com/DRincs-Productions/pixi-vn/blob/ed0f0ca19c57c417ef4ad39b8f907aa4aee2e554/src/characters/classes/CharacterBaseModel.ts#L86)

The color of the character.

***

### defaultAge?

> `readonly` `optional` **defaultAge?**: `number`

Defined in: [src/characters/classes/CharacterBaseModel.ts:68](https://github.com/DRincs-Productions/pixi-vn/blob/ed0f0ca19c57c417ef4ad39b8f907aa4aee2e554/src/characters/classes/CharacterBaseModel.ts#L68)

***

### defaultName?

> `readonly` `optional` **defaultName?**: `string`

Defined in: [src/characters/classes/CharacterBaseModel.ts:46](https://github.com/DRincs-Productions/pixi-vn/blob/ed0f0ca19c57c417ef4ad39b8f907aa4aee2e554/src/characters/classes/CharacterBaseModel.ts#L46)

***

### defaultSurname?

> `readonly` `optional` **defaultSurname?**: `string`

Defined in: [src/characters/classes/CharacterBaseModel.ts:57](https://github.com/DRincs-Productions/pixi-vn/blob/ed0f0ca19c57c417ef4ad39b8f907aa4aee2e554/src/characters/classes/CharacterBaseModel.ts#L57)

***

### icon?

> `readonly` `optional` **icon?**: `string`

Defined in: [src/characters/classes/CharacterBaseModel.ts:82](https://github.com/DRincs-Productions/pixi-vn/blob/ed0f0ca19c57c417ef4ad39b8f907aa4aee2e554/src/characters/classes/CharacterBaseModel.ts#L82)

The icon of the character.

***

### id

> `readonly` **id**: `string`

Defined in: [src/storage/classes/StoredClassModel.ts:63](https://github.com/DRincs-Productions/pixi-vn/blob/ed0f0ca19c57c417ef4ad39b8f907aa4aee2e554/src/storage/classes/StoredClassModel.ts#L63)

Is id of the stored class. is unique for this class.

#### Inherited from

[`CharacterStoredClass`](CharacterStoredClass.md).[`id`](CharacterStoredClass.md#id)

## Accessors

### age

#### Get Signature

> **get** **age**(): `number` \| `undefined`

Defined in: [src/characters/classes/CharacterBaseModel.ts:73](https://github.com/DRincs-Productions/pixi-vn/blob/ed0f0ca19c57c417ef4ad39b8f907aa4aee2e554/src/characters/classes/CharacterBaseModel.ts#L73)

The age of the character.
If you set undefined, it will return the default age.

##### Returns

`number` \| `undefined`

#### Set Signature

> **set** **age**(`value`): `void`

Defined in: [src/characters/classes/CharacterBaseModel.ts:76](https://github.com/DRincs-Productions/pixi-vn/blob/ed0f0ca19c57c417ef4ad39b8f907aa4aee2e554/src/characters/classes/CharacterBaseModel.ts#L76)

##### Parameters

###### value

`number` \| `undefined`

##### Returns

`void`

***

### name

#### Get Signature

> **get** **name**(): `string`

Defined in: [src/characters/classes/CharacterBaseModel.ts:51](https://github.com/DRincs-Productions/pixi-vn/blob/ed0f0ca19c57c417ef4ad39b8f907aa4aee2e554/src/characters/classes/CharacterBaseModel.ts#L51)

The name of the character.
If you set undefined, it will return the default name.

##### Returns

`string`

#### Set Signature

> **set** **name**(`value`): `void`

Defined in: [src/characters/classes/CharacterBaseModel.ts:54](https://github.com/DRincs-Productions/pixi-vn/blob/ed0f0ca19c57c417ef4ad39b8f907aa4aee2e554/src/characters/classes/CharacterBaseModel.ts#L54)

##### Parameters

###### value

`string` \| `undefined`

##### Returns

`void`

***

### surname

#### Get Signature

> **get** **surname**(): `string` \| `undefined`

Defined in: [src/characters/classes/CharacterBaseModel.ts:62](https://github.com/DRincs-Productions/pixi-vn/blob/ed0f0ca19c57c417ef4ad39b8f907aa4aee2e554/src/characters/classes/CharacterBaseModel.ts#L62)

The surname of the character.
If you set undefined, it will return the default surname.

##### Returns

`string` \| `undefined`

#### Set Signature

> **set** **surname**(`value`): `void`

Defined in: [src/characters/classes/CharacterBaseModel.ts:65](https://github.com/DRincs-Productions/pixi-vn/blob/ed0f0ca19c57c417ef4ad39b8f907aa4aee2e554/src/characters/classes/CharacterBaseModel.ts#L65)

##### Parameters

###### value

`string` \| `undefined`

##### Returns

`void`

## Methods

### getStorageProperty()

> **getStorageProperty**\<`T`\>(`propertyName`): `T` \| `undefined`

Defined in: [src/characters/classes/CharacterStoredClass.ts:16](https://github.com/DRincs-Productions/pixi-vn/blob/ed0f0ca19c57c417ef4ad39b8f907aa4aee2e554/src/characters/classes/CharacterStoredClass.ts#L16)

Get a property from the storage.

#### Type Parameters

##### T

`T`

#### Parameters

##### propertyName

`string`

The name of the property to get.

#### Returns

`T` \| `undefined`

The value of the property. If the property is not found, returns undefined.

#### Default

```ts
this.id
```

#### Inherited from

[`CharacterStoredClass`](CharacterStoredClass.md).[`getStorageProperty`](CharacterStoredClass.md#getstorageproperty)

***

### migrateOldStorage()

> `protected` **migrateOldStorage**(`oldCategoryId?`): `void`

Defined in: [src/storage/classes/StoredClassModel.ts:43](https://github.com/DRincs-Productions/pixi-vn/blob/ed0f0ca19c57c417ef4ad39b8f907aa4aee2e554/src/storage/classes/StoredClassModel.ts#L43)

#### Parameters

##### oldCategoryId?

`string` = `...`

#### Returns

`void`

#### Inherited from

[`CharacterStoredClass`](CharacterStoredClass.md).[`migrateOldStorage`](CharacterStoredClass.md#migrateoldstorage)

***

### setStorageProperty()

> `protected` **setStorageProperty**\<`T`\>(`propertyName`, `value`): `void`

Defined in: [src/storage/classes/StoredClassModel.ts:71](https://github.com/DRincs-Productions/pixi-vn/blob/ed0f0ca19c57c417ef4ad39b8f907aa4aee2e554/src/storage/classes/StoredClassModel.ts#L71)

Update a property in the storage.

#### Type Parameters

##### T

`T`

The type of the value to set. (Deprecated, it is not necessary to specify the type of the value, it will be inferred from the value)

#### Parameters

##### propertyName

`string`

The name of the property to set.

##### value

[`StorageElementType`](../type-aliases/StorageElementType.md)

The value to set. If is undefined, the property will be removed from the storage.

#### Returns

`void`

#### Inherited from

[`CharacterStoredClass`](CharacterStoredClass.md).[`setStorageProperty`](CharacterStoredClass.md#setstorageproperty)
