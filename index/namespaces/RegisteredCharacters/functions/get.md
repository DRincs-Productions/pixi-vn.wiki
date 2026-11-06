[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [RegisteredCharacters](../index.md) / get

# Function: get()

> **get**\<`T`, `T2`\>(`id`): `T` \| `undefined`

Defined in: [src/characters/decorators/RegisteredCharacters.ts:20](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/characters/decorators/RegisteredCharacters.ts#L20)

is a function that returns the character by the id

## Type Parameters

### T

`T` = `CharacterInterface`

### T2

`T2` *extends* `string` = `string`

## Parameters

### id

`T2`

is the id of the character

## Returns

`T` \| `undefined`

the character

## Example

```ts
const liam = RegisteredCharacters.get('liam');
```
