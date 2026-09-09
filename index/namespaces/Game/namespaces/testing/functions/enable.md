[**@drincs/pixi-vn**](../../../../../../index.md)

***

[@drincs/pixi-vn](../../../../../../modules.md) / [index](../../../../../index.md) / [Game](../../../index.md) / [testing](../index.md) / enable

# Function: enable()

> **enable**\<`T`\>(`options?`): [`GameTestingAPI`](../interfaces/GameTestingAPI.md)\<`T`\>

Defined in: [src/index.ts:610](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/index.ts#L610)

Enables the testing API: builds it, attaches it to `window[windowKey]` (default
`"pixiVN"`), and returns it. Calling this again replaces the previous session.

## Type Parameters

### T

`T` *extends* `object` = \{ \}

## Parameters

### options?

#### windowKey?

`string`

The property name to attach the API under on `window`.

## Returns

[`GameTestingAPI`](../interfaces/GameTestingAPI.md)\<`T`\>

## Default

```ts
"pixiVN"
```
