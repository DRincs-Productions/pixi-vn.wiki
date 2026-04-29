[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [index](../README.md) / addVideo

# Function: addVideo()

> **addVideo**(`alias`, `videoUrl?`, `options?`): [`VideoSprite`](../classes/VideoSprite.md)

Defined in: [src/canvas/functions/video-utility.ts:25](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/functions/video-utility.ts#L25)

Add a video in the canvas.
Is the same that [showVideo](showVideo.md), but the video is not shown.
If you want to show the video, then you need to use the function [()](../classes/VideoSprite.md#load).

## Parameters

### alias

`string`

is the unique alias of the video. You can use this alias to refer to this video

### videoUrl?

`string`

is the url of the video. If you don't provide the url, then the alias is used as the url.

### options?

[`VideoSpriteOptions`](../interfaces/VideoSpriteOptions.md)

The options of the video.

## Returns

[`VideoSprite`](../classes/VideoSprite.md)

the container of the video.

## Throws

when `videoUrl` is not provided and `alias` is not registered in the asset cache.

## Example

```typescript
let video1 = addVideo("video1", "https://pixijs.com/assets/video1.mp4")
await video1.load()
Assets.add({ alias: "video2", src: "https://pixijs.com/assets/video2.png" })
let video2 = addVideo("video2")
await video2.load()
```
