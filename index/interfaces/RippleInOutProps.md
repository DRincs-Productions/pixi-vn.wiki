[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / RippleInOutProps

# Interface: RippleInOutProps

Defined in: [src/canvas/interfaces/transition-props.ts:291](https://github.com/DRincs-Productions/pixi-vn/blob/0d309c5a4266b06dae75ef8614ecefb32041c5d4/src/canvas/interfaces/transition-props.ts#L291)

Shared options for the filter-based reveal/conceal transitions ([GlitchInOutProps](GlitchInOutProps.md),
[TwistInOutProps](TwistInOutProps.md), [WarpInOutProps](WarpInOutProps.md), RippleInOutProps,
[NoiseDissolveInOutProps](NoiseDissolveInOutProps.md), [PinchInOutProps](PinchInOutProps.md)).

## Extends

- [`FilterFadeTransitionProps`](FilterFadeTransitionProps.md)

## Properties

### aliasToRemoveAfter?

> `optional` **aliasToRemoveAfter?**: `string` \| `string`[]

Defined in: [src/tickers/types/CommonTickerProps.ts:6](https://github.com/DRincs-Productions/pixi-vn/blob/0d309c5a4266b06dae75ef8614ecefb32041c5d4/src/tickers/types/CommonTickerProps.ts#L6)

An array of strings containing the aliases of the canvas components to remove after the animation completes.

#### Default

```ts
[]
```

#### Inherited from

`FilterFadeTransitionProps.aliasToRemoveAfter`

***

### amplitude?

> `optional` **amplitude?**: `number`

Defined in: [src/canvas/interfaces/transition-props.ts:301](https://github.com/DRincs-Productions/pixi-vn/blob/0d309c5a4266b06dae75ef8614ecefb32041c5d4/src/canvas/interfaces/transition-props.ts#L301)

The amplitude of the ripple.

#### Default

```ts
30
```

***

### animateOldComponentOut?

> `optional` **animateOldComponentOut?**: `boolean`

Defined in: [src/canvas/interfaces/transition-props.ts:25](https://github.com/DRincs-Productions/pixi-vn/blob/0d309c5a4266b06dae75ef8614ecefb32041c5d4/src/canvas/interfaces/transition-props.ts#L25)

If true, the component being replaced leaves with the matching out animation (`moveOut`, `wipeOut`,
...), started at the same time as the in animation. If false, it stays untouched under the new
component and is removed once the in animation is done.
The default depends on the transition: `false` for `moveIn`/`zoomIn`, `true` for the others.

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`animateOldComponentOut`](FilterFadeTransitionProps.md#animateoldcomponentout)

***

### autoplay?

> `optional` **autoplay?**: `boolean`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2212

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`autoplay`](FilterFadeTransitionProps.md#autoplay)

***

### bounce?

> `optional` **bounce?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2035

`bounce` determines the "bounciness" of a spring animation.

`0` is no bounce, and `1` is extremely bouncy.

If `duration` is set, this defaults to `0.25`.

Note: `bounce` and `duration` will be overridden if `stiffness`, `damping` or `mass` are set.

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`bounce`](FilterFadeTransitionProps.md#bounce)

***

### bounceDamping?

> `optional` **bounceDamping?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2109

If `min` or `max` is set, this affects the damping of the bounce spring.
If set to `0`, spring will oscillate indefinitely. Set to `10` by
default.

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`bounceDamping`](FilterFadeTransitionProps.md#bouncedamping)

***

### bounceStiffness?

> `optional` **bounceStiffness?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2101

If `min` or `max` is set, this affects the stiffness of the bounce
spring. Higher values will create more sudden movement. Set to `500` by
default.

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`bounceStiffness`](FilterFadeTransitionProps.md#bouncestiffness)

***

### completeOnContinue?

> `optional` **completeOnContinue?**: `boolean`

Defined in: [src/canvas/interfaces/transition-props.ts:11](https://github.com/DRincs-Productions/pixi-vn/blob/0d309c5a4266b06dae75ef8614ecefb32041c5d4/src/canvas/interfaces/transition-props.ts#L11)

If true, the transition will be completed before the next step.
For example, if the transition is a dissolve transition, the "alpha" of the texture will be 1 before the next step.

#### Default

```ts
true
```

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`completeOnContinue`](FilterFadeTransitionProps.md#completeoncontinue)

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

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`damping`](FilterFadeTransitionProps.md#damping)

***

### delay?

> `optional` **delay?**: `number` \| `DynamicOption`\<`number`\>

Defined in: node\_modules/motion-dom/dist/index.d.ts:2343

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`delay`](FilterFadeTransitionProps.md#delay)

***

### delayChildren?

> `optional` **delayChildren?**: `number` \| `DynamicOption`\<`number`\>

Defined in: node\_modules/motion-dom/dist/index.d.ts:2151

When using variants, children animations will start after this duration
(in seconds). You can add the `transition` property to both the `motion.div` and the
`variant` directly. Adding it to the `variant` generally offers more flexibility,
as it allows you to customize the delay per visual state.

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`delayChildren`](FilterFadeTransitionProps.md#delaychildren)

***

### driver?

> `optional` **driver?**: `Driver`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2197

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`driver`](FilterFadeTransitionProps.md#driver)

***

### duration?

> `optional` **duration?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2211

The duration of the tween animation. Set to `0.3` by default, 0r `0.8` if animating a series of keyframes.

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`duration`](FilterFadeTransitionProps.md#duration)

***

### ease?

> `optional` **ease?**: `Easing` \| `Easing`[]

Defined in: node\_modules/motion-dom/dist/index.d.ts:2182

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`ease`](FilterFadeTransitionProps.md#ease)

***

### elapsed?

> `optional` **elapsed?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2196

The duration of time already elapsed in the animation. Set to `0` by
default.

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`elapsed`](FilterFadeTransitionProps.md#elapsed)

***

### fadeComponent?

> `optional` **fadeComponent?**: `boolean`

Defined in: [src/canvas/interfaces/transition-props.ts:235](https://github.com/DRincs-Productions/pixi-vn/blob/0d309c5a4266b06dae75ef8614ecefb32041c5d4/src/canvas/interfaces/transition-props.ts#L235)

Whether the component itself also fades in (`xIn`) or out (`xOut`) alongside the filter effect,
at a quarter of the effect's own duration, mirrored to the start of `xIn` or the end of `xOut`
(same behavior as [BlurInOutProps.fadeComponent](BlurInOutProps.md#fadecomponent)). The default depends on the transition.

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`fadeComponent`](FilterFadeTransitionProps.md#fadecomponent)

***

### from?

> `optional` **from?**: `any`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2214

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`from`](FilterFadeTransitionProps.md#from)

***

### inherit?

> `optional` **inherit?**: `boolean`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2221

If true, this transition will shallow-merge with its parent transition
instead of replacing it. Inner keys win.

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`inherit`](FilterFadeTransitionProps.md#inherit)

***

### isSync?

> `optional` **isSync?**: `boolean`

Defined in: node\_modules/motion-dom/dist/index.d.ts:1955

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`isSync`](FilterFadeTransitionProps.md#issync)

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

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`mass`](FilterFadeTransitionProps.md#mass)

***

### max?

> `optional` **max?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2121

Maximum constraint. If set, the value will "bump" against this value (or immediately snap to it, if the initial animation value exceeds this value).

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`max`](FilterFadeTransitionProps.md#max)

***

### min?

> `optional` **min?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2115

Minimum constraint. If set, the value will "bump" against this value (or immediately spring to it if the animation starts as less than this value).

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`min`](FilterFadeTransitionProps.md#min)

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

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`modifyTarget`](FilterFadeTransitionProps.md#modifytarget)

***

### origin?

> `optional` **origin?**: `Partial`\<`PointData`\>

Defined in: [src/canvas/interfaces/transition-props.ts:296](https://github.com/DRincs-Productions/pixi-vn/blob/0d309c5a4266b06dae75ef8614ecefb32041c5d4/src/canvas/interfaces/transition-props.ts#L296)

The point the ripple starts from, normalized to the component's own bounds.

#### Default

```ts
{ x: 0.5, y: 0.5 }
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

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`path`](FilterFadeTransitionProps.md#path)

***

### power?

> `optional` **power?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2078

A higher power value equals a further target. Set to `0.8` by default.

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`power`](FilterFadeTransitionProps.md#power)

***

### reduceMotion?

> `optional` **reduceMotion?**: `boolean`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2353

Whether to reduce motion for transform/layout animations.

- `true`: Skip transform/layout animations (instant transition)
- `false`: Always animate transforms/layout
- `undefined`: Use device preference (default behavior)

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`reduceMotion`](FilterFadeTransitionProps.md#reducemotion)

***

### repeat?

> `optional` **repeat?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:1966

The number of times to repeat the transition. Set to `Infinity` for perpetual repeating.

Without setting `repeatType`, this will loop the animation.

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`repeat`](FilterFadeTransitionProps.md#repeat)

***

### repeatDelay?

> `optional` **repeatDelay?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:1985

When repeating an animation, `repeatDelay` will set the
duration of the time to wait, in seconds, between each repetition.

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`repeatDelay`](FilterFadeTransitionProps.md#repeatdelay)

***

### repeatType?

> `optional` **repeatType?**: `RepeatType`

Defined in: node\_modules/motion-dom/dist/index.d.ts:1978

How to repeat the animation. This can be either:

"loop": Repeats the animation from the start

"reverse": Alternates between forward and backwards playback

"mirror": Switches `from` and `to` alternately

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`repeatType`](FilterFadeTransitionProps.md#repeattype)

***

### restDelta?

> `optional` **restDelta?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2003

End animation if distance is below this value and speed is below
`restSpeed`. When animation ends, spring gets "snapped" to. Set to
`0.01` by default.

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`restDelta`](FilterFadeTransitionProps.md#restdelta)

***

### restSpeed?

> `optional` **restSpeed?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:1995

End animation if absolute speed (in units per second) drops below this
value and delta is smaller than `restDelta`. Set to `0.01` by default.

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`restSpeed`](FilterFadeTransitionProps.md#restspeed)

***

### skipAnimations?

> `optional` **skipAnimations?**: `boolean`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2229

If true, the animation skips straight to its final value instead of
tweening. Used by `MotionConfig`'s `skipAnimations` to opt entire
subtrees out of animation (e.g. for E2E screenshot stability).

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`skipAnimations`](FilterFadeTransitionProps.md#skipanimations)

***

### speed?

> `optional` **speed?**: `number`

Defined in: [src/canvas/interfaces/transition-props.ts:312](https://github.com/DRincs-Productions/pixi-vn/blob/0d309c5a4266b06dae75ef8614ecefb32041c5d4/src/canvas/interfaces/transition-props.ts#L312)

The speed (pixels-per-second, in the ripple's own time) the ring travels outward. The ring always
travels until it has left the component; `speed` only shapes the ring.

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

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`staggerChildren`](FilterFadeTransitionProps.md#staggerchildren)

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

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`staggerDirection`](FilterFadeTransitionProps.md#staggerdirection)

***

### startTime?

> `optional` **startTime?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2213

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`startTime`](FilterFadeTransitionProps.md#starttime)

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

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`stiffness`](FilterFadeTransitionProps.md#stiffness)

***

### tickerAliasToResume?

> `optional` **tickerAliasToResume?**: `string` \| `string`[]

Defined in: [src/tickers/types/CommonTickerProps.ts:16](https://github.com/DRincs-Productions/pixi-vn/blob/0d309c5a4266b06dae75ef8614ecefb32041c5d4/src/tickers/types/CommonTickerProps.ts#L16)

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

Defined in: [src/tickers/types/CommonTickerProps.ts:21](https://github.com/DRincs-Productions/pixi-vn/blob/0d309c5a4266b06dae75ef8614ecefb32041c5d4/src/tickers/types/CommonTickerProps.ts#L21)

A string containing the ticker ID to resume after the animation completes.

#### Default

```ts
[]
```

#### Inherited from

`FilterFadeTransitionProps.tickerIdToResume`

***

### timeConstant?

> `optional` **timeConstant?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2085

Adjusting the time constant will change the duration of the
deceleration, thereby affecting its feel. Set to `700` by default.

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`timeConstant`](FilterFadeTransitionProps.md#timeconstant)

***

### times?

> `optional` **times?**: `number`[]

Defined in: node\_modules/motion-dom/dist/index.d.ts:2183

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`times`](FilterFadeTransitionProps.md#times)

***

### type?

> `optional` **type?**: `AnimationGeneratorType`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2205

Type of animation to use.

- "tween": Duration-based animation with ease curve
- "spring": Physics or duration-based spring animation
- false: Use an instant animation

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`type`](FilterFadeTransitionProps.md#type)

***

### velocity?

> `optional` **velocity?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:1988

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`velocity`](FilterFadeTransitionProps.md#velocity)

***

### visualDuration?

> `optional` **visualDuration?**: `number`

Defined in: node\_modules/motion-dom/dist/index.d.ts:2023

If visualDuration is set, this will override duration.

The visual duration is a time, set in seconds, that the animation will take to visually appear to reach its target.

In other words, the bulk of the transition will occur before this time, and the "bouncy bit" will mostly happen after.

This makes it easier to edit a spring, as well as visually coordinate it with other time-based animations.

#### Inherited from

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`visualDuration`](FilterFadeTransitionProps.md#visualduration)

***

### wavelength?

> `optional` **wavelength?**: `number`

Defined in: [src/canvas/interfaces/transition-props.ts:306](https://github.com/DRincs-Productions/pixi-vn/blob/0d309c5a4266b06dae75ef8614ecefb32041c5d4/src/canvas/interfaces/transition-props.ts#L306)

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

[`FilterFadeTransitionProps`](FilterFadeTransitionProps.md).[`when`](FilterFadeTransitionProps.md#when)
