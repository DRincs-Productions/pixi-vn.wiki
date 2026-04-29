[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../index.md) / [index](../index.md) / StepLabelResult

# Interface: StepLabelResult

Defined in: [src/narration/interfaces/StepLabelResult.ts:16](https://github.com/DRincs-Productions/pixi-vn/blob/ed26ba365faaaa79122cf1967226d30e2adc2ddb/src/narration/interfaces/StepLabelResult.ts#L16)

StepLabelResultType is the return type of the StepLabel function.
It can be useful for returning to the information calling function to perform other operations that cannot be performed within the StepLabel.
You can override this interface to add your own return types.

## Example

```typescript
// pixi-vn.d.ts
declare module '@drincs/pixi-vn' {
    interface StepLabelResult {
        newRoute?: string,
        [key: string]: any
    }
}
```
