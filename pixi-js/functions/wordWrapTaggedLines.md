[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / wordWrapTaggedLines

# Function: wordWrapTaggedLines()

> **wordWrapTaggedLines**(`runsByLine`, `style`, `context`, `measureTextFn`, `canBreakCharsFn`, `wordWrapSplitFn`): [`TextStyleRun`](../interfaces/TextStyleRun.md)[][]

Defined in: node\_modules/pixi.js/lib/scene/text/canvas/utils/measureTaggedText.d.ts:77

**`Internal`**

Applies word wrapping to tagged text lines.
Breaks runs at word boundaries while maintaining style information.

## Parameters

### runsByLine

[`TextStyleRun`](../interfaces/TextStyleRun.md)[][]

Array of run arrays, one per line

### style

[`TextStyle`](../classes/TextStyle.md)

The base text style

### context

[`ICanvasRenderingContext2D`](../interfaces/ICanvasRenderingContext2D.md)

The canvas 2D context

### measureTextFn

[`MeasureTextFn`](../type-aliases/MeasureTextFn.md)

Function to measure text width

### canBreakCharsFn

[`CanBreakCharsFn`](../type-aliases/CanBreakCharsFn.md)

Function to check if characters can be broken

### wordWrapSplitFn

[`WordWrapSplitFn`](../type-aliases/WordWrapSplitFn.md)

Function to split words into characters

## Returns

[`TextStyleRun`](../interfaces/TextStyleRun.md)[][]

New runsByLine array with word wrap applied
