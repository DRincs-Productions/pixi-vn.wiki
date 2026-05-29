[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [RegisteredCharacters](../index.md) / add

# Function: add()

> **add**(`character`): `void`

Defined in: [src/characters/decorators/character-decorator.ts:44](https://github.com/DRincs-Productions/pixi-vn/blob/1d915c6e8bd384b3c397a8f9c3b4aac9aab51c79/src/characters/decorators/character-decorator.ts#L44)

Is a function that saves the character. If the character already exists, it will be overwritten.

## Parameters

### character

`CharacterInterface` \| `CharacterInterface`[]

is the character to save

## Returns

`void`

## Example

```ts
export const liam = new CharacterBaseModel('liam', { name: 'Liam'});
export const alice = new CharacterBaseModel('alice', { name: 'Alice'});
RegisteredCharacters.add([liam, alice]);
```
