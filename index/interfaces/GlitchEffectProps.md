[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / GlitchEffectProps

# Interface: GlitchEffectProps

Defined in: [src/canvas/interfaces/effect-props.ts:163](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/canvas/interfaces/effect-props.ts#L163)

Shared options for the generic, repeated articulated-animation effects ([BounceEffectProps](BounceEffectProps.md),
[HopEffectProps](HopEffectProps.md), [WiggleEffectProps](WiggleEffectProps.md), [NodEffectProps](NodEffectProps.md), [SwayEffectProps](SwayEffectProps.md)):
a number of cycles, each one shrinking towards rest by [decay](DecayingEffectProps.md#decay).

## Extends

- [`DecayingEffectProps`](DecayingEffectProps.md)

## Properties

### aliasToRemoveAfter?

> `optional` **aliasToRemoveAfter?**: `string` \| `string`[]

Defined in: [src/tickers/types/CommonTickerProps.ts:6](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/tickers/types/CommonTickerProps.ts#L6)

An array of strings containing the aliases of the canvas components to remove after the animation completes.

#### Default

```ts
[]
```

#### Inherited from

`DecayingEffectProps.aliasToRemoveAfter`

***

### alternate?

> `optional` **alternate?**: `boolean`

Defined in: node\_modules/.bun/animejs@5.0.0/node\_modules/animejs/dist/modules/types/index.d.ts:128

#### Inherited from

[`DecayingEffectProps`](DecayingEffectProps.md).[`alternate`](DecayingEffectProps.md#alternate)

***

### autoplay?

> `optional` **autoplay?**: `boolean`

Defined in: [src/animejs/interfaces/AnimationOptions.ts:28](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/animejs/interfaces/AnimationOptions.ts#L28)

If `false`, the animation is created paused and starts only when it is played.

#### Default

```ts
true
```

#### Inherited from

[`DecayingEffectProps`](DecayingEffectProps.md).[`autoplay`](DecayingEffectProps.md#autoplay)

***

### bursts?

> `optional` **bursts?**: `number`

Defined in: [src/canvas/interfaces/effect-props.ts:173](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/canvas/interfaces/effect-props.ts#L173)

The number of glitch bursts.

#### Default

```ts
3
```

***

### completeOnContinue?

> `optional` **completeOnContinue?**: `boolean`

Defined in: [src/canvas/interfaces/transition-props.ts:11](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/canvas/interfaces/transition-props.ts#L11)

If true, the transition will be completed before the next step.
For example, if the transition is a dissolve transition, the "alpha" of the texture will be 1 before the next step.

#### Default

```ts
true
```

#### Inherited from

[`DecayingEffectProps`](DecayingEffectProps.md).[`completeOnContinue`](DecayingEffectProps.md#completeoncontinue)

***

### decay?

> `optional` **decay?**: `number`

Defined in: [src/canvas/interfaces/effect-props.ts:35](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/canvas/interfaces/effect-props.ts#L35)

How much each successive cycle shrinks relative to the previous one (`1` = no decay/constant
amplitude, `0` = the second cycle onward has no amplitude at all).

#### Default

```ts
0.5
```

#### Inherited from

[`DecayingEffectProps`](DecayingEffectProps.md).[`decay`](DecayingEffectProps.md#decay)

***

### delay?

> `optional` **delay?**: `number`

Defined in: [src/animejs/interfaces/AnimationOptions.ts:24](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/animejs/interfaces/AnimationOptions.ts#L24)

Delay before the animation starts, in seconds.

#### Inherited from

[`DecayingEffectProps`](DecayingEffectProps.md).[`delay`](DecayingEffectProps.md#delay)

***

### direction?

> `optional` **direction?**: `number`

Defined in: [src/canvas/interfaces/effect-props.ts:183](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/canvas/interfaces/effect-props.ts#L183)

The angle (in degrees) slices are displaced along.

#### Default

```ts
0
```

***

### duration?

> `optional` **duration?**: `number`

Defined in: [src/animejs/interfaces/AnimationOptions.ts:22](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/animejs/interfaces/AnimationOptions.ts#L22)

Duration of one iteration, in seconds.

#### Inherited from

[`DecayingEffectProps`](DecayingEffectProps.md).[`duration`](DecayingEffectProps.md#duration)

***

### ease?

> `optional` **ease?**: `string` & `object` \| `EaseStringParamNames` \| \[`number`, `number`, `number`, `number`\]

Defined in: [src/animejs/interfaces/AnimationOptions.ts:34](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/animejs/interfaces/AnimationOptions.ts#L34)

The name of an [Anime.js ease](https://animejs.com/documentation/easings) (`"linear"`, `"outQuad"`,
`"inOutSine"`, `"out(3)"`, `"outBack(2)"`, ...), or the four control points of a cubic Bézier curve
(`[0.7, 0.1, 0.5, 0.9]`). An unknown name is treated as `"linear"` by Anime.js.

#### Inherited from

[`DecayingEffectProps`](DecayingEffectProps.md).[`ease`](DecayingEffectProps.md#ease)

***

### frameRate?

> `optional` **frameRate?**: `number`

Defined in: node\_modules/.bun/animejs@5.0.0/node\_modules/animejs/dist/modules/types/index.d.ts:131

#### Inherited from

[`DecayingEffectProps`](DecayingEffectProps.md).[`frameRate`](DecayingEffectProps.md#framerate)

***

### id?

> `optional` **id?**: `string` \| `number`

Defined in: node\_modules/.bun/animejs@5.0.0/node\_modules/animejs/dist/modules/types/index.d.ts:123

#### Inherited from

[`DecayingEffectProps`](DecayingEffectProps.md).[`id`](DecayingEffectProps.md#id)

***

### loop?

> `optional` **loop?**: `number` \| `boolean`

Defined in: node\_modules/.bun/animejs@5.0.0/node\_modules/animejs/dist/modules/types/index.d.ts:129

#### Inherited from

[`DecayingEffectProps`](DecayingEffectProps.md).[`loop`](DecayingEffectProps.md#loop)

***

### loopDelay?

> `optional` **loopDelay?**: `number`

Defined in: [src/animejs/interfaces/AnimationOptions.ts:26](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/animejs/interfaces/AnimationOptions.ts#L26)

Pause between two iterations of a loop, in seconds.

#### Inherited from

[`DecayingEffectProps`](DecayingEffectProps.md).[`loopDelay`](DecayingEffectProps.md#loopdelay)

***

### muted?

> `optional` **muted?**: `boolean`

Defined in: node\_modules/.bun/animejs@5.0.0/node\_modules/animejs/dist/modules/types/index.d.ts:122

#### Inherited from

[`DecayingEffectProps`](DecayingEffectProps.md).[`muted`](DecayingEffectProps.md#muted)

***

### playbackRate?

> `optional` **playbackRate?**: `number`

Defined in: node\_modules/.bun/animejs@5.0.0/node\_modules/animejs/dist/modules/types/index.d.ts:132

#### Inherited from

[`DecayingEffectProps`](DecayingEffectProps.md).[`playbackRate`](DecayingEffectProps.md#playbackrate)

***

### priority?

> `optional` **priority?**: `number`

Defined in: node\_modules/.bun/animejs@5.0.0/node\_modules/animejs/dist/modules/types/index.d.ts:133

#### Inherited from

[`DecayingEffectProps`](DecayingEffectProps.md).[`priority`](DecayingEffectProps.md#priority)

***

### reversed?

> `optional` **reversed?**: `boolean`

Defined in: node\_modules/.bun/animejs@5.0.0/node\_modules/animejs/dist/modules/types/index.d.ts:127

#### Inherited from

[`DecayingEffectProps`](DecayingEffectProps.md).[`reversed`](DecayingEffectProps.md#reversed)

***

### rgbSplit?

> `optional` **rgbSplit?**: `number`

Defined in: [src/canvas/interfaces/effect-props.ts:189](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/canvas/interfaces/effect-props.ts#L189)

The peak red/blue channel separation (pixels) layered on top of the slice displacement,
following the same jittery envelope. `0` disables it.

#### Default

```ts
6
```

***

### slices?

> `optional` **slices?**: `number`

Defined in: [src/canvas/interfaces/effect-props.ts:178](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/canvas/interfaces/effect-props.ts#L178)

The number of glitch slices.

#### Default

```ts
8
```

***

### spring?

> `optional` **spring?**: `SpringParams`

Defined in: [src/animejs/interfaces/AnimationOptions.ts:39](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/animejs/interfaces/AnimationOptions.ts#L39)

Uses an Anime.js spring as ease (overrides [ease](#ease)). The animation lasts as long as the spring takes to
settle. Its `duration` (the perceived duration) is in seconds too.

#### Inherited from

[`DecayingEffectProps`](DecayingEffectProps.md).[`spring`](DecayingEffectProps.md#spring)

***

### strength?

> `optional` **strength?**: `number`

Defined in: [src/canvas/interfaces/effect-props.ts:168](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/canvas/interfaces/effect-props.ts#L168)

The peak slice-displacement amount (pixels) of the first, largest burst.

#### Default

```ts
40
```

***

### tickerAliasToResume?

> `optional` **tickerAliasToResume?**: `string` \| `string`[]

Defined in: [src/tickers/types/CommonTickerProps.ts:16](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/tickers/types/CommonTickerProps.ts#L16)

If you want to resume tickers that were previously paused, provide the aliases of the canvas components whose tickers should be resumed.

#### Default

```ts
[]
```

#### Inherited from

`DecayingEffectProps.tickerAliasToResume`

***

### tickerIdToResume?

> `optional` **tickerIdToResume?**: `string` \| `string`[]

Defined in: [src/tickers/types/CommonTickerProps.ts:21](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/tickers/types/CommonTickerProps.ts#L21)

A string containing the ticker ID to resume after the animation completes.

#### Default

```ts
[]
```

#### Inherited from

`DecayingEffectProps.tickerIdToResume`
