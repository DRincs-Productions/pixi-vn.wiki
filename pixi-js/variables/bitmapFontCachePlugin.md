[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / bitmapFontCachePlugin

# Variable: bitmapFontCachePlugin

> `const` **bitmapFontCachePlugin**: `object`

Defined in: node\_modules/pixi.js/lib/scene/text-bitmap/asset/loadBitmapFont.d.ts:11

**`Internal`**

simple loader plugin for loading in bitmap fonts!

## Type Declaration

### extension

> **extension**: `object`

#### extension.name

> **name**: `string`

#### extension.type

> **type**: [`CacheParser`](../enumerations/ExtensionType.md#cacheparser)

### test

> **test**: (`asset`) => `boolean`

#### Parameters

##### asset

[`BitmapFont`](../classes/BitmapFont.md)

#### Returns

`boolean`

### getCacheableAssets()

> **getCacheableAssets**(`keys`, `asset`): `Record`\<`string`, [`BitmapFont`](../classes/BitmapFont.md)\>

#### Parameters

##### keys

`string`[]

##### asset

[`BitmapFont`](../classes/BitmapFont.md)

#### Returns

`Record`\<`string`, [`BitmapFont`](../classes/BitmapFont.md)\>
