[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [index](../README.md) / CommonTickerProps

# Type Alias: CommonTickerProps

> **CommonTickerProps** = `object`

Defined in: [src/canvas/tickers/types/CommonTickerProps.ts:2](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/types/CommonTickerProps.ts#L2)

## Properties

### aliasToRemoveAfter?

> `optional` **aliasToRemoveAfter?**: `string`[] \| `string`

Defined in: [src/canvas/tickers/types/CommonTickerProps.ts:7](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/types/CommonTickerProps.ts#L7)

The alias to remove after the effect is done

#### Default

```ts
[]
```

***

### completeOnContinue?

> `optional` **completeOnContinue?**: `boolean`

Defined in: [src/canvas/tickers/types/CommonTickerProps.ts:31](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/types/CommonTickerProps.ts#L31)

When true, calling [()](../interfaces/NarrationManagerInterface.md#continue) forces the current content to complete before advancing to the next narrative step.

#### Default

```ts
false
```

***

### ~~forceCompleteBeforeNext?~~

> `optional` **forceCompleteBeforeNext?**: `boolean`

Defined in: [src/canvas/tickers/types/CommonTickerProps.ts:26](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/types/CommonTickerProps.ts#L26)

#### Deprecated

Use [completeOnContinue](#completeoncontinue) instead.

***

### startOnlyIfHaveTexture?

> `optional` **startOnlyIfHaveTexture?**: `boolean`

Defined in: [src/canvas/tickers/types/CommonTickerProps.ts:12](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/types/CommonTickerProps.ts#L12)

If true, the effect only starts if the canvas element have a texture

#### Default

```ts
false
```

***

### tickerAliasToResume?

> `optional` **tickerAliasToResume?**: `string`[] \| `string`

Defined in: [src/canvas/tickers/types/CommonTickerProps.ts:17](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/types/CommonTickerProps.ts#L17)

The alias to resume after the effect is done

#### Default

```ts
[]
```

***

### tickerIdToResume?

> `optional` **tickerIdToResume?**: `string`[] \| `string`

Defined in: [src/canvas/tickers/types/CommonTickerProps.ts:22](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/types/CommonTickerProps.ts#L22)

The id of the ticker to resume after the effect is done

#### Default

```ts
[]
```
