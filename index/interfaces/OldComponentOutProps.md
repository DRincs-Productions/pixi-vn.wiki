[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / OldComponentOutProps

# Interface: OldComponentOutProps

Defined in: [src/canvas/interfaces/transition-props.ts:57](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/interfaces/transition-props.ts#L57)

Shared by every `xIn` transition that can replace an existing component (same alias): whether the
replaced component leaves with its own out animation, started together with the new component's in.

## Extended by

- [`BlurInOutProps`](BlurInOutProps.md)
- [`FilterFadeTransitionProps`](FilterFadeTransitionProps.md)
- [`MaskTransitionProps`](MaskTransitionProps.md)
- [`MoveInOutProps`](MoveInOutProps.md)
- [`PixelateInOutProps`](PixelateInOutProps.md)
- [`PushInOutProps`](PushInOutProps.md)
- [`TvInOutProps`](TvInOutProps.md)
- [`ZoomInOutProps`](ZoomInOutProps.md)

## Properties

### animateOldComponentOut?

> `optional` **animateOldComponentOut?**: `boolean`

Defined in: [src/canvas/interfaces/transition-props.ts:64](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/interfaces/transition-props.ts#L64)

If true, the component being replaced leaves with the matching out animation (`moveOut`, `wipeOut`,
...), started at the same time as the in animation. If false, it stays untouched under the new
component and is removed once the in animation is done.
The default depends on the transition: `false` for `moveIn`/`zoomIn`, `true` for the others.
