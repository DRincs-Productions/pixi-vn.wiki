[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / ColorType

# Type Alias: ColorType

> **ColorType** = `string` \| `number` \| `number`[] \| [`RgbColorType`](../interfaces/RgbColorType.md) \| [`RgbaColorType`](../interfaces/RgbaColorType.md) \| [`HslColorType`](../interfaces/HslColorType.md) \| [`HslaColorType`](../interfaces/HslaColorType.md) \| [`HsvColorType`](../interfaces/HsvColorType.md) \| [`HsvaColorType`](../interfaces/HsvaColorType.md)

Defined in: [src/canvas/types/ColorType.ts:39](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/canvas/types/ColorType.ts#L39)

A color, accepted wherever Pixi'VN takes one (e.g. [FlashInOutProps.color](../interfaces/FlashInOutProps.md#color)): a hex number
(`0xff0000`), a CSS-style string (`"#f00"`, `"red"`, `"rgb(255, 0, 0)"`, ...), an `[r, g, b]`/
`[r, g, b, a]` array, or one of the plain RGB(A)/HSL(A)/HSV(A) object shapes above.

This is a JSON-serializable subset of `pixi.js`'s own `ColorSource` (which every value here is
still assignable to, so it can be passed straight into `Graphics.fill()`/`tint`/etc. unchanged) -
deliberately excluding `Float32Array`/`Uint8Array`/`Uint8ClampedArray` (which survive a
`JSON.stringify`/`JSON.parse` round-trip but lose their typed-array-ness, coming back as a plain
`{0: r, 1: g, ...}` object) and PixiJS's own `Color` class instance (not serializable at all). Both
would break `createExportableElement()` (ticker args, saved game state, ...) the same way a live
`Filter`/callback reference did elsewhere in the codebase.
