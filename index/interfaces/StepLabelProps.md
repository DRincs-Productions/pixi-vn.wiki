[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / StepLabelProps

# Interface: StepLabelProps

Defined in: [src/narration/interfaces/StepLabelProps.ts:17](https://github.com/DRincs-Productions/pixi-vn/blob/eb2ac77c9f3c652822d5648dba08b35fc1b78590/src/narration/interfaces/StepLabelProps.ts#L17)

StepLabelPropsType is the type of the props that will be passed to the StepLabel.
You can override this interface to add your own props.

## Default

```ts
{}
```

## Example

```ts
// pixi-vn.d.ts
declare module '@drincs/pixi-vn' {
    interface StepLabelProps {
        navigate: (route: string) => void,
        [key: string]: any
    }
}
```
