[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / TimelineSegment

# Type Alias: TimelineSegment\<T\>

> **TimelineSegment**\<`T`\> = [`Keyframes`](Keyframes.md)\<`T`\> & [`TimingOptions`](TimingOptions.md)

Defined in: [src/animejs/interfaces/AnimationOptions.ts:73](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/animejs/interfaces/AnimationOptions.ts#L73)

The parameters of one step of `canvas.timeline(...).add(...)`: the properties to animate and the timing of the
step (in seconds), in the same object. Only plain, JSON-serializable data: the Pixi'VN ticker options belong to the
whole timeline.

## Type Parameters

### T

`T` = [`CanvasBaseInterface`](../interfaces/CanvasBaseInterface.md)\<`any`\>

## Example

```ts
{ id: "Slide", x: 600, duration: 0.8, ease: "outQuad" }
```
