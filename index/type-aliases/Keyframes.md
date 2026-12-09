[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / Keyframes

# Type Alias: Keyframes\<T\>

> **Keyframes**\<`T`\> = `{ [K in keyof T]?: unknown }` & `Record`\<`string`, `unknown`\>

Defined in: [src/animejs/interfaces/AnimationOptions.ts:53](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/animejs/interfaces/AnimationOptions.ts#L53)

The properties to animate. The value of each property is either the target value or an array of keyframes
(`[from, to]`, `[0, 100, 0]`, or tweens with their own timing in seconds: `[{ to: 100, duration: 0.5 }, ...]`) as
accepted by Anime.js. Besides the
properties of the canvas element, `pivotX`, `pivotY`, `scaleX` and `scaleY` can be used.

## Type Parameters

### T

`T` = [`CanvasBaseInterface`](../interfaces/CanvasBaseInterface.md)\<`any`\>
