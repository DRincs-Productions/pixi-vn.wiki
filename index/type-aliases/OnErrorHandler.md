[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / OnErrorHandler

# Type Alias: OnErrorHandler

> **OnErrorHandler** = (`error`, `props`) => `void` \| `Promise`\<`void`\>

Defined in: [src/core/OnErrorHandler.ts:7](https://github.com/DRincs-Productions/pixi-vn/blob/01c19cb44b4fa752732f57adb6dcaeb57137ec72/src/core/OnErrorHandler.ts#L7)

Type for on-error handlers. Handlers accept the error object and the step
props; they may be synchronous or asynchronous.

## Parameters

### error

`unknown`

### props

`Partial`\<`StepLabelProps`\>

## Returns

`void` \| `Promise`\<`void`\>
