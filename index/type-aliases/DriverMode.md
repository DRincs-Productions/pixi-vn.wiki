[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / DriverMode

# Type Alias: DriverMode

> **DriverMode** = `"pixi"` \| `"animejs"` \| `"pixi-auto"`

Defined in: [src/animejs/driver.ts:15](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/animejs/driver.ts#L15)

Who advances Anime.js's global `engine` (the single clock behind every animation and timeline):
- `"pixi"`: one PixiJS ticker calls `engine.update()` on every frame, for as long as it runs. Synchronized with
  the PixiJS render loop and its update priorities. This is the default.
- `"animejs"`: Anime.js's own `requestAnimationFrame` loop. It stops by itself when no animation is running and
  restarts when one starts, but it is not synchronized with the PixiJS render loop (an animation can lag one frame
  behind the render) and ignores [DriverConfig.priority](../interfaces/DriverConfig.md#priority).
- `"pixi-auto"`: like `"pixi"`, but the ticker is stopped while no animation is running and started again when
  one starts. Only animations created through this module are counted (see trackAnimation).
