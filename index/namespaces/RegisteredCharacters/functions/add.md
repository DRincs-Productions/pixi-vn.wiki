[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [RegisteredCharacters](../index.md) / add

# Function: add()

> **add**(`character`): `void`

Defined in: [src/characters/decorators/character-decorator.ts:44](https://github.com/DRincs-Productions/pixi-vn/blob/f23b19de5082f4b4e25f9d3eca6e269b8cca5408/src/characters/decorators/character-decorator.ts#L44)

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
