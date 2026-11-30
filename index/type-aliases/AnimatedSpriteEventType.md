[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / AnimatedSpriteEventType

# Type Alias: AnimatedSpriteEventType

> **AnimatedSpriteEventType** = `"complete"` \| `"loop"` \| `"frameChange"`

Defined in: [src/canvas/components/AnimatedSprite.ts:42](https://github.com/DRincs-Productions/pixi-vn/blob/b450af27061cfdc46ff9f240d5c5b0f6bbcd6ee0/src/canvas/components/AnimatedSprite.ts#L42)

The events emitted by an [AnimatedSprite](../classes/AnimatedSprite.md), in addition to the usual PixiJS container events:
- `"complete"`: the animation reached its last frame and stopped (only with `loop: false`). The listener receives `(component)`.
- `"loop"`: the animation restarted from the first frame (only with `loop: true`). The listener receives `(component)`.
- `"frameChange"`: the current frame changed. The listener receives `(currentFrame, component)`.

Listeners added with `.on(...)` are saved if they are registered with `eventDecorator`.
They are not called while the frames are loaded or a save is restored.
