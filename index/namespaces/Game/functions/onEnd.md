[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [Game](../index.md) / onEnd

# Function: onEnd()

> **onEnd**(`value`): `void`

Defined in: [src/index.ts:445](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/index.ts#L445)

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
