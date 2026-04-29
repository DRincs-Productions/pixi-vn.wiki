[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / getFillInstructionData

# Function: getFillInstructionData()

> **getFillInstructionData**(`context`, `index?`): `object`

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/svg/utils/fillOperations.d.ts:20

**`Internal`**

Gets fill instruction data from a graphics context.

## Parameters

### context

[`GraphicsContext`](../classes/GraphicsContext.md)

The graphics context

### index?

`number`

Index of the fill instruction (default: 0)

## Returns

`object`

The fill instruction data

### hole?

> `optional` **hole?**: [`GraphicsPath`](../classes/GraphicsPath.md)

### path

> **path**: [`GraphicsPath`](../classes/GraphicsPath.md)

### style

> **style**: [`ConvertedFillStyle`](../interfaces/ConvertedFillStyle.md)

## Throws

Error if instruction at index is not a fill instruction
