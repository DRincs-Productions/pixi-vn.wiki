[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [index](../README.md) / CharacterStoredClass

# Class: CharacterStoredClass

Defined in: [src/characters/classes/CharacterStoredClass.ts:5](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/characters/classes/CharacterStoredClass.ts#L5)

StoredClassModel is a abstract class that contains the methods to store a class in the game.
I suggest you extend this class to create your own stored class.

## Example

```typescript
export class CharacterBaseModel extends StoredClassModel implements CharacterBaseModelProps {
    constructor(id: string, props: CharacterBaseModelProps) {
        super("___character___", id)
        this.defaultName = props.name
        this.defaultSurname = props.surname
    }
    private defaultName: string = ""
    get name(): string {
        return this.getStorageProperty<string>("name") || this.defaultName
    }
    set name(value: string) {
        this.setStorageProperty<string>("name", value)
    }
    private defaultSurname?: string
    get surname(): string | undefined {
        return this.getStorageProperty<string>("surname") || this.defaultSurname
    }
    set surname(value: string | undefined) {
        this.setStorageProperty<string>("surname", value)
    }
}
```

## Extends

- [`StoredClassModel`](StoredClassModel.md)

## Extended by

- [`CharacterBaseModel`](CharacterBaseModel.md)

## Constructors

### Constructor

> **new CharacterStoredClass**(`id`, `emotion?`): `CharacterStoredClass`

Defined in: [src/characters/classes/CharacterStoredClass.ts:7](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/characters/classes/CharacterStoredClass.ts#L7)

#### Parameters

##### id

`string`

##### emotion?

`string` = `""`

#### Returns

`CharacterStoredClass`

#### Overrides

[`StoredClassModel`](StoredClassModel.md).[`constructor`](StoredClassModel.md#constructor)

## Properties

### id

> `readonly` **id**: `string`

Defined in: [src/storage/classes/StoredClassModel.ts:63](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/storage/classes/StoredClassModel.ts#L63)

Is id of the stored class. is unique for this class.

#### Inherited from

[`StoredClassModel`](StoredClassModel.md).[`id`](StoredClassModel.md#id)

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

#### Overrides

[`StoredClassModel`](StoredClassModel.md).[`getStorageProperty`](StoredClassModel.md#getstorageproperty)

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

[`StoredClassModel`](StoredClassModel.md).[`migrateOldStorage`](StoredClassModel.md#migrateoldstorage)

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

[`StoredClassModel`](StoredClassModel.md).[`setStorageProperty`](StoredClassModel.md#setstorageproperty)
