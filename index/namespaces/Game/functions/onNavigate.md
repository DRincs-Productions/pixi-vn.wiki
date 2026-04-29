[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../index.md) / [index](../../../index.md) / [Game](../index.md) / onNavigate

# Function: onNavigate()

> **onNavigate**(`value`): `void`

Defined in: [src/index.ts:427](https://github.com/DRincs-Productions/pixi-vn/blob/ed26ba365faaaa79122cf1967226d30e2adc2ddb/src/index.ts#L427)

Function to be executed when navigation is requested.

## Parameters

### value

(`path`) => `void` \| `Promise`\<`void`\>

## Returns

`void`

## Example

```typescript
Game.onNavigate(async (path) => {
   // custom navigation logic
   window.history.pushState({}, "title", path)
})
```
