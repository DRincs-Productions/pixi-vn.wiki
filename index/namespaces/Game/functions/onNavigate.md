[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [Game](../index.md) / onNavigate

# Function: onNavigate()

> **onNavigate**(`value`): `void`

Defined in: [src/index.ts:427](https://github.com/DRincs-Productions/pixi-vn/blob/1d915c6e8bd384b3c397a8f9c3b4aac9aab51c79/src/index.ts#L427)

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
