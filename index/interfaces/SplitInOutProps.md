[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / SplitInOutProps

# Interface: SplitInOutProps

Defined in: [src/canvas/interfaces/transition-props.ts:160](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/interfaces/transition-props.ts#L160)

Shared options for the mask-based reveal/conceal transitions ([WipeInOutProps](WipeInOutProps.md),
[IrisInOutProps](IrisInOutProps.md), SplitInOutProps).

## Extends

- [`MaskTransitionProps`](MaskTransitionProps.md)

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

`MaskTransitionProps.aliasToRemoveAfter`

***

### alternate?

> `optional` **alternate?**: `boolean`

Defined in: node\_modules/.bun/animejs@5.0.0/node\_modules/animejs/dist/modules/types/index.d.ts:128

#### Inherited from

[`MaskTransitionProps`](MaskTransitionProps.md).[`alternate`](MaskTransitionProps.md#alternate)

***

### animateOldComponentOut?

> `optional` **animateOldComponentOut?**: `boolean`

Defined in: [src/canvas/interfaces/transition-props.ts:64](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/interfaces/transition-props.ts#L64)

If true, the component being replaced leaves with the matching out animation (`moveOut`, `wipeOut`,
...), started at the same time as the in animation. If false, it stays untouched under the new
component and is removed once the in animation is done.
The default depends on the transition: `false` for `moveIn`/`zoomIn`, `true` for the others.

#### Inherited from

[`MaskTransitionProps`](MaskTransitionProps.md).[`animateOldComponentOut`](MaskTransitionProps.md#animateoldcomponentout)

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

[`MaskTransitionProps`](MaskTransitionProps.md).[`autoplay`](MaskTransitionProps.md#autoplay)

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

[`MaskTransitionProps`](MaskTransitionProps.md).[`completeOnContinue`](MaskTransitionProps.md#completeoncontinue)

***

### delay?

> `optional` **delay?**: `number`

Defined in: [src/animejs/interfaces/AnimationOptions.ts:24](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/animejs/interfaces/AnimationOptions.ts#L24)

Delay before the animation starts, in seconds.

#### Inherited from

[`MaskTransitionProps`](MaskTransitionProps.md).[`delay`](MaskTransitionProps.md#delay)

***

### direction?

> `optional` **direction?**: `"inward"` \| `"outward"`

Defined in: [src/canvas/interfaces/transition-props.ts:167](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/interfaces/transition-props.ts#L167)

`"inward"`: reveal from the edges towards the split line; conceal from the split line outwards.
`"outward"`: reveal from the split line towards the edges; conceal from the edges inwards.
During replacement, the old component uses the opposite mode so its conceal follows the reveal.

#### Default

```ts
"inward"
```

***

### duration?

> `optional` **duration?**: `number`

Defined in: [src/animejs/interfaces/AnimationOptions.ts:22](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/animejs/interfaces/AnimationOptions.ts#L22)

Duration of one iteration, in seconds.

#### Inherited from

[`MaskTransitionProps`](MaskTransitionProps.md).[`duration`](MaskTransitionProps.md#duration)

***

### ease?

> `optional` **ease?**: `string` & `object` \| `EaseStringParamNames` \| \[`number`, `number`, `number`, `number`\]

Defined in: [src/animejs/interfaces/AnimationOptions.ts:34](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/animejs/interfaces/AnimationOptions.ts#L34)

The name of an [Anime.js ease](https://animejs.com/documentation/easings) (`"linear"`, `"outQuad"`,
`"inOutSine"`, `"out(3)"`, `"outBack(2)"`, ...), or the four control points of a cubic Bézier curve
(`[0.7, 0.1, 0.5, 0.9]`). An unknown name is treated as `"linear"` by Anime.js.

#### Inherited from

[`MaskTransitionProps`](MaskTransitionProps.md).[`ease`](MaskTransitionProps.md#ease)

***

### frameRate?

> `optional` **frameRate?**: `number`

Defined in: node\_modules/.bun/animejs@5.0.0/node\_modules/animejs/dist/modules/types/index.d.ts:131

#### Inherited from

[`MaskTransitionProps`](MaskTransitionProps.md).[`frameRate`](MaskTransitionProps.md#framerate)

***

### id?

> `optional` **id?**: `string` \| `number`

Defined in: node\_modules/.bun/animejs@5.0.0/node\_modules/animejs/dist/modules/types/index.d.ts:123

#### Inherited from

[`MaskTransitionProps`](MaskTransitionProps.md).[`id`](MaskTransitionProps.md#id)

***

### invert?

> `optional` **invert?**: `boolean`

Defined in: [src/canvas/interfaces/transition-props.ts:124](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/interfaces/transition-props.ts#L124)

If true, the effect is inverted: a "reveal" mask conceals instead, and vice versa.

#### Default

```ts
false
```

#### Inherited from

[`MaskTransitionProps`](MaskTransitionProps.md).[`invert`](MaskTransitionProps.md#invert)

***

### loop?

> `optional` **loop?**: `number` \| `boolean`

Defined in: node\_modules/.bun/animejs@5.0.0/node\_modules/animejs/dist/modules/types/index.d.ts:129

#### Inherited from

[`MaskTransitionProps`](MaskTransitionProps.md).[`loop`](MaskTransitionProps.md#loop)

***

### loopDelay?

> `optional` **loopDelay?**: `number`

Defined in: [src/animejs/interfaces/AnimationOptions.ts:26](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/animejs/interfaces/AnimationOptions.ts#L26)

Pause between two iterations of a loop, in seconds.

#### Inherited from

[`MaskTransitionProps`](MaskTransitionProps.md).[`loopDelay`](MaskTransitionProps.md#loopdelay)

***

### muted?

> `optional` **muted?**: `boolean`

Defined in: node\_modules/.bun/animejs@5.0.0/node\_modules/animejs/dist/modules/types/index.d.ts:122

#### Inherited from

[`MaskTransitionProps`](MaskTransitionProps.md).[`muted`](MaskTransitionProps.md#muted)

***

### orientation?

> `optional` **orientation?**: `"horizontal"` \| `"vertical"`

Defined in: [src/canvas/interfaces/transition-props.ts:172](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/interfaces/transition-props.ts#L172)

The axis the two mask panels move apart on/towards.

#### Default

```ts
"vertical"
```

***

### origin?

> `optional` **origin?**: `number`

Defined in: [src/canvas/interfaces/transition-props.ts:178](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/interfaces/transition-props.ts#L178)

The origin of the split line, normalized to the component's own bounds (`0` to `1` on the axis
perpendicular to [orientation](#orientation)).

#### Default

```ts
0.5
```

***

### playbackRate?

> `optional` **playbackRate?**: `number`

Defined in: node\_modules/.bun/animejs@5.0.0/node\_modules/animejs/dist/modules/types/index.d.ts:132

#### Inherited from

[`MaskTransitionProps`](MaskTransitionProps.md).[`playbackRate`](MaskTransitionProps.md#playbackrate)

***

### priority?

> `optional` **priority?**: `number`

Defined in: node\_modules/.bun/animejs@5.0.0/node\_modules/animejs/dist/modules/types/index.d.ts:133

#### Inherited from

[`MaskTransitionProps`](MaskTransitionProps.md).[`priority`](MaskTransitionProps.md#priority)

***

### reversed?

> `optional` **reversed?**: `boolean`

Defined in: node\_modules/.bun/animejs@5.0.0/node\_modules/animejs/dist/modules/types/index.d.ts:127

#### Inherited from

[`MaskTransitionProps`](MaskTransitionProps.md).[`reversed`](MaskTransitionProps.md#reversed)

***

### spring?

> `optional` **spring?**: `SpringParams`

Defined in: [src/animejs/interfaces/AnimationOptions.ts:39](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/animejs/interfaces/AnimationOptions.ts#L39)

Uses an Anime.js spring as ease (overrides [ease](#ease)). The animation lasts as long as the spring takes to
settle. Its `duration` (the perceived duration) is in seconds too.

#### Inherited from

[`MaskTransitionProps`](MaskTransitionProps.md).[`spring`](MaskTransitionProps.md#spring)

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

`MaskTransitionProps.tickerAliasToResume`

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

`MaskTransitionProps.tickerIdToResume`
