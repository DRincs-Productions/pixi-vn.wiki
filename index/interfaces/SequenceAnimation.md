[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / SequenceAnimation

# Interface: SequenceAnimation

Defined in: [src/animejs/interfaces/AnimationOptions.ts:113](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/animejs/interfaces/AnimationOptions.ts#L113)

A step of a sequence: the animation of one or more canvas elements, placed on the timeline.

## Properties

### keyframes

> **keyframes**: [`Keyframes`](../type-aliases/Keyframes.md)

Defined in: [src/animejs/interfaces/AnimationOptions.ts:116](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/animejs/interfaces/AnimationOptions.ts#L116)

***

### options?

> `optional` **options?**: [`TimingOptions`](../type-aliases/TimingOptions.md)

Defined in: [src/animejs/interfaces/AnimationOptions.ts:117](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/animejs/interfaces/AnimationOptions.ts#L117)

***

### position?

> `optional` **position?**: `TimelinePosition`

Defined in: [src/animejs/interfaces/AnimationOptions.ts:122](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/animejs/interfaces/AnimationOptions.ts#L122)

Where the step starts on the timeline: a number (seconds from the start), `"+=0.5"`, `"-=0.5"`, a label,
`"<<"` (start of the previous step), `"<"` (end of the previous step), ... By default the step starts when the previous one ends.

***

### target

> **target**: `string` \| `string`[]

Defined in: [src/animejs/interfaces/AnimationOptions.ts:115](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/animejs/interfaces/AnimationOptions.ts#L115)

The alias(es) of the canvas element(s) to animate.
