[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / LabelIdType

# Type Alias: LabelIdType

> **LabelIdType** = \[keyof [`PixivnLabelIds`](../interfaces/PixivnLabelIds.md)\] *extends* \[`never`\] ? `string` : keyof [`PixivnLabelIds`](../interfaces/PixivnLabelIds.md)

Defined in: [src/narration/types/LabelIdType.ts:38](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/narration/types/LabelIdType.ts#L38)

The type used wherever a label ID is expected (e.g. `narration.call`, `narration.jump`,
`newLabel`, choice options, …).

- **Default** — resolves to `string` so that existing code that passes arbitrary strings
  continues to compile without any changes.
- **Augmented** — when [PixivnLabelIds](../interfaces/PixivnLabelIds.md) has been extended via
  `declare module "@drincs/pixi-vn/narration"`, this type resolves to the union of the
  declared keys, giving you compile-time safety against typos and unknown label IDs.
