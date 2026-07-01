[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / showVideo

# Function: showVideo()

> **showVideo**(`alias`, `videoUrl?`, `options?`): `Promise`\<[`VideoSprite`](../classes/VideoSprite.md)\>

Defined in: [src/canvas/functions/video-utility.ts:69](https://github.com/DRincs-Productions/pixi-vn/blob/0aeb0f42a5c292dd6b3eee9074c9f77bb25a5ba0/src/canvas/functions/video-utility.ts#L69)

Add and show a video in the canvas. This function is a combination of [addVideo](addVideo.md).

## Parameters

### alias

`string`

The unique alias of the video. You can use this alias to refer to this video

### videoUrl?

`string`

The url of the video.

### options?

[`VideoSpriteOptions`](../interfaces/VideoSpriteOptions.md)

The options of the video.

## Returns

`Promise`\<[`VideoSprite`](../classes/VideoSprite.md)\>

This function returns an [VideoSprite](../classes/VideoSprite.md) that you can use to manipulate the component.

## Throws

when `videoUrl` is not provided and `alias` is not registered in the asset cache.

## Example

```ts
let video1 = showVideo("video1", "https://pixijs.com/assets/video1.mp4")
Assets.add({ alias: "video2", src: "https://pixijs.com/assets/video2.png" })
let video2 = showVideo("video2")
```
