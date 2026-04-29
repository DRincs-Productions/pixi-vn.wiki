[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [index](../README.md) / CanvasGameState

# Interface: CanvasGameState

Defined in: [src/canvas/interfaces/CanvasGameState.ts:6](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/interfaces/CanvasGameState.ts#L6)

Interface exported canvas

## Properties

### ~~elementAliasesOrder~~

> **elementAliasesOrder**: `string`[]

Defined in: [src/canvas/interfaces/CanvasGameState.ts:14](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/interfaces/CanvasGameState.ts#L14)

#### Deprecated

***

### elements

> **elements**: `object`

Defined in: [src/canvas/interfaces/CanvasGameState.ts:9](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/interfaces/CanvasGameState.ts#L9)

#### Index Signature

\[`alias`: `string`\]: [`CanvasBaseItemMemory`](CanvasBaseItemMemory.md)

***

### stage

> **stage**: `Partial`\<[`ContainerMemory`](ContainerMemory.md)\>

Defined in: [src/canvas/interfaces/CanvasGameState.ts:10](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/interfaces/CanvasGameState.ts#L10)

***

### tickers

> **tickers**: `object`

Defined in: [src/canvas/interfaces/CanvasGameState.ts:7](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/interfaces/CanvasGameState.ts#L7)

#### Index Signature

\[`id`: `string`\]: [`TickerHistory`](TickerHistory.md)\<`any`\>

***

### tickersSteps

> **tickersSteps**: `object`

Defined in: [src/canvas/interfaces/CanvasGameState.ts:8](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/interfaces/CanvasGameState.ts#L8)

#### Index Signature

\[`alias`: `string`\]: `object`

***

### tickersToCompleteOnStepEnd

> **tickersToCompleteOnStepEnd**: `object`

Defined in: [src/canvas/interfaces/CanvasGameState.ts:15](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/interfaces/CanvasGameState.ts#L15)

#### stepAlias

> **stepAlias**: `object`[]

#### tikersIds

> **tikersIds**: `object`[]
