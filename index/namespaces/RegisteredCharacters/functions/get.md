[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [RegisteredCharacters](../index.md) / get

# Function: get()

> **get**\<`T`, `T2`\>(`id`): `T` \| `undefined`

Defined in: [src/characters/decorators/RegisteredCharacters.ts:20](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/characters/decorators/RegisteredCharacters.ts#L20)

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
