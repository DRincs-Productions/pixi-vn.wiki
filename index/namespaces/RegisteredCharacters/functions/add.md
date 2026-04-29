[**@drincs/pixi-vn**](../../../../README.md)

***

[@drincs/pixi-vn](../../../../README.md) / [index](../../../README.md) / [RegisteredCharacters](../README.md) / add

# Function: add()

> **add**(`character`): `void`

Defined in: [src/characters/decorators/character-decorator.ts:44](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/characters/decorators/character-decorator.ts#L44)

Is a function that saves the character. If the character already exists, it will be overwritten.

## Parameters

### character

`CharacterInterface` \| `CharacterInterface`[]

is the character to save

## Returns

`void`

## Example

```typescript
export const liam = new CharacterBaseModel('liam', { name: 'Liam'});
export const alice = new CharacterBaseModel('alice', { name: 'Alice'});
RegisteredCharacters.add([liam, alice]);
```
