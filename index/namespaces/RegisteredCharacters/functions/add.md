[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [RegisteredCharacters](../index.md) / add

# Function: add()

> **add**(`character`): `void`

Defined in: [src/characters/decorators/RegisteredCharacters.ts:50](https://github.com/DRincs-Productions/pixi-vn/blob/f6c330666dca94348a19a23f7c5ebd0f203c19e3/src/characters/decorators/RegisteredCharacters.ts#L50)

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
