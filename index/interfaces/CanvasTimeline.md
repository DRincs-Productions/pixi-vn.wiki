[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / CanvasTimeline

# Interface: CanvasTimeline

Defined in: [src/canvas/interfaces/CanvasTimeline.ts:18](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/interfaces/CanvasTimeline.ts#L18)

Builds a timeline of animations on canvas elements, in the style of Anime.js `createTimeline()`, and plays it
with [play](#play). Everything is plain data so the timeline can be saved: there is no `call`, `sync` or callback.

## Example

```ts
canvas
    .timeline({ loop: 1 })
    .add("liam", { x: 600, duration: 0.8 })
    .add("liam", { angle: 15, duration: 0.8 }, "<<")
    .label("hit")
    .add(["bird", "alien"], { alpha: 0, duration: 0.4 }, "hit+=0.2")
    .play();
```

## Methods

### add()

> **add**\<`T`\>(`elements`, `parameters`, `position?`): `this`

Defined in: [src/canvas/interfaces/CanvasTimeline.ts:27](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/interfaces/CanvasTimeline.ts#L27)

Adds an animation to the timeline.

#### Type Parameters

##### T

`T` *extends* [`CanvasBaseInterface`](CanvasBaseInterface.md)\<`any`\>

#### Parameters

##### elements

`string` \| `T` \| (`string` \| `T`)[]

The canvas element(s), or their alias(es), to animate.

##### parameters

[`TimelineSegment`](../type-aliases/TimelineSegment.md)\<`T`\>

The properties to animate and the timing of this step (in seconds), in the same object.

##### position?

`TimelinePosition`

Where the step starts: a number (seconds from the start), `"+=0.5"`, `"-=0.5"`, `"<"` (end
of the previous step), `"<<"` (start of the previous step), a label, `"label+=0.2"`, ... By default the step
starts when the previous one ends.

#### Returns

`this`

***

### label()

> **label**(`name`, `position?`): `this`

Defined in: [src/canvas/interfaces/CanvasTimeline.ts:37](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/interfaces/CanvasTimeline.ts#L37)

Names a point of the timeline, usable as `position` by the following steps.

#### Parameters

##### name

`string`

The name of the label.

##### position?

`TimelinePosition`

Where the label is (by default, the end of the previous step).

#### Returns

`this`

***

### play()

> **play**(): [`AnimationControls`](AnimationControls.md) \| `undefined`

Defined in: [src/canvas/interfaces/CanvasTimeline.ts:42](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/interfaces/CanvasTimeline.ts#L42)

Starts the timeline.

#### Returns

[`AnimationControls`](AnimationControls.md) \| `undefined`

The controls of the timeline, or `undefined` if it was not started.
