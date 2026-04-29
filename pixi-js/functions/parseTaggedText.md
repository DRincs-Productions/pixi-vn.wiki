[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / parseTaggedText

# Function: parseTaggedText()

> **parseTaggedText**(`text`, `style`): [`TextStyleRun`](../interfaces/TextStyleRun.md)[]

Defined in: node\_modules/pixi.js/lib/scene/text/canvas/utils/parseTaggedText.d.ts:38

**`Internal`**

Parses text with tag markup into an array of styled runs.
Supports simple open/close tags like `<red>text</red>`.
Nested tags are supported via a stack - inner tags inherit from outer tags.
Unknown tags (not in tagStyles) are treated as literal text.

## Parameters

### text

`string`

The text to parse

### style

[`TextStyle`](../classes/TextStyle.md)

The base TextStyle containing tagStyles

## Returns

[`TextStyleRun`](../interfaces/TextStyleRun.md)[]

Array of TextStyleRun objects
