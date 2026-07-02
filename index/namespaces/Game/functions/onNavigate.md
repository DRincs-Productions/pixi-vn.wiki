[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [Game](../index.md) / onNavigate

# Function: onNavigate()

> **onNavigate**(`value`): `void`

Defined in: [src/index.ts:427](https://github.com/DRincs-Productions/pixi-vn/blob/a12416379d7410c5c0b8d3192fb8a6bcfd036107/src/index.ts#L427)

Function to be executed when navigation is requested.

## Parameters

### value

(`path`) => `void` \| `Promise`\<`void`\>

## Returns

`void`

## Example

```ts
Game.onNavigate(async (path) => {
   // custom navigation logic
   window.history.pushState({}, "title", path)
})
```
