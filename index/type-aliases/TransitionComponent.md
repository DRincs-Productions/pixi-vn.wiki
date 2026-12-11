[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / TransitionComponent

# Type Alias: TransitionComponent

> **TransitionComponent** = [`CanvasBaseInterface`](../interfaces/CanvasBaseInterface.md)\<`any`\> \| `string` \| `string`[] \| \{ `options`: [`ImageSpriteOptions`](../interfaces/ImageSpriteOptions.md); `value`: `string`; \} \| \{ `options`: [`ImageContainerOptions`](../interfaces/ImageContainerOptions.md); `value`: `string`[]; \}

Defined in: [src/canvas/interfaces/transition-props.ts:12](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/interfaces/transition-props.ts#L12)

What an entrance transition (`moveIn`, `showWithDissolve`, ...) shows: an asset alias or URL (a video URL
adds a `VideoSprite`), several of them (an `ImageContainer`), an asset with its options, or an existing
canvas element.
