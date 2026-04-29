[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / createStringVariations

# Function: createStringVariations()

> **createStringVariations**(`string`): `string`[]

Defined in: node\_modules/pixi.js/lib/assets/utils/createStringVariations.d.ts:9

**`Internal`**

Creates a list of all possible combinations of the given strings.

## Parameters

### string

`string`

The string to process

## Returns

`string`[]

## Example

```ts
const out2 = createStringVariations('name is {chicken,wolf,sheep}');
console.log(out2); // [ 'name is chicken', 'name is wolf', 'name is sheep' ]
```
