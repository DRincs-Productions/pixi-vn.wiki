[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [RegisteredCharacters](../index.md) / get

# Function: get()

> **get**\<`T`\>(`id`): `T` \| `undefined`

Defined in: [src/characters/decorators/character-decorator.ts:17](https://github.com/DRincs-Productions/pixi-vn/blob/5e0d54c95bb348c9641872531a9c74bf6144c042/src/characters/decorators/character-decorator.ts#L17)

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
