[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / OnErrorHandler

# Type Alias: OnErrorHandler

> **OnErrorHandler** = (`error`, `props`) => `void` \| `Promise`\<`void`\>

Defined in: [src/core/OnErrorHandler.ts:7](https://github.com/DRincs-Productions/pixi-vn/blob/1244ac092e06db2eea6c8d6fd31eb6102fbfa582/src/core/OnErrorHandler.ts#L7)

Type for on-error handlers. Handlers accept the error object and the step
props; they may be synchronous or asynchronous.

## Parameters

### error

`unknown`

### props

`Partial`\<`StepLabelProps`\>

## Returns

`void` \| `Promise`\<`void`\>
