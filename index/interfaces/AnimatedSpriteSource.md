[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / AnimatedSpriteSource

# Interface: AnimatedSpriteSource

Defined in: [src/canvas/interfaces/AnimatedSpriteSource.ts:41](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/canvas/interfaces/AnimatedSpriteSource.ts#L41)

A serializable description of the frames of an [AnimatedSprite](../classes/AnimatedSprite.md).
It only contains asset aliases/URLs and frame names, so it can be saved in the game state and used to
rebuild the animation when a save is loaded or the player goes back in the history.

The frames are resolved in this order:
- `spritesheet` + `animation`: the frames of `spritesheet.animations[animation]`;
- `spritesheet` + `frames`: the listed frames of the spritesheet;
- `spritesheet` only: all the frames of the spritesheet, sorted in natural order (`frame2` before `frame10`);
- `frames` only: each frame is a texture alias or URL.

## Example

```ts
Assets.add({ alias: "explosion", src: "https://pixijs.com/assets/spritesheet/mc.json" });
// all the frames of a spritesheet
const explosion: AnimatedSpriteSource = { spritesheet: "explosion" };
// a named animation of a spritesheet
const walk: AnimatedSpriteSource = { spritesheet: "hero", animation: "walk" };
// some frames of a spritesheet, with custom durations
const blink: AnimatedSpriteSource = {
    spritesheet: "hero",
    frames: [{ texture: "eyes_open.png", time: 2000 }, { texture: "eyes_closed.png", time: 100 }],
};
// separate images
const flag: AnimatedSpriteSource = { frames: ["flag1", "flag2", "flag3"] };
```

## Properties

### animation?

> `optional` **animation?**: `string`

Defined in: [src/canvas/interfaces/AnimatedSpriteSource.ts:50](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/canvas/interfaces/AnimatedSpriteSource.ts#L50)

The name of an animation defined in the `animations` field of the spritesheet.
Requires [spritesheet](#spritesheet).

***

### frames?

> `optional` **frames?**: (`string` \| [`AnimatedSpriteFrameSource`](AnimatedSpriteFrameSource.md))[]

Defined in: [src/canvas/interfaces/AnimatedSpriteSource.ts:56](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/canvas/interfaces/AnimatedSpriteSource.ts#L56)

The frames to use, in order. If [spritesheet](#spritesheet) is set, they are frame names of the spritesheet,
otherwise they are texture aliases or URLs. Use an [AnimatedSpriteFrameSource](AnimatedSpriteFrameSource.md) to set the duration
of a single frame.

***

### spritesheet?

> `optional` **spritesheet?**: `string`

Defined in: [src/canvas/interfaces/AnimatedSpriteSource.ts:45](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/canvas/interfaces/AnimatedSpriteSource.ts#L45)

The alias or URL of a spritesheet JSON (a PixiJS `Spritesheet`).

***

### useFrameDurations?

> `optional` **useFrameDurations?**: `boolean`

Defined in: [src/canvas/interfaces/AnimatedSpriteSource.ts:63](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/canvas/interfaces/AnimatedSpriteSource.ts#L63)

If `true`, each frame uses the `duration` (in milliseconds) stored in the spritesheet JSON, as exported
by Aseprite or TexturePacker. A frame without a `duration` lasts [DEFAULT\_ANIMATED\_SPRITE\_FRAME\_TIME](../variables/DEFAULT_ANIMATED_SPRITE_FRAME_TIME.md) ms.
The `animationSpeed` of the component is still applied as a multiplier.

#### Default

```ts
false
```
