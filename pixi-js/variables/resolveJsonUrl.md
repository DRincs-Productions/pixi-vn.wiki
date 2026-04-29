[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / resolveJsonUrl

# Variable: resolveJsonUrl

> `const` **resolveJsonUrl**: `object`

Defined in: node\_modules/pixi.js/lib/assets/resolver/parsers/resolveJsonUrl.d.ts:8

**`Internal`**

A parser that will resolve a json urls resolution for spritesheets
e.g. `assets/spritesheet@1x.json`

## Type Declaration

### extension

> **extension**: `object`

#### extension.name

> **name**: `string`

#### extension.priority

> **priority**: `number`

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

> **test**: (`value`) => `boolean`

#### Parameters

##### value

`string`

#### Returns

`boolean`
