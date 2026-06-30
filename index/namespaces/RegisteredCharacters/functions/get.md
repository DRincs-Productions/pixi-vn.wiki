[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [RegisteredCharacters](../index.md) / get

# Function: get()

> **get**\<`T`, `T2`\>(`id`): `T` \| `undefined`

Defined in: [src/characters/decorators/RegisteredCharacters.ts:20](https://github.com/DRincs-Productions/pixi-vn/blob/c708d2205603d38b8ada39cda8d0abac41e9a67f/src/characters/decorators/RegisteredCharacters.ts#L20)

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
