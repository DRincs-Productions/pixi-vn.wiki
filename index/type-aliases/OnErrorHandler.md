[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / OnErrorHandler

# Type Alias: OnErrorHandler

> **OnErrorHandler** = (`error`, `props`) => `void` \| `Promise`\<`void`\>

Defined in: [src/core/OnErrorHandler.ts:7](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/core/OnErrorHandler.ts#L7)

Type for on-error handlers. Handlers accept the error object and the step
props; they may be synchronous or asynchronous.

## Parameters

### error

`unknown`

### props

`Partial`\<`StepLabelProps`\>

## Returns

`void` \| `Promise`\<`void`\>
