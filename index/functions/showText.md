[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / showText

# Function: showText()

> **showText**(`alias`, `text`, `options?`): [`Text`](../classes/Text.md)

Defined in: [src/canvas/functions/text-utility.ts:14](https://github.com/DRincs-Productions/pixi-vn/blob/39a7ec544efdf8d6b87f5d9d47334141c222ac55/src/canvas/functions/text-utility.ts#L14)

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

```ts
let text = showText("text", "Hello World", { fontSize: 24, fill: "white" })
```
