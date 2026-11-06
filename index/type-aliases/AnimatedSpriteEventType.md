[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / AnimatedSpriteEventType

# Type Alias: AnimatedSpriteEventType

> **AnimatedSpriteEventType** = `"complete"` \| `"loop"` \| `"frameChange"`

Defined in: [src/canvas/components/AnimatedSprite.ts:42](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/components/AnimatedSprite.ts#L42)

The events emitted by an [AnimatedSprite](../classes/AnimatedSprite.md), in addition to the usual PixiJS container events:
- `"complete"`: the animation reached its last frame and stopped (only with `loop: false`). The listener receives `(component)`.
- `"loop"`: the animation restarted from the first frame (only with `loop: true`). The listener receives `(component)`.
- `"frameChange"`: the current frame changed. The listener receives `(currentFrame, component)`.

Listeners added with `.on(...)` are saved if they are registered with `eventDecorator`.
They are not called while the frames are loaded or a save is restored.
