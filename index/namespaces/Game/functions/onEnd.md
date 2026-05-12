[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [Game](../index.md) / onEnd

# Function: onEnd()

> **onEnd**(`value`): `void`

Defined in: [src/index.ts:317](https://github.com/DRincs-Productions/pixi-vn/blob/1244ac092e06db2eea6c8d6fd31eb6102fbfa582/src/index.ts#L317)

Function to be executed at the end of the game. It should be set in the game initialization.

## Parameters

### value

[`StepLabelType`](../../../type-aliases/StepLabelType.md)

## Returns

`void`

## Example

```typescript
Game.onEnd(async (props) => {
   props.navigate("/end")
})
```
