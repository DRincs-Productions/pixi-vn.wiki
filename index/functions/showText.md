[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / showText

# Function: showText()

> **showText**(`alias`, `text`, `options?`): [`Text`](../classes/Text.md)

Defined in: [src/canvas/functions/text-utility.ts:14](https://github.com/DRincs-Productions/pixi-vn/blob/5fbc7900f9e0a0c0af061a2b8122cc78ed3425f1/src/canvas/functions/text-utility.ts#L14)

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

This function returns an [Text](../classes/Text.md) that you can use to manipulate the component.

## Example

```ts
let text = showText("text", "Hello World", { fontSize: 24, fill: "white" })
```
