[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [index](../README.md) / showVideo

# Function: showVideo()

> **showVideo**(`alias`, `videoUrl?`, `options?`): `Promise`\<[`VideoSprite`](../classes/VideoSprite.md)\>

Defined in: [src/canvas/functions/video-utility.ts:69](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/functions/video-utility.ts#L69)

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

A promise that is resolved when the video is loaded.

## Throws

when `videoUrl` is not provided and `alias` is not registered in the asset cache.

## Example

```typescript
let video1 = showVideo("video1", "https://pixijs.com/assets/video1.mp4")
Assets.add({ alias: "video2", src: "https://pixijs.com/assets/video2.png" })
let video2 = showVideo("video2")
```
