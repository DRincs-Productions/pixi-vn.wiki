[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / TimingOptions

# Type Alias: TimingOptions

> **TimingOptions** = `Omit`\<`TimerOptions`, `"duration"` \| `"delay"` \| `"autoplay"` \| `"loopDelay"`\> & `object`

Defined in: [src/animejs/interfaces/AnimationOptions.ts:20](https://github.com/DRincs-Productions/pixi-vn/blob/4d0ccdf42d8bd067b937b21f009a9bea5e3401d4/src/animejs/interfaces/AnimationOptions.ts#L20)

The [Anime.js timer options](https://animejs.com/documentation/timer/timer-playback-settings) Pixi'VN accepts
(`loop`, `loopDelay`, `alternate`, `reversed`, `playbackRate`, `priority`, ...), restricted to plain,
JSON-serializable data so a running animation can be saved and restored. Times are in **seconds**, like everywhere
else in Pixi'VN (Pixi'VN converts them to the milliseconds of Anime.js).

## Type Declaration

### autoplay?

> `optional` **autoplay?**: `boolean`

If `false`, the animation is created paused and starts only when it is played.

#### Default

```ts
true
```

### delay?

> `optional` **delay?**: `number`

Delay before the animation starts, in seconds.

### duration?

> `optional` **duration?**: `number`

Duration of one iteration, in seconds.

### ease?

> `optional` **ease?**: `EaseStringParamNames` \| `string` & `object` \| \[`number`, `number`, `number`, `number`\]

The name of an [Anime.js ease](https://animejs.com/documentation/easings) (`"linear"`, `"outQuad"`,
`"inOutSine"`, `"out(3)"`, `"outBack(2)"`, ...), or the four control points of a cubic Bézier curve
(`[0.7, 0.1, 0.5, 0.9]`). An unknown name is treated as `"linear"` by Anime.js.

### loopDelay?

> `optional` **loopDelay?**: `number`

Pause between two iterations of a loop, in seconds.

### spring?

> `optional` **spring?**: `SpringParams`

Uses an Anime.js spring as ease (overrides ease). The animation lasts as long as the spring takes to
settle. Its `duration` (the perceived duration) is in seconds too.
