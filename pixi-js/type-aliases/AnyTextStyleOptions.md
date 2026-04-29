[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / AnyTextStyleOptions

# Type Alias: AnyTextStyleOptions

> **AnyTextStyleOptions** = [`TextStyleOptions`](../interfaces/TextStyleOptions.md) \| [`HTMLTextStyleOptions`](../interfaces/HTMLTextStyleOptions.md)

Defined in: node\_modules/pixi.js/lib/scene/text/AbstractText.d.ts:53

A union of all text style options, including HTML, Bitmap and Canvas text style options.
This is used to allow for any text style options to be passed to a text object.

## Example

```ts
import { TextStyleOptions, HTMLTextStyleOptions } from 'pixi.js';
const styleOptions: AnyTextStyleOptions = { fontSize: 24 } as TextStyleOptions;
const htmlStyleOptions: AnyTextStyleOptions = { fontSize: '24px' } as HTMLTextStyleOptions;
```

## Standard

## See

 - TextStyleOptions
 - HTMLTextStyleOptions
