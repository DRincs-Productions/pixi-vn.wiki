[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / VideoSpriteEventType

# Type Alias: VideoSpriteEventType

> **VideoSpriteEventType** = `"ended"`

Defined in: [src/canvas/components/VideoSprite.ts:27](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/canvas/components/VideoSprite.ts#L27)

The savable events of a [VideoSprite](../classes/VideoSprite.md), in addition to the PixiJS container events:
- `"ended"`: the video reached its end (the `ended` event of the `HTMLVideoElement`); the listener
  receives `(component)`. Looping videos never emit it.

They are not emitted while the video is loaded or a save is restored.
