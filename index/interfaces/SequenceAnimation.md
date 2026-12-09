[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / SequenceAnimation

# Interface: SequenceAnimation

Defined in: [src/animejs/interfaces/AnimationOptions.ts:60](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/animejs/interfaces/AnimationOptions.ts#L60)

A step of a sequence: the animation of one or more canvas elements, placed on the timeline.

## Properties

### keyframes

> **keyframes**: [`Keyframes`](../type-aliases/Keyframes.md)

Defined in: [src/animejs/interfaces/AnimationOptions.ts:63](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/animejs/interfaces/AnimationOptions.ts#L63)

***

### options?

> `optional` **options?**: [`TimingOptions`](../type-aliases/TimingOptions.md)

Defined in: [src/animejs/interfaces/AnimationOptions.ts:64](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/animejs/interfaces/AnimationOptions.ts#L64)

***

### position?

> `optional` **position?**: `TimelinePosition`

Defined in: [src/animejs/interfaces/AnimationOptions.ts:69](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/animejs/interfaces/AnimationOptions.ts#L69)

Where the step starts on the timeline: a number (seconds from the start), `"+=0.5"`, `"-=0.5"`, a label,
`"<<"` (start of the previous step), `"<"` (end of the previous step), ... By default the step starts when the previous one ends.

***

### target

> **target**: `string` \| `string`[]

Defined in: [src/animejs/interfaces/AnimationOptions.ts:62](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/animejs/interfaces/AnimationOptions.ts#L62)

The alias(es) of the canvas element(s) to animate.
