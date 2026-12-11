[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [transitions](../index.md) / pixelateIn

# Function: pixelateIn()

## Call Signature

> **pixelateIn**(`target`, `props?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-transition.ts:1957](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/functions/canvas-transition.ts#L1957)

Show a image in the canvas with a pixelate effect: the image appears pixelated and resolves into
focus. Useful for retro effects, digital transitions, censorship/stylization, or scene changes -
not only "glitch" scenes. See [PixelateInOutProps](../../../interfaces/PixelateInOutProps.md).

### Parameters

#### target

[`TransitionTarget`](../../../type-aliases/TransitionTarget.md)

The alias of the canvas element, which is also the asset to show, or `{ alias, component }` to show a different asset (an asset alias or URL, an array of them for an [ImageContainer](../../../classes/ImageContainer.md), or an existing canvas element) under that alias. A video URL adds a [VideoSprite](../../../classes/VideoSprite.md).

#### props?

[`PixelateInOutProps`](../../../interfaces/PixelateInOutProps.md)

The properties of the effect

#### priority?

`UPDATE_PRIORITY`

The priority of the effect

### Returns

`Promise`\<`string`[] \| `undefined`\>

A promise that contains the ids of the tickers that are used in the effect. The promise is resolved when the image is loaded.

## Call Signature

> **pixelateIn**(`alias`, `component?`, `props?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-transition.ts:1966](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/functions/canvas-transition.ts#L1966)

### Parameters

#### alias

`string`

#### component?

[`TransitionComponent`](../../../type-aliases/TransitionComponent.md)

#### props?

[`PixelateInOutProps`](../../../interfaces/PixelateInOutProps.md)

#### priority?

`UPDATE_PRIORITY`

### Returns

`Promise`\<`string`[] \| `undefined`\>

### Deprecated

Use `pixelateIn({ alias, component }, props, priority)`, or `pixelateIn(alias, props, priority)`
when the alias is also the asset.
