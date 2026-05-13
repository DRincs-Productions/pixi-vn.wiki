[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / StepLabelResult

# Interface: StepLabelResult

Defined in: [src/narration/interfaces/StepLabelResult.ts:17](https://github.com/DRincs-Productions/pixi-vn/blob/13d0bb23333eae9222039d18dd7c402a0e08b2a9/src/narration/interfaces/StepLabelResult.ts#L17)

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
