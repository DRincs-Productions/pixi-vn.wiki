[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / CharacterIdType

# Type Alias: CharacterIdType

> **CharacterIdType** = \[keyof [`PixivnCharacterIds`](../interfaces/PixivnCharacterIds.md)\] *extends* \[`never`\] ? `string` : keyof [`PixivnCharacterIds`](../interfaces/PixivnCharacterIds.md)

Defined in: [src/characters/types/CharacterIdType.ts:38](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/characters/types/CharacterIdType.ts#L38)

The type used wherever a character ID is expected (e.g. `RegisteredCharacters.get`,
`RegisteredCharacters.has`, character constructors, …).

- **Default** — resolves to `string` so that existing code that passes arbitrary strings
  continues to compile without any changes.
- **Augmented** — when [PixivnCharacterIds](../interfaces/PixivnCharacterIds.md) has been extended via
  `declare module "@drincs/pixi-vn/characters"`, this type resolves to the union of the
  declared keys, giving you compile-time safety against typos and unknown character IDs.
