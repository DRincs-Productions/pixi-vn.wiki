[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / ShockwaveEffectProps

# Interface: ShockwaveEffectProps

Defined in: [src/canvas/interfaces/effect-props.ts:211](https://github.com/DRincs-Productions/pixi-vn/blob/3a84a00038827c6fe5d109c5e002200f9676af44/src/canvas/interfaces/effect-props.ts#L211)

## Extends

- `BaseTransitionProps`
- `AnimationOptions`

## Properties

### aliasToRemoveAfter?

> `optional` **aliasToRemoveAfter?**: `string` \| `string`[]

Defined in: [src/tickers/types/CommonTickerProps.ts:6](https://github.com/DRincs-Productions/pixi-vn/blob/3a84a00038827c6fe5d109c5e002200f9676af44/src/tickers/types/CommonTickerProps.ts#L6)

An array of strings containing the aliases of the canvas components to remove after the animation completes.

#### Default

```ts
[]
```

#### Inherited from

`AnimationOptions.aliasToRemoveAfter`

***

### amplitude?

> `optional` **amplitude?**: `number`

Defined in: [src/canvas/interfaces/effect-props.ts:221](https://github.com/DRincs-Productions/pixi-vn/blob/3a84a00038827c6fe5d109c5e002200f9676af44/src/canvas/interfaces/effect-props.ts#L221)

The amplitude of the ripple.

#### Default

```ts
30
```

***

### autoplay?

> `optional` **autoplay?**: `boolean`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2212

#### Inherited from

`AnimationOptions.autoplay`

***

### bounce?

> `optional` **bounce?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2035

`bounce` determines the "bounciness" of a spring animation.

`0` is no bounce, and `1` is extremely bouncy.

If `duration` is set, this defaults to `0.25`.

Note: `bounce` and `duration` will be overridden if `stiffness`, `damping` or `mass` are set.

#### Inherited from

`AnimationOptions.bounce`

***

### bounceDamping?

> `optional` **bounceDamping?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2109

If `min` or `max` is set, this affects the damping of the bounce spring.
If set to `0`, spring will oscillate indefinitely. Set to `10` by
default.

#### Inherited from

`AnimationOptions.bounceDamping`

***

### bounceStiffness?

> `optional` **bounceStiffness?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2101

If `min` or `max` is set, this affects the stiffness of the bounce
spring. Higher values will create more sudden movement. Set to `500` by
default.

#### Inherited from

`AnimationOptions.bounceStiffness`

***

### brightness?

> `optional` **brightness?**: `number`

Defined in: [src/canvas/interfaces/effect-props.ts:231](https://github.com/DRincs-Productions/pixi-vn/blob/3a84a00038827c6fe5d109c5e002200f9676af44/src/canvas/interfaces/effect-props.ts#L231)

The brightness of the ripple.

#### Default

```ts
1
```

***

### completeOnContinue?

> `optional` **completeOnContinue?**: `boolean`

Defined in: [src/canvas/interfaces/transition-props.ts:11](https://github.com/DRincs-Productions/pixi-vn/blob/3a84a00038827c6fe5d109c5e002200f9676af44/src/canvas/interfaces/transition-props.ts#L11)

If true, the transition will be completed before the next step.
For example, if the transition is a dissolve transition, the "alpha" of the texture will be 1 before the next step.

#### Default

```ts
true
```

#### Inherited from

`BaseTransitionProps.completeOnContinue`

***

### damping?

> `optional` **damping?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2055

Strength of opposing force. If set to 0, spring will oscillate
indefinitely. Set to `10` by default.

#### Default

```ts
10

@public
```

#### Inherited from

`AnimationOptions.damping`

***

### delay?

> `optional` **delay?**: `number` \| `DynamicOption`\<`number`\>

Defined in: node\_modules/motion-dom/dist/index.d.ts:2343

#### Inherited from

`AnimationOptions.delay`

***

### delayChildren?

> `optional` **delayChildren?**: `number` \| `DynamicOption`\<`number`\>

Defined in: node\_modules/motion-dom/dist/index.d.ts:2151

When using variants, children animations will start after this duration
(in seconds). You can add the `transition` property to both the `motion.div` and the
`variant` directly. Adding it to the `variant` generally offers more flexibility,
as it allows you to customize the delay per visual state.

#### Inherited from

`AnimationOptions.delayChildren`

***

### driver?

> `optional` **driver?**: `Driver`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2197

#### Inherited from

`AnimationOptions.driver`

***

### duration?

> `optional` **duration?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2211

The duration of the tween animation. Set to `0.3` by default, 0r `0.8` if animating a series of keyframes.

#### Inherited from

`AnimationOptions.duration`

***

### ease?

> `optional` **ease?**: `Easing` \| `Easing`[]

Defined in: node\_modules/motion-dom/dist/index.d.ts:2182

#### Inherited from

`AnimationOptions.ease`

***

### elapsed?

> `optional` **elapsed?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2196

The duration of time already elapsed in the animation. Set to `0` by
default.

#### Inherited from

`AnimationOptions.elapsed`

***

### from?

> `optional` **from?**: `any`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2214

#### Inherited from

`AnimationOptions.from`

***

### inherit?

> `optional` **inherit?**: `boolean`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2221

If true, this transition will shallow-merge with its parent transition
instead of replacing it. Inner keys win.

#### Inherited from

`AnimationOptions.inherit`

***

### isSync?

> `optional` **isSync?**: `boolean`

Defined in: node\_modules/motion-dom/dist/index.d.ts:1955

#### Inherited from

`AnimationOptions.isSync`

***

### mass?

> `optional` **mass?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2064

Mass of the moving object. Higher values will result in more lethargic
movement. Set to `1` by default.

#### Default

```ts
1

@public
```

#### Inherited from

`AnimationOptions.mass`

***

### max?

> `optional` **max?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2121

Maximum constraint. If set, the value will "bump" against this value (or immediately snap to it, if the initial animation value exceeds this value).

#### Inherited from

`AnimationOptions.max`

***

### min?

> `optional` **min?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2115

Minimum constraint. If set, the value will "bump" against this value (or immediately spring to it if the animation starts as less than this value).

#### Inherited from

`AnimationOptions.min`

***

### modifyTarget?

> `optional` **modifyTarget?**: (`v`) => `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2091

A function that receives the automatically-calculated target and returns a new one. Useful for snapping the target to a grid.

#### Parameters

##### v

`number`

#### Returns

`number`

#### Inherited from

`AnimationOptions.modifyTarget`

***

### origin?

> `optional` **origin?**: `object`

Defined in: [src/canvas/interfaces/effect-props.ts:216](https://github.com/DRincs-Productions/pixi-vn/blob/3a84a00038827c6fe5d109c5e002200f9676af44/src/canvas/interfaces/effect-props.ts#L216)

The origin of the ripple, normalized (0-1) to the element's own bounds.

#### x

> **x**: `number`

#### y

> **y**: `number`

#### Default

```ts
{x: 0.5, y: 0.5}
```

***

### path?

> `optional` **path?**: `MotionPath` \| `MotionPath` & `ValueTransition`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2240

The path the element travels between its old and new x/y positions.
Slot in a path factory (e.g. `arc()`) to swap the default
straight-line interpolation for something curved.

Can be used in keyframe animations (`transition.path`) and layout
animations (`transition.layout.path`), including with `useAnimate`.

#### Inherited from

`AnimationOptions.path`

***

### power?

> `optional` **power?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2078

A higher power value equals a further target. Set to `0.8` by default.

#### Inherited from

`AnimationOptions.power`

***

### radius?

> `optional` **radius?**: `number`

Defined in: [src/canvas/interfaces/effect-props.ts:237](https://github.com/DRincs-Productions/pixi-vn/blob/3a84a00038827c6fe5d109c5e002200f9676af44/src/canvas/interfaces/effect-props.ts#L237)

The maximum radius (in pixels) the ripple travels before fading out. A value `<= 0` means the
ripple travels an infinite distance.

#### Default

```ts
-1
```

***

### reduceMotion?

> `optional` **reduceMotion?**: `boolean`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2353

Whether to reduce motion for transform/layout animations.

- `true`: Skip transform/layout animations (instant transition)
- `false`: Always animate transforms/layout
- `undefined`: Use device preference (default behavior)

#### Inherited from

`AnimationOptions.reduceMotion`

***

### repeat?

> `optional` **repeat?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:1966

The number of times to repeat the transition. Set to `Infinity` for perpetual repeating.

Without setting `repeatType`, this will loop the animation.

#### Inherited from

`AnimationOptions.repeat`

***

### repeatDelay?

> `optional` **repeatDelay?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:1985

When repeating an animation, `repeatDelay` will set the
duration of the time to wait, in seconds, between each repetition.

#### Inherited from

`AnimationOptions.repeatDelay`

***

### repeatType?

> `optional` **repeatType?**: `RepeatType`

Defined in: node\_modules/motion-dom/dist/index.d.ts:1978

How to repeat the animation. This can be either:

"loop": Repeats the animation from the start

"reverse": Alternates between forward and backwards playback

"mirror": Switches `from` and `to` alternately

#### Inherited from

`AnimationOptions.repeatType`

***

### restDelta?

> `optional` **restDelta?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2003

End animation if distance is below this value and speed is below
`restSpeed`. When animation ends, spring gets "snapped" to. Set to
`0.01` by default.

#### Inherited from

`AnimationOptions.restDelta`

***

### restSpeed?

> `optional` **restSpeed?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:1995

End animation if absolute speed (in units per second) drops below this
value and delta is smaller than `restDelta`. Set to `0.01` by default.

#### Inherited from

`AnimationOptions.restSpeed`

***

### skipAnimations?

> `optional` **skipAnimations?**: `boolean`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2229

If true, the animation skips straight to its final value instead of
tweening. Used by `MotionConfig`'s `skipAnimations` to opt entire
subtrees out of animation (e.g. for E2E screenshot stability).

#### Inherited from

`AnimationOptions.skipAnimations`

***

### speed?

> `optional` **speed?**: `number`

Defined in: [src/canvas/interfaces/effect-props.ts:242](https://github.com/DRincs-Productions/pixi-vn/blob/3a84a00038827c6fe5d109c5e002200f9676af44/src/canvas/interfaces/effect-props.ts#L242)

The speed (in pixels-per-second) the ripple travels outward.

#### Default

```ts
500
```

***

### ~~staggerChildren?~~

> `optional` **staggerChildren?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2164

When using variants, animations of child components can be staggered by this
duration (in seconds).

For instance, if `staggerChildren` is `0.01`, the first child will be
delayed by `0` seconds, the second by `0.01`, the third by `0.02` and so
on.

The calculated stagger delay will be added to `delayChildren`.

#### Deprecated

- Use `delayChildren: stagger(interval)` instead.

#### Inherited from

`AnimationOptions.staggerChildren`

***

### ~~staggerDirection?~~

> `optional` **staggerDirection?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2173

The direction in which to stagger children.

A value of `1` staggers from the first to the last while `-1`
staggers from the last to the first.

#### Deprecated

- Use `delayChildren: stagger(interval, { from: "last" })` instead.

#### Inherited from

`AnimationOptions.staggerDirection`

***

### startTime?

> `optional` **startTime?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2213

#### Inherited from

`AnimationOptions.startTime`

***

### stiffness?

> `optional` **stiffness?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2046

Stiffness of the spring. Higher values will create more sudden movement.
Set to `100` by default.

#### Default

```ts
100

@public
```

#### Inherited from

`AnimationOptions.stiffness`

***

### strength?

> `optional` **strength?**: `number`

Defined in: [src/canvas/interfaces/effect-props.ts:249](https://github.com/DRincs-Productions/pixi-vn/blob/3a84a00038827c6fe5d109c5e002200f9676af44/src/canvas/interfaces/effect-props.ts#L249)

How far the ripple's own internal "time" advances by the end of the animation (the ring's
radius is `time * speed` pixels). By default it's just enough for the ring to fully leave the
component - origin to farthest corner plus half a [wavelength](#wavelength) - or [radius](#radius) when set,
divided by [speed](#speed).

***

### tickerAliasToResume?

> `optional` **tickerAliasToResume?**: `string` \| `string`[]

Defined in: [src/tickers/types/CommonTickerProps.ts:16](https://github.com/DRincs-Productions/pixi-vn/blob/3a84a00038827c6fe5d109c5e002200f9676af44/src/tickers/types/CommonTickerProps.ts#L16)

If you want to resume tickers that were previously paused, provide the aliases of the canvas components whose tickers should be resumed.

#### Default

```ts
[]
```

#### Inherited from

`AnimationOptions.tickerAliasToResume`

***

### tickerIdToResume?

> `optional` **tickerIdToResume?**: `string` \| `string`[]

Defined in: [src/tickers/types/CommonTickerProps.ts:21](https://github.com/DRincs-Productions/pixi-vn/blob/3a84a00038827c6fe5d109c5e002200f9676af44/src/tickers/types/CommonTickerProps.ts#L21)

A string containing the ticker ID to resume after the animation completes.

#### Default

```ts
[]
```

#### Inherited from

`AnimationOptions.tickerIdToResume`

***

### timeConstant?

> `optional` **timeConstant?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2085

Adjusting the time constant will change the duration of the
deceleration, thereby affecting its feel. Set to `700` by default.

#### Inherited from

`AnimationOptions.timeConstant`

***

### times?

> `optional` **times?**: `number`[]

Defined in: node\_modules/motion-dom/dist/index.d.ts:2183

#### Inherited from

`AnimationOptions.times`

***

### type?

> `optional` **type?**: `AnimationGeneratorType`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2205

Type of animation to use.

- "tween": Duration-based animation with ease curve
- "spring": Physics or duration-based spring animation
- false: Use an instant animation

#### Inherited from

`AnimationOptions.type`

***

### velocity?

> `optional` **velocity?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:1988

#### Inherited from

`AnimationOptions.velocity`

***

### visualDuration?

> `optional` **visualDuration?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2023

If visualDuration is set, this will override duration.

The visual duration is a time, set in seconds, that the animation will take to visually appear to reach its target.

In other words, the bulk of the transition will occur before this time, and the "bouncy bit" will mostly happen after.

This makes it easier to edit a spring, as well as visually coordinate it with other time-based animations.

#### Inherited from

`AnimationOptions.visualDuration`

***

### wavelength?

> `optional` **wavelength?**: `number`

Defined in: [src/canvas/interfaces/effect-props.ts:226](https://github.com/DRincs-Productions/pixi-vn/blob/3a84a00038827c6fe5d109c5e002200f9676af44/src/canvas/interfaces/effect-props.ts#L226)

The wavelength of the ripple.

#### Default

```ts
160
```

***

### when?

> `optional` **when?**: `string` \| `false`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2142

Describes the relationship between the transition and its children. Set
to `false` by default.

#### Remarks

When using variants, the transition can be scheduled in relation to its
children with either `"beforeChildren"` to finish this transition before
starting children transitions, `"afterChildren"` to finish children
transitions before starting this transition.

#### Inherited from

`AnimationOptions.when`
