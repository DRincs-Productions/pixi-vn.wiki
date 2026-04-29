[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / resolveTextureUrl

# Variable: resolveTextureUrl

> `const` **resolveTextureUrl**: `object`

Defined in: node\_modules/pixi.js/lib/assets/resolver/parsers/resolveTextureUrl.d.ts:7

**`Internal`**

A parser that will resolve a texture url

## Type Declaration

### extension

> **extension**: `object`

#### extension.name

> **name**: `string`

#### extension.type

> **type**: [`ResolveParser`](../enumerations/ExtensionType.md#resolveparser)

### parse

> **parse**: (`value`) => `object`

#### Parameters

##### value

`string`

#### Returns

`object`

##### format

> **format**: `string`

##### resolution

> **resolution**: `number`

##### src

> **src**: `string`

### test

> **test**: (`url`, `resolvedAsset?`, `loader?`) => `boolean`

#### Parameters

##### url

`string`

##### resolvedAsset?

[`ResolvedAsset`](../interfaces/ResolvedAsset.md)

##### loader?

[`Loader`](../classes/Loader.md)

#### Returns

`boolean`
