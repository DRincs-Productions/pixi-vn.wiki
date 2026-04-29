[**@drincs/pixi-vn**](../../../../README.md)

***

[@drincs/pixi-vn](../../../../README.md) / [index](../../../README.md) / [RegisteredCharacters](../README.md) / get

# Function: get()

> **get**\<`T`\>(`id`): `T` \| `undefined`

Defined in: [src/characters/decorators/character-decorator.ts:17](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/characters/decorators/character-decorator.ts#L17)

is a function that returns the character by the id

## Type Parameters

### T

`T` = `CharacterInterface`

## Parameters

### id

`string`

is the id of the character

## Returns

`T` \| `undefined`

the character

## Example

```typescript
const liam = RegisteredCharacters.get('liam');
```
