[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / AnimationParameters

# Type Alias: AnimationParameters\<T\>

> **AnimationParameters**\<`T`\> = [`Keyframes`](Keyframes.md)\<`T`\> & [`AnimationOptions`](AnimationOptions.md)

Defined in: [src/animejs/interfaces/AnimationOptions.ts:64](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/animejs/interfaces/AnimationOptions.ts#L64)

The parameters of `canvas.animate`/`animejs.animate`, in the style of Anime.js: the properties to animate
and the options (timing in seconds, ease, Pixi'VN ticker options) in the same object. The keys of
[AnimationOptions](AnimationOptions.md) are options, every other key is a property to animate.

## Type Parameters

### T

`T` = [`CanvasBaseInterface`](../interfaces/CanvasBaseInterface.md)\<`any`\>

## Example

```ts
{ x: 600, alpha: [0, 1], duration: 1.2, ease: "inOutQuad", completeOnContinue: true }
```
