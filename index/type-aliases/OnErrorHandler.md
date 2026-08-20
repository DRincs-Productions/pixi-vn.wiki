[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / OnErrorHandler

# Type Alias: OnErrorHandler

> **OnErrorHandler** = (`error`, `props`) => `void` \| `Promise`\<`void`\>

Defined in: [src/core/OnErrorHandler.ts:7](https://github.com/DRincs-Productions/pixi-vn/blob/a78981eca078f6e0d4aca1b04858adf515a77821/src/core/OnErrorHandler.ts#L7)

Type for on-error handlers. Handlers accept the error object and the step
props; they may be synchronous or asynchronous.

## Parameters

### error

`unknown`

### props

`Partial`\<`StepLabelProps`\>

## Returns

`void` \| `Promise`\<`void`\>
