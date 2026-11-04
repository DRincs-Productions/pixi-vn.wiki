[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / CanvasGameState

# Interface: CanvasGameState

Defined in: [src/canvas/interfaces/CanvasGameState.ts:6](https://github.com/DRincs-Productions/pixi-vn/blob/0076fe81aecc7b42558398e9407df9c016a655a5/src/canvas/interfaces/CanvasGameState.ts#L6)

Interface exported canvas

## Properties

### ~~elementAliasesOrder~~

> **elementAliasesOrder**: `string`[]

Defined in: [src/canvas/interfaces/CanvasGameState.ts:14](https://github.com/DRincs-Productions/pixi-vn/blob/0076fe81aecc7b42558398e9407df9c016a655a5/src/canvas/interfaces/CanvasGameState.ts#L14)

#### Deprecated

***

### elements

> **elements**: `object`

Defined in: [src/canvas/interfaces/CanvasGameState.ts:9](https://github.com/DRincs-Productions/pixi-vn/blob/0076fe81aecc7b42558398e9407df9c016a655a5/src/canvas/interfaces/CanvasGameState.ts#L9)

#### Index Signature

\[`alias`: `string`\]: [`CanvasBaseItemMemory`](CanvasBaseItemMemory.md)

***

### stage

> **stage**: `Partial`\<[`ContainerMemory`](ContainerMemory.md)\>

Defined in: [src/canvas/interfaces/CanvasGameState.ts:10](https://github.com/DRincs-Productions/pixi-vn/blob/0076fe81aecc7b42558398e9407df9c016a655a5/src/canvas/interfaces/CanvasGameState.ts#L10)

***

### tickers

> **tickers**: `object`

Defined in: [src/canvas/interfaces/CanvasGameState.ts:7](https://github.com/DRincs-Productions/pixi-vn/blob/0076fe81aecc7b42558398e9407df9c016a655a5/src/canvas/interfaces/CanvasGameState.ts#L7)

#### Index Signature

\[`id`: `string`\]: [`TickerHistory`](TickerHistory.md)\<`any`\>

***

### tickersSteps

> **tickersSteps**: `object`

Defined in: [src/canvas/interfaces/CanvasGameState.ts:8](https://github.com/DRincs-Productions/pixi-vn/blob/0076fe81aecc7b42558398e9407df9c016a655a5/src/canvas/interfaces/CanvasGameState.ts#L8)

#### Index Signature

\[`alias`: `string`\]: `object`

***

### tickersToCompleteOnStepEnd

> **tickersToCompleteOnStepEnd**: `object`

Defined in: [src/canvas/interfaces/CanvasGameState.ts:15](https://github.com/DRincs-Productions/pixi-vn/blob/0076fe81aecc7b42558398e9407df9c016a655a5/src/canvas/interfaces/CanvasGameState.ts#L15)

#### stepAlias

> **stepAlias**: `object`[]

#### tikersIds

> **tikersIds**: `object`[]
