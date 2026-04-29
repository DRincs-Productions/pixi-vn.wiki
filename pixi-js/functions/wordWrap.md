[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / wordWrap

# Function: wordWrap()

> **wordWrap**(`text`, `style`, `canvas`, `measureTextFn`, `canBreakWordsFn`, `canBreakCharsFn`, `wordWrapSplitFn`): `string`

Defined in: node\_modules/pixi.js/lib/scene/text/canvas/utils/wordWrap.d.ts:22

**`Internal`**

Applies newlines to a string to have it optimally fit into the horizontal
bounds set by the Text object's wordWrapWidth property.

## Parameters

### text

`string`

String to apply word wrapping to

### style

[`TextStyle`](../classes/TextStyle.md)

the style to use when wrapping

### canvas

[`ICanvas`](../interfaces/ICanvas.md)

specification of the canvas to use for measuring.

### measureTextFn

[`MeasureTextFn`](../type-aliases/MeasureTextFn.md)

Function to measure text width

### canBreakWordsFn

`CanBreakWordsFn`

Function to check if words can be broken

### canBreakCharsFn

[`CanBreakCharsFn`](../type-aliases/CanBreakCharsFn.md)

Function to check if characters can be broken

### wordWrapSplitFn

[`WordWrapSplitFn`](../type-aliases/WordWrapSplitFn.md)

Function to split words into characters

## Returns

`string`

New string with new lines applied where required
