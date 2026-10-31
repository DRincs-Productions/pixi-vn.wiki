[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [Game](../index.md) / onNavigate

# Function: onNavigate()

> **onNavigate**(`value`): `void`

Defined in: [src/index.ts:607](https://github.com/DRincs-Productions/pixi-vn/blob/43f6f577a2dc95416c95d399f3371b5dbd45ca70/src/index.ts#L607)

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
