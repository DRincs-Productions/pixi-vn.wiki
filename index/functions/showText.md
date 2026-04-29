[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [index](../README.md) / showText

# Function: showText()

> **showText**(`alias`, `text`, `options?`): [`Text`](../classes/Text.md)

Defined in: [src/canvas/functions/text-utility.ts:14](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/functions/text-utility.ts#L14)

Add and show a text in the canvas.

## Parameters

### alias

`string`

The unique alias of the text. You can use this alias to refer to this text.

### text

`string`

### options?

`Omit`\<[`TextOptions`](../interfaces/TextOptions.md), `"text"`\>

The options of the text.

## Returns

[`Text`](../classes/Text.md)

A promise that is resolved when the text is loaded.

## Example

```typescript
let text = showText("text", "Hello World", { fontSize: 24, fill: "white" })
```
