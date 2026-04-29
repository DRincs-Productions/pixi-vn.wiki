[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [index](../README.md) / StepLabelProps

# Interface: StepLabelProps

Defined in: [src/narration/interfaces/StepLabelProps.ts:15](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/interfaces/StepLabelProps.ts#L15)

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
