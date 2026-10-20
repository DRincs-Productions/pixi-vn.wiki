[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [Game](../index.md) / onEnd

# Function: onEnd()

> **onEnd**(`value`): `void`

Defined in: [src/index.ts:330](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/index.ts#L330)

Function to be executed at the end of the game. It should be set in the game initialization.

## Parameters

### value

[`StepLabelType`](../../../type-aliases/StepLabelType.md)

## Returns

`void`

## Example

```ts
Game.onEnd(async (props) => {
   props.navigate("/end")
})
```
