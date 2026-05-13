[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [Game](../index.md) / onNavigate

# Function: onNavigate()

> **onNavigate**(`value`): `void`

Defined in: [src/index.ts:427](https://github.com/DRincs-Productions/pixi-vn/blob/13d0bb23333eae9222039d18dd7c402a0e08b2a9/src/index.ts#L427)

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
