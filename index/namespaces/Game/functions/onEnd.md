[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [Game](../index.md) / onEnd

# Function: onEnd()

> **onEnd**(`value`): `void`

Defined in: [src/index.ts:308](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/index.ts#L308)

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
