[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / measureTaggedText

# Function: measureTaggedText()

> **measureTaggedText**(`text`, `style`, `wordWrap`, `context`, `measureTextFn`, `wrapMeasureTextFn`, `measureFontFn`, `canBreakCharsFn`, `wordWrapSplitFn`): `TaggedMeasurementResult`

Defined in: node\_modules/pixi.js/lib/scene/text/canvas/utils/measureTaggedText.d.ts:64

**`Internal`**

Measures tagged text with multiple styles.
Handles per-run font measurement and per-line metrics.

## Parameters

### text

`string`

The tagged text to measure

### style

[`TextStyle`](../classes/TextStyle.md)

The base text style containing tagStyles

### wordWrap

`boolean`

Whether to apply word wrapping

### context

[`ICanvasRenderingContext2D`](../interfaces/ICanvasRenderingContext2D.md)

The canvas 2D context

### measureTextFn

[`MeasureTextFn`](../type-aliases/MeasureTextFn.md)

Function to measure text width (includes bounding box)

### wrapMeasureTextFn

[`MeasureTextFn`](../type-aliases/MeasureTextFn.md)

Function to measure advance width only (for word wrap line-fitting)

### measureFontFn

`MeasureFontFn`

Function to measure font metrics

### canBreakCharsFn

[`CanBreakCharsFn`](../type-aliases/CanBreakCharsFn.md)

Function to check if characters can be broken

### wordWrapSplitFn

[`WordWrapSplitFn`](../type-aliases/WordWrapSplitFn.md)

Function to split words into characters

## Returns

`TaggedMeasurementResult`

TaggedMeasurementResult with all measurement data
