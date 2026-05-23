[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / CharacterStoredClass

# Class: CharacterStoredClass

Defined in: [src/characters/classes/CharacterStoredClass.ts:5](https://github.com/DRincs-Productions/pixi-vn/blob/5e0d54c95bb348c9641872531a9c74bf6144c042/src/characters/classes/CharacterStoredClass.ts#L5)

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
    readonly defaultName: string = ""
    get name(): string {
        return this.getStorageProperty<string>("name") || this.defaultName
    }
    set name(value: string) {
        this.setStorageProperty("name", value)
    }
    readonly defaultSurname?: string
    get surname(): string | undefined {
        return this.getStorageProperty<string>("surname") || this.defaultSurname
    }
    set surname(value: string | undefined) {
        this.setStorageProperty("surname", value)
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

Defined in: [src/characters/classes/CharacterStoredClass.ts:7](https://github.com/DRincs-Productions/pixi-vn/blob/5e0d54c95bb348c9641872531a9c74bf6144c042/src/characters/classes/CharacterStoredClass.ts#L7)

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

Defined in: [src/storage/classes/StoredClassModel.ts:63](https://github.com/DRincs-Productions/pixi-vn/blob/5e0d54c95bb348c9641872531a9c74bf6144c042/src/storage/classes/StoredClassModel.ts#L63)

Is id of the stored class. is unique for this class.

#### Inherited from

[`StoredClassModel`](StoredClassModel.md).[`id`](StoredClassModel.md#id)

## Methods

### getStorageProperty()

> **getStorageProperty**\<`T`\>(`propertyName`): `T` \| `undefined`

Defined in: [src/characters/classes/CharacterStoredClass.ts:16](https://github.com/DRincs-Productions/pixi-vn/blob/5e0d54c95bb348c9641872531a9c74bf6144c042/src/characters/classes/CharacterStoredClass.ts#L16)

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

Defined in: [src/storage/classes/StoredClassModel.ts:43](https://github.com/DRincs-Productions/pixi-vn/blob/5e0d54c95bb348c9641872531a9c74bf6144c042/src/storage/classes/StoredClassModel.ts#L43)

#### Parameters

##### oldCategoryId?

`string` = `...`

#### Returns

`void`

#### Inherited from

[`StoredClassModel`](StoredClassModel.md).[`migrateOldStorage`](StoredClassModel.md#migrateoldstorage)

***

### setStorageProperty()

> `protected` **setStorageProperty**\<`T`\>(`propertyName`, `value`): `void`

Defined in: [src/storage/classes/StoredClassModel.ts:71](https://github.com/DRincs-Productions/pixi-vn/blob/5e0d54c95bb348c9641872531a9c74bf6144c042/src/storage/classes/StoredClassModel.ts#L71)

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

[`StoredClassModel`](StoredClassModel.md).[`setStorageProperty`](StoredClassModel.md#setstorageproperty)
