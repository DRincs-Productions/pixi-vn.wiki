[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [index](../README.md) / CharacterBaseModel

# Class: CharacterBaseModel

Defined in: [src/characters/classes/CharacterBaseModel.ts:28](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/characters/classes/CharacterBaseModel.ts#L28)

CharacterBaseModel is a class that is used to create a character model.
You must use the [RegisteredCharacters.add](../namespaces/RegisteredCharacters/functions/add.md) function to save the character in the game.
It is raccomended to create your own class Character, read more here: https://pixi-vn.web.app/start/character.html#custom-character

## Example

```typescript
export const liam = new CharacterBaseModel('liam', {
    name: 'Liam',
    surname: 'Smith',
    age: 25,
    icon: "https://pixijs.com/assets/eggHead.png",
    color: "#9e2e12"
});
export const alice = new CharacterBaseModel('alice', {
    name: 'Alice',
    surname: 'Smith',
    age: 25,
    icon: "https://pixijs.com/assets/eggHead.png",
    color: "#9e2e12"
});
RegisteredCharacters.add([liam, alice]);
```

## Extends

- [`CharacterStoredClass`](CharacterStoredClass.md)

## Constructors

### Constructor

> **new CharacterBaseModel**(`id`, `props`): `CharacterBaseModel`

Defined in: [src/characters/classes/CharacterBaseModel.ts:33](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/characters/classes/CharacterBaseModel.ts#L33)

#### Parameters

##### id

`string` \| \{ `emotion`: `string`; `id`: `string`; \}

The id of the character.

##### props

`CharacterBaseModelProps`

The properties of the character.

#### Returns

`CharacterBaseModel`

#### Overrides

[`CharacterStoredClass`](CharacterStoredClass.md).[`constructor`](CharacterStoredClass.md#constructor)

## Properties

### id

> `readonly` **id**: `string`

Defined in: [src/storage/classes/StoredClassModel.ts:63](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/storage/classes/StoredClassModel.ts#L63)

Is id of the stored class. is unique for this class.

#### Inherited from

[`CharacterStoredClass`](CharacterStoredClass.md).[`id`](CharacterStoredClass.md#id)

## Accessors

### age

#### Get Signature

> **get** **age**(): `number` \| `undefined`

Defined in: [src/characters/classes/CharacterBaseModel.ts:68](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/characters/classes/CharacterBaseModel.ts#L68)

The age of the character.
If you set undefined, it will return the default age.

##### Returns

`number` \| `undefined`

#### Set Signature

> **set** **age**(`value`): `void`

Defined in: [src/characters/classes/CharacterBaseModel.ts:71](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/characters/classes/CharacterBaseModel.ts#L71)

##### Parameters

###### value

`number` \| `undefined`

##### Returns

`void`

***

### color

#### Get Signature

> **get** **color**(): `string` \| `undefined`

Defined in: [src/characters/classes/CharacterBaseModel.ts:85](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/characters/classes/CharacterBaseModel.ts#L85)

The color of the character.

##### Returns

`string` \| `undefined`

***

### icon

#### Get Signature

> **get** **icon**(): `string` \| `undefined`

Defined in: [src/characters/classes/CharacterBaseModel.ts:78](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/characters/classes/CharacterBaseModel.ts#L78)

The icon of the character.

##### Returns

`string` \| `undefined`

***

### name

#### Get Signature

> **get** **name**(): `string`

Defined in: [src/characters/classes/CharacterBaseModel.ts:46](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/characters/classes/CharacterBaseModel.ts#L46)

The name of the character.
If you set undefined, it will return the default name.

##### Returns

`string`

#### Set Signature

> **set** **name**(`value`): `void`

Defined in: [src/characters/classes/CharacterBaseModel.ts:49](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/characters/classes/CharacterBaseModel.ts#L49)

##### Parameters

###### value

`string` \| `undefined`

##### Returns

`void`

***

### surname

#### Get Signature

> **get** **surname**(): `string` \| `undefined`

Defined in: [src/characters/classes/CharacterBaseModel.ts:57](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/characters/classes/CharacterBaseModel.ts#L57)

The surname of the character.
If you set undefined, it will return the default surname.

##### Returns

`string` \| `undefined`

#### Set Signature

> **set** **surname**(`value`): `void`

Defined in: [src/characters/classes/CharacterBaseModel.ts:60](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/characters/classes/CharacterBaseModel.ts#L60)

##### Parameters

###### value

`string` \| `undefined`

##### Returns

`void`

## Methods

### getStorageProperty()

> **getStorageProperty**\<`T`\>(`propertyName`): `T` \| `undefined`

Defined in: [src/characters/classes/CharacterStoredClass.ts:16](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/characters/classes/CharacterStoredClass.ts#L16)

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

Defined in: [src/storage/classes/StoredClassModel.ts:43](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/storage/classes/StoredClassModel.ts#L43)

#### Parameters

##### oldCategoryId?

`string` = `...`

#### Returns

`void`

#### Inherited from

[`CharacterStoredClass`](CharacterStoredClass.md).[`migrateOldStorage`](CharacterStoredClass.md#migrateoldstorage)

***

### ~~setStorageProperty()~~

> `protected` **setStorageProperty**\<`T`\>(`propertyName`, `value`): `void`

Defined in: [src/storage/classes/StoredClassModel.ts:68](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/storage/classes/StoredClassModel.ts#L68)

#### Type Parameters

##### T

`T`

#### Parameters

##### propertyName

`string`

##### value

[`StorageElementType`](../type-aliases/StorageElementType.md)

#### Returns

`void`

#### Deprecated

Remove the type parameter, it is not needed and it is not used in the implementation.

#### Inherited from

[`CharacterStoredClass`](CharacterStoredClass.md).[`setStorageProperty`](CharacterStoredClass.md#setstorageproperty)
