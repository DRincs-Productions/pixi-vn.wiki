[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / loadWebFont

# Variable: loadWebFont

> `const` **loadWebFont**: `object`

Defined in: node\_modules/pixi.js/lib/assets/loader/parsers/loadWebFont.d.ts:67

A loader plugin for handling web fonts

## Type Declaration

### extension

> **extension**: `object`

#### extension.priority

> **priority**: [`LoaderParserPriority`](../enumerations/LoaderParserPriority.md)

#### extension.type

> **type**: [`LoadParser`](../enumerations/ExtensionType.md#loadparser)

### id

> **id**: `string`

### name

> **name**: `string`

used for deprecation purposes

### load()

> **load**\<`T`\>(`url`, `options?`): `Promise`\<`FontFace` \| `FontFace`[]\>

#### Type Parameters

##### T

`T`

#### Parameters

##### url

`string`

##### options?

[`ResolvedAsset`](../interfaces/ResolvedAsset.md)\<[`LoadFontData`](../type-aliases/LoadFontData.md)\>

#### Returns

`Promise`\<`FontFace` \| `FontFace`[]\>

### test()

> **test**(`url`): `boolean`

#### Parameters

##### url

`string`

#### Returns

`boolean`

### unload()

> **unload**(`font`): `void`

#### Parameters

##### font

`FontFace` \| `FontFace`[]

#### Returns

`void`

## Example

```ts
import { Assets } from 'pixi.js';

Assets.load({
  alias: 'font',
  src: 'fonts/titan-one.woff',
  data: {
    family: 'Titan One',
    weights: ['normal', 'bold'],
  }
})
```

## Advanced
