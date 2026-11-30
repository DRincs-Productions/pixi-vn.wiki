[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [Game](../index.md) / onEnd

# Function: onEnd()

> **onEnd**(`value`): `void`

Defined in: [src/index.ts:515](https://github.com/DRincs-Productions/pixi-vn/blob/b450af27061cfdc46ff9f240d5c5b0f6bbcd6ee0/src/index.ts#L515)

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
