[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / BundleIdType

# Type Alias: BundleIdType

> **BundleIdType** = \[keyof [`PixivnBundleIds`](../interfaces/PixivnBundleIds.md)\] *extends* \[`never`\] ? `string` : keyof [`PixivnBundleIds`](../interfaces/PixivnBundleIds.md)

Defined in: [src/canvas/types/BundleIdType.ts:37](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/types/BundleIdType.ts#L37)

The type used wherever an asset bundle name is expected (e.g. `Assets.loadBundle`).

- **Default** — resolves to `string` so that existing code that passes arbitrary strings
  continues to compile without any changes.
- **Augmented** — when [PixivnBundleIds](../interfaces/PixivnBundleIds.md) has been extended via
  `declare module "@drincs/pixi-vn/canvas"`, this type resolves to the union of the
  declared keys, giving you compile-time safety against typos and unknown bundle names.
