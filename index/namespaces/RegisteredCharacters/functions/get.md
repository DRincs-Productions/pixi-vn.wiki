[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [RegisteredCharacters](../index.md) / get

# Function: get()

> **get**\<`T`\>(`id`): `T` \| `undefined`

Defined in: [src/characters/decorators/character-decorator.ts:17](https://github.com/DRincs-Productions/pixi-vn/blob/13d0bb23333eae9222039d18dd7c402a0e08b2a9/src/characters/decorators/character-decorator.ts#L17)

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
