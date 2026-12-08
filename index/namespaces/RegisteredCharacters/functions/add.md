[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [RegisteredCharacters](../index.md) / add

# Function: add()

> **add**(...`characters`): `void`

Defined in: [src/characters/decorators/RegisteredCharacters.ts:51](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/characters/decorators/RegisteredCharacters.ts#L51)

Is a function that saves the character. If the character already exists, it will be overwritten.

## Parameters

### characters

...(`CharacterInterface` \| `CharacterInterface`[])[]

is the character(s) to save

## Returns

`void`

## Example

```ts
export const liam = new CharacterBaseModel('liam', { name: 'Liam'});
export const alice = new CharacterBaseModel('alice', { name: 'Alice'});
RegisteredCharacters.add(liam, alice);
RegisteredCharacters.add([liam, alice]);
```
