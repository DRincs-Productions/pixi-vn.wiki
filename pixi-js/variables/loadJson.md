[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / loadJson

# Variable: loadJson

> `const` **loadJson**: `object`

Defined in: node\_modules/pixi.js/lib/assets/loader/parsers/loadJson.d.ts:8

A simple loader plugin for loading json data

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

> **load**\<`T`\>(`url`): `Promise`\<`T`\>

#### Type Parameters

##### T

`T`

#### Parameters

##### url

`string`

#### Returns

`Promise`\<`T`\>

### test()

> **test**(`url`): `boolean`

#### Parameters

##### url

`string`

#### Returns

`boolean`

## Advanced
