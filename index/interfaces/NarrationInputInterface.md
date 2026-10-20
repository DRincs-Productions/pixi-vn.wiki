[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / NarrationInputInterface

# Interface: NarrationInputInterface

Defined in: [src/narration/interfaces/NarrationInputInterface.ts:4](https://github.com/DRincs-Productions/pixi-vn/blob/febe30b69b05960b9b53c55c6afceea002ea5c27/src/narration/interfaces/NarrationInputInterface.ts#L4)

## Properties

### isRequired

> `readonly` **isRequired**: `boolean`

Defined in: [src/narration/interfaces/NarrationInputInterface.ts:12](https://github.com/DRincs-Productions/pixi-vn/blob/febe30b69b05960b9b53c55c6afceea002ea5c27/src/narration/interfaces/NarrationInputInterface.ts#L12)

If true, the player must enter a value.

***

### type

> `readonly` **type**: `string` \| `undefined`

Defined in: [src/narration/interfaces/NarrationInputInterface.ts:16](https://github.com/DRincs-Productions/pixi-vn/blob/febe30b69b05960b9b53c55c6afceea002ea5c27/src/narration/interfaces/NarrationInputInterface.ts#L16)

Returns the type of input prompt requested.

***

### value

> **value**: [`StorageElementType`](../type-aliases/StorageElementType.md)

Defined in: [src/narration/interfaces/NarrationInputInterface.ts:8](https://github.com/DRincs-Productions/pixi-vn/blob/febe30b69b05960b9b53c55c6afceea002ea5c27/src/narration/interfaces/NarrationInputInterface.ts#L8)

The input value to be inserted by the player.

## Methods

### removeRequest()

> **removeRequest**(): `void`

Defined in: [src/narration/interfaces/NarrationInputInterface.ts:26](https://github.com/DRincs-Productions/pixi-vn/blob/febe30b69b05960b9b53c55c6afceea002ea5c27/src/narration/interfaces/NarrationInputInterface.ts#L26)

Remove the input request.

#### Returns

`void`

***

### request()

> **request**(`info?`, `defaultValue?`): `void`

Defined in: [src/narration/interfaces/NarrationInputInterface.ts:22](https://github.com/DRincs-Productions/pixi-vn/blob/febe30b69b05960b9b53c55c6afceea002ea5c27/src/narration/interfaces/NarrationInputInterface.ts#L22)

Returns `true` if the player must enter a value.

#### Parameters

##### info?

`Omit`\<[`InputInfo`](../type-aliases/InputInfo.md), `"isRequired"`\>

The input value to be inserted by the player.

##### defaultValue?

[`StorageElementType`](../type-aliases/StorageElementType.md)

The default value to be inserted.

#### Returns

`void`
