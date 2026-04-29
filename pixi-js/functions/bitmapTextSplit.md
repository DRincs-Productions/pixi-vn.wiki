[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / bitmapTextSplit

# Function: bitmapTextSplit()

> **bitmapTextSplit**(`options`): [`TextSplitOutput`](../interfaces/TextSplitOutput.md)\<[`BitmapText`](../classes/BitmapText.md)\>

Defined in: node\_modules/pixi.js/lib/scene/text-bitmap/utils/bitmapTextSplit.d.ts:14

**`Internal`**

Splits a Text object into segments based on the text's layout and style,
and adds these segments as individual Text objects to a specified container.

This function handles word wrapping, alignment, and letter spacing,
ensuring that each segment is rendered correctly according to the original text's style.

## Parameters

### options

`Pick`\<[`SplitOptions`](../interfaces/SplitOptions.md), `"text"` \| `"style"`\> & `object`

Configuration options for the text split operation.

## Returns

[`TextSplitOutput`](../interfaces/TextSplitOutput.md)\<[`BitmapText`](../classes/BitmapText.md)\>

An array of Text objects representing the split segments.
