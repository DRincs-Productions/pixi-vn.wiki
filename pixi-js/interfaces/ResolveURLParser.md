[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / ResolveURLParser

# Interface: ResolveURLParser

Defined in: node\_modules/pixi.js/lib/assets/resolver/types.d.ts:20

Format for url parser, will test a string and if it pass will then parse it, turning it into an ResolvedAsset

## Advanced

## Properties

### config?

> `optional` **config?**: `Record`\<`string`, `any`\>

Defined in: node\_modules/pixi.js/lib/assets/resolver/types.d.ts:23

A config to adjust the parser

***

### extension?

> `optional` **extension?**: [`ExtensionMetadata`](../type-aliases/ExtensionMetadata.md)

Defined in: node\_modules/pixi.js/lib/assets/resolver/types.d.ts:21

***

### parse

> **parse**: (`value`) => [`ResolvedAsset`](ResolvedAsset.md)\<`any`\> & `object`

Defined in: node\_modules/pixi.js/lib/assets/resolver/types.d.ts:27

the function that will convert the url into an object

#### Parameters

##### value

`string`

#### Returns

[`ResolvedAsset`](ResolvedAsset.md)\<`any`\> & `object`

***

### test

> **test**: (`url`) => `boolean`

Defined in: node\_modules/pixi.js/lib/assets/resolver/types.d.ts:25

the test to perform on the url to determine if it should be parsed

#### Parameters

##### url

`string`

#### Returns

`boolean`
