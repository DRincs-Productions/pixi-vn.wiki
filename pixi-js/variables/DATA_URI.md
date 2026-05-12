[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [pixi-js](../index.md) / DATA\_URI

# Variable: DATA\_URI

> `const` **DATA\_URI**: `RegExp`

Defined in: node\_modules/pixi.js/lib/utils/const.d.ts:14

Regexp for data URI.
Based on: [https://github.com/ragingwind/data-uri-regex](https://github.com/ragingwind/data-uri-regex)

## Default

```ts
/(?:^data:image/([\w+]+);(?:[\w=]+|charset=[\w-]+)?(?:;base64)?,)/i
```

## Example

```ts
import { DATA_URI } from 'pixi.js';

DATA_URI.test('data:image/png;base64,foobar'); // => true
```

## Advanced
