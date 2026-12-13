[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / RippleInOutProps

# Interface: RippleInOutProps

Defined in: [src/canvas/interfaces/transition-props.ts:330](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/interfaces/transition-props.ts#L330)

Shared options for the filter-based reveal/conceal transitions ([GlitchInOutProps](GlitchInOutProps.md),
[TwistInOutProps](TwistInOutProps.md), [WarpInOutProps](WarpInOutProps.md), RippleInOutProps,
[NoiseDissolveInOutProps](NoiseDissolveInOutProps.md), [PinchInOutProps](PinchInOutProps.md)).

## Extends

- [`FilterFadeTransitionProps`](FilterFadeTransitionProps.md)

## Properties

### aliasToRemoveAfter?

> `optional` **aliasToRemoveAfter?**: `string` \| `string`[]

Defined in: [src/tickers/types/CommonTickerProps.ts:6](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/tickers/types/CommonTickerProps.ts#L6)

An array of strings containing the aliases of the canvas components to remove after the animation completes.

#### Default

```ts
[]
```

#### Inherited from

`FilterFadeTransitionProps.aliasToRemoveAfter`

***

### alternate?

> `optional` **alternate?**: `boolean`

Defined in: node\_modules/.bun/animejs@5.0.0/node\_modules/animejs/dist/modules/types/index.d.ts:128

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`alternate`](FilterFadeTransitionProps.md#alternate)

***

### amplitude?

> `optional` **amplitude?**: `number`

Defined in: [src/canvas/interfaces/transition-props.ts:340](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/interfaces/transition-props.ts#L340)

The amplitude of the ripple.

#### Default

```ts
30
```

***

### animateOldComponentOut?

> `optional` **animateOldComponentOut?**: `boolean`

Defined in: [src/canvas/interfaces/transition-props.ts:64](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/interfaces/transition-props.ts#L64)

If true, the component being replaced leaves with the matching out animation (`moveOut`, `wipeOut`,
...), started at the same time as the in animation. If false, it stays untouched under the new
component and is removed once the in animation is done.
The default depends on the transition: `false` for `moveIn`/`zoomIn`, `true` for the others.

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`animateOldComponentOut`](FilterFadeTransitionProps.md#animateoldcomponentout)

***

### autoplay?

> `optional` **autoplay?**: `boolean`

Defined in: [src/animejs/interfaces/AnimationOptions.ts:28](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/animejs/interfaces/AnimationOptions.ts#L28)

If `false`, the animation is created paused and starts only when it is played.

#### Default

```ts
true
```

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`autoplay`](FilterFadeTransitionProps.md#autoplay)

***

### completeOnContinue?

> `optional` **completeOnContinue?**: `boolean`

Defined in: [src/canvas/interfaces/transition-props.ts:50](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/interfaces/transition-props.ts#L50)

If true, the transition will be completed before the next step.
For example, if the transition is a dissolve transition, the "alpha" of the texture will be 1 before the next step.

#### Default

```ts
true
```

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`completeOnContinue`](FilterFadeTransitionProps.md#completeoncontinue)

***

### delay?

> `optional` **delay?**: `number`

Defined in: [src/animejs/interfaces/AnimationOptions.ts:24](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/animejs/interfaces/AnimationOptions.ts#L24)

Delay before the animation starts, in seconds.

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`delay`](FilterFadeTransitionProps.md#delay)

***

### duration?

> `optional` **duration?**: `number`

Defined in: [src/animejs/interfaces/AnimationOptions.ts:22](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/animejs/interfaces/AnimationOptions.ts#L22)

Duration of one iteration, in seconds.

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`duration`](FilterFadeTransitionProps.md#duration)

***

### ease?

> `optional` **ease?**: `string` & `object` \| `EaseStringParamNames` \| \[`number`, `number`, `number`, `number`\]

Defined in: [src/animejs/interfaces/AnimationOptions.ts:34](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/animejs/interfaces/AnimationOptions.ts#L34)

The name of an [Anime.js ease](https://animejs.com/documentation/easings) (`"linear"`, `"outQuad"`,
`"inOutSine"`, `"out(3)"`, `"outBack(2)"`, ...), or the four control points of a cubic Bézier curve
(`[0.7, 0.1, 0.5, 0.9]`). An unknown name is treated as `"linear"` by Anime.js.

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`ease`](FilterFadeTransitionProps.md#ease)

***

### fadeComponent?

> `optional` **fadeComponent?**: `boolean`

Defined in: [src/canvas/interfaces/transition-props.ts:274](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/interfaces/transition-props.ts#L274)

Whether the component itself also fades in (`xIn`) or out (`xOut`) alongside the filter effect,
at a quarter of the effect's own duration, mirrored to the start of `xIn` or the end of `xOut`
(same behavior as [BlurInOutProps.fadeComponent](BlurInOutProps.md#fadecomponent)). The default depends on the transition.

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`fadeComponent`](FilterFadeTransitionProps.md#fadecomponent)

***

### frameRate?

> `optional` **frameRate?**: `number`

Defined in: node\_modules/.bun/animejs@5.0.0/node\_modules/animejs/dist/modules/types/index.d.ts:131

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`frameRate`](FilterFadeTransitionProps.md#framerate)

***

### id?

> `optional` **id?**: `string` \| `number`

Defined in: node\_modules/.bun/animejs@5.0.0/node\_modules/animejs/dist/modules/types/index.d.ts:123

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`id`](FilterFadeTransitionProps.md#id)

***

### loop?

> `optional` **loop?**: `number` \| `boolean`

Defined in: node\_modules/.bun/animejs@5.0.0/node\_modules/animejs/dist/modules/types/index.d.ts:129

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`loop`](FilterFadeTransitionProps.md#loop)

***

### loopDelay?

> `optional` **loopDelay?**: `number`

Defined in: [src/animejs/interfaces/AnimationOptions.ts:26](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/animejs/interfaces/AnimationOptions.ts#L26)

Pause between two iterations of a loop, in seconds.

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`loopDelay`](FilterFadeTransitionProps.md#loopdelay)

***

### muted?

> `optional` **muted?**: `boolean`

Defined in: node\_modules/.bun/animejs@5.0.0/node\_modules/animejs/dist/modules/types/index.d.ts:122

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`muted`](FilterFadeTransitionProps.md#muted)

***

### origin?

> `optional` **origin?**: `Partial`\<`PointData`\>

Defined in: [src/canvas/interfaces/transition-props.ts:335](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/interfaces/transition-props.ts#L335)

The point the ripple starts from, normalized to the component's own bounds.

#### Default

```ts
{ x: 0.5, y: 0.5 }
```

***

### playbackRate?

> `optional` **playbackRate?**: `number`

Defined in: node\_modules/.bun/animejs@5.0.0/node\_modules/animejs/dist/modules/types/index.d.ts:132

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`playbackRate`](FilterFadeTransitionProps.md#playbackrate)

***

### priority?

> `optional` **priority?**: `number`

Defined in: node\_modules/.bun/animejs@5.0.0/node\_modules/animejs/dist/modules/types/index.d.ts:133

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`priority`](FilterFadeTransitionProps.md#priority)

***

### reversed?

> `optional` **reversed?**: `boolean`

Defined in: node\_modules/.bun/animejs@5.0.0/node\_modules/animejs/dist/modules/types/index.d.ts:127

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`reversed`](FilterFadeTransitionProps.md#reversed)

***

### speed?

> `optional` **speed?**: `number`

Defined in: [src/canvas/interfaces/transition-props.ts:351](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/interfaces/transition-props.ts#L351)

The speed (pixels-per-second, in the ripple's own time) the ring travels outward. The ring always
travels until it has left the component; `speed` only shapes the ring.

#### Default

```ts
500
```

***

### spring?

> `optional` **spring?**: `SpringParams`

Defined in: [src/animejs/interfaces/AnimationOptions.ts:39](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/animejs/interfaces/AnimationOptions.ts#L39)

Uses an Anime.js spring as ease (overrides [ease](#ease)). The animation lasts as long as the spring takes to
settle. Its `duration` (the perceived duration) is in seconds too.

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`spring`](FilterFadeTransitionProps.md#spring)

***

### tickerAliasToResume?

> `optional` **tickerAliasToResume?**: `string` \| `string`[]

Defined in: [src/tickers/types/CommonTickerProps.ts:16](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/tickers/types/CommonTickerProps.ts#L16)

If you want to resume tickers that were previously paused, provide the aliases of the canvas components whose tickers should be resumed.

#### Default

```ts
[]
```

#### Inherited from

`FilterFadeTransitionProps.tickerAliasToResume`

***

### tickerIdToResume?

> `optional` **tickerIdToResume?**: `string` \| `string`[]

Defined in: [src/tickers/types/CommonTickerProps.ts:21](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/tickers/types/CommonTickerProps.ts#L21)

A string containing the ticker ID to resume after the animation completes.

#### Default

```ts
[]
```

#### Inherited from

`FilterFadeTransitionProps.tickerIdToResume`

***

### wavelength?

> `optional` **wavelength?**: `number`

Defined in: [src/canvas/interfaces/transition-props.ts:345](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/interfaces/transition-props.ts#L345)

The wavelength of the ripple.

#### Default

```ts
160
```
