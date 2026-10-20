[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / PixivnBundleIds

# Interface: PixivnBundleIds

Defined in: [src/canvas/types/BundleIdType.ts:26](https://github.com/DRincs-Productions/pixi-vn/blob/febe30b69b05960b9b53c55c6afceea002ea5c27/src/canvas/types/BundleIdType.ts#L26)

An empty interface that can be augmented via `declare module '@drincs/pixi-vn/canvas'`
to constrain the set of valid asset bundle names to a known union of string literals.

When this interface has no keys (the default), [BundleIdType](../type-aliases/BundleIdType.md) resolves to `string`,
preserving full backwards compatibility. Once you augment it, [BundleIdType](../type-aliases/BundleIdType.md) becomes
the union of the declared keys and the compiler will reject any unknown bundle name.

The augmentation is typically written into an auto-generated declaration file by the
Vite plugin (see the `assetsManifest` option of `vitePluginPixivn`), but it can
also be written by hand.

## Example

```ts
// pixi-vn.gen.d.ts  (auto-generated — do not edit manually)
declare module "@drincs/pixi-vn/canvas" {
    interface PixivnBundleIds {
        main: never;
        ui: never;
    }
}
export {};
```
