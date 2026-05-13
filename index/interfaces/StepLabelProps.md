[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / StepLabelProps

# Interface: StepLabelProps

Defined in: [src/narration/interfaces/StepLabelProps.ts:16](https://github.com/DRincs-Productions/pixi-vn/blob/13d0bb23333eae9222039d18dd7c402a0e08b2a9/src/narration/interfaces/StepLabelProps.ts#L16)

StepLabelPropsType is the type of the props that will be passed to the StepLabel.
You can override this interface to add your own props.

## Example

```typescript
// pixi-vn.d.ts
declare module '@drincs/pixi-vn' {
    interface StepLabelProps {
        navigate: (route: string) => void,
        [key: string]: any
    }
}
```
