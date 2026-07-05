[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / CommonTickerProps

# Type Alias: CommonTickerProps

> **CommonTickerProps** = `object`

Defined in: [src/canvas/tickers/types/CommonTickerProps.ts:2](https://github.com/DRincs-Productions/pixi-vn/blob/11c55b5d212c6c7eaffb12776b3f83f4d38e1ede/src/canvas/tickers/types/CommonTickerProps.ts#L2)

## Properties

### aliasToRemoveAfter?

> `optional` **aliasToRemoveAfter?**: `string`[] \| `string`

Defined in: [src/canvas/tickers/types/CommonTickerProps.ts:7](https://github.com/DRincs-Productions/pixi-vn/blob/11c55b5d212c6c7eaffb12776b3f83f4d38e1ede/src/canvas/tickers/types/CommonTickerProps.ts#L7)

An array of strings containing the aliases of the canvas components to remove after the animation completes.

#### Default

```ts
[]
```

***

### completeOnContinue?

> `optional` **completeOnContinue?**: `boolean`

Defined in: [src/canvas/tickers/types/CommonTickerProps.ts:32](https://github.com/DRincs-Productions/pixi-vn/blob/11c55b5d212c6c7eaffb12776b3f83f4d38e1ede/src/canvas/tickers/types/CommonTickerProps.ts#L32)

A boolean indicating whether the animation must complete before the next `step` of the game. If `true`, the game will force the animation to finish before proceeding.
When true, calling [()](../interfaces/NarrationManagerInterface.md#continue) forces the current content to complete before advancing to the next narrative step.

#### Default

```ts
false
```

***

### ~~forceCompleteBeforeNext?~~

> `optional` **forceCompleteBeforeNext?**: `boolean`

Defined in: [src/canvas/tickers/types/CommonTickerProps.ts:26](https://github.com/DRincs-Productions/pixi-vn/blob/11c55b5d212c6c7eaffb12776b3f83f4d38e1ede/src/canvas/tickers/types/CommonTickerProps.ts#L26)

#### Deprecated

Use [completeOnContinue](#completeoncontinue) instead.

***

### startOnlyIfHaveTexture?

> `optional` **startOnlyIfHaveTexture?**: `boolean`

Defined in: [src/canvas/tickers/types/CommonTickerProps.ts:12](https://github.com/DRincs-Productions/pixi-vn/blob/11c55b5d212c6c7eaffb12776b3f83f4d38e1ede/src/canvas/tickers/types/CommonTickerProps.ts#L12)

If true, the effect only starts if the canvas element have a texture

#### Default

```ts
false
```

***

### tickerAliasToResume?

> `optional` **tickerAliasToResume?**: `string`[] \| `string`

Defined in: [src/canvas/tickers/types/CommonTickerProps.ts:17](https://github.com/DRincs-Productions/pixi-vn/blob/11c55b5d212c6c7eaffb12776b3f83f4d38e1ede/src/canvas/tickers/types/CommonTickerProps.ts#L17)

If you want to resume tickers that were previously paused, provide the aliases of the canvas components whose tickers should be resumed.

#### Default

```ts
[]
```

***

### tickerIdToResume?

> `optional` **tickerIdToResume?**: `string`[] \| `string`

Defined in: [src/canvas/tickers/types/CommonTickerProps.ts:22](https://github.com/DRincs-Productions/pixi-vn/blob/11c55b5d212c6c7eaffb12776b3f83f4d38e1ede/src/canvas/tickers/types/CommonTickerProps.ts#L22)

A string containing the ticker ID to resume after the animation completes.

#### Default

```ts
[]
```
