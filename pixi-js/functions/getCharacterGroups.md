[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / getCharacterGroups

# Function: getCharacterGroups()

> **getCharacterGroups**(`token`, `breakWords`, `splitFn`, `canBreakCharsFn`): `string`[]

Defined in: node\_modules/pixi.js/lib/scene/text/canvas/utils/textTokenization.d.ts:128

**`Internal`**

Splits a token into character groups that should not be broken apart.
Adjacent characters that can't be broken are combined into single groups.

## Parameters

### token

`string`

The token to split

### breakWords

`boolean`

Whether word breaking is enabled

### splitFn

(`s`) => `string`[]

Function to split token into characters (default: grapheme segmenter)

### canBreakCharsFn

(`char`, `nextChar`, `token`, `index`, `breakWords`) => `boolean`

Function to check if chars can be broken

## Returns

`string`[]

Array of character groups
