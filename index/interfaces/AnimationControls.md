[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / AnimationControls

# Interface: AnimationControls

Defined in: [src/canvas/interfaces/AnimationControls.ts:11](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/interfaces/AnimationControls.ts#L11)

Controls a running animation, like the object Anime.js returns from `animate()` and `createTimeline()`, but
through the Pixi'VN ticker of the animation: pausing, resuming and completing it are saved with the game state.
It is returned by `canvas.animate(elements, { ...properties, ...options })` and by `canvas.timeline(...).play()`.

## Example

```ts
const lift = canvas.animate("hero", { y: 180, duration: 1.2 });
lift?.pause();
lift?.resume();
await lift?.complete();
```

## Properties

### id

> `readonly` **id**: `string`

Defined in: [src/canvas/interfaces/AnimationControls.ts:13](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/interfaces/AnimationControls.ts#L13)

The id of the ticker that runs the animation (the one used by `tickers.*`).

***

### paused

> `readonly` **paused**: `boolean`

Defined in: [src/canvas/interfaces/AnimationControls.ts:15](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/interfaces/AnimationControls.ts#L15)

`true` while the animation is paused (`tickers.find(id)?.paused`).

## Methods

### complete()

> **complete**(): `Promise`\<`void`\>

Defined in: [src/canvas/interfaces/AnimationControls.ts:21](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/interfaces/AnimationControls.ts#L21)

Jumps to the end of the animation and runs its completion (`tickers.forceCompletion(id)`).

#### Returns

`Promise`\<`void`\>

***

### pause()

> **pause**(): `this`

Defined in: [src/canvas/interfaces/AnimationControls.ts:17](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/interfaces/AnimationControls.ts#L17)

Pauses the animation (`tickers.pause({ id })`).

#### Returns

`this`

***

### remove()

> **remove**(): `void`

Defined in: [src/canvas/interfaces/AnimationControls.ts:23](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/interfaces/AnimationControls.ts#L23)

Stops the animation and removes its ticker, without completing it (`tickers.remove(id)`).

#### Returns

`void`

***

### resume()

> **resume**(): `this`

Defined in: [src/canvas/interfaces/AnimationControls.ts:19](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/interfaces/AnimationControls.ts#L19)

Resumes the animation (`tickers.resume({ id })`).

#### Returns

`this`
