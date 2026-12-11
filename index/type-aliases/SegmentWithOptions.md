[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / SegmentWithOptions

# ~~Type Alias: SegmentWithOptions\<T\>~~

> **SegmentWithOptions**\<`T`\> = \[[`Keyframes`](Keyframes.md)\<`T`\>, [`SegmentOptions`](SegmentOptions.md)\]

Defined in: [src/animejs/interfaces/AnimationOptions.ts:151](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/animejs/interfaces/AnimationOptions.ts#L151)

A segment of the sequence form of `animejs.animate` (and `canvas.animate`), with its own timing and position.

## Type Parameters

### T

`T` = [`CanvasBaseInterface`](../interfaces/CanvasBaseInterface.md)\<`any`\>

## Deprecated

The sequence form is deprecated: use `canvas.timeline(...).add(...)` and [TimelineSegment](TimelineSegment.md).
