[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / StepLabelResult

# Interface: StepLabelResult

Defined in: [src/narration/interfaces/StepLabelResult.ts:18](https://github.com/DRincs-Productions/pixi-vn/blob/eb2ac77c9f3c652822d5648dba08b35fc1b78590/src/narration/interfaces/StepLabelResult.ts#L18)

StepLabelResultType is the return type of the StepLabel function.
It can be useful for returning to the information calling function to perform other operations that cannot be performed within the StepLabel.
You can override this interface to add your own return types.

## Default

```ts
{}
```

## Example

```ts
// pixi-vn.d.ts
declare module '@drincs/pixi-vn' {
    interface StepLabelResult {
        newRoute?: string,
        [key: string]: any
    }
}
```
