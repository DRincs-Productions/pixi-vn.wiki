[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / canvasTextSplit

# Function: canvasTextSplit()

> **canvasTextSplit**(`options`): [`TextSplitOutput`](../interfaces/TextSplitOutput.md)\<[`Text`](../classes/Text.md)\>

Defined in: node\_modules/pixi.js/lib/scene/text/utils/canvasTextSplit.d.ts:15

**`Internal`**

Splits a Text object into segments based on the text's layout and style,
and adds these segments as individual Text objects to a specified container.

This function handles word wrapping, alignment, and letter spacing,
ensuring that each segment is rendered correctly according to the original text's style.
It uses the CanvasTextMetrics to measure text dimensions and segment the text into lines.

## Parameters

### options

`Pick`\<[`SplitOptions`](../interfaces/SplitOptions.md), `"text"` \| `"style"`\> & `object`

Configuration options for the text split operation.

## Returns

[`TextSplitOutput`](../interfaces/TextSplitOutput.md)\<[`Text`](../classes/Text.md)\>

An array of Text objects representing the split segments.
