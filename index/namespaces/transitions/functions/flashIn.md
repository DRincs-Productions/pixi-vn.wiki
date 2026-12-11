[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [transitions](../index.md) / flashIn

# Function: flashIn()

## Call Signature

> **flashIn**(`target`, `props?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-transition.ts:2126](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/functions/canvas-transition.ts#L2126)

Show a image in the canvas with a flash effect, with a configurable solid-color overlay (not
limited to a white flash). White reads as a camera/explosion-like flash, black as a blink/cut, and
arbitrary colors work for damage/magic/memory/UI transitions. See [FlashInOutProps](../../../interfaces/FlashInOutProps.md).

If `alias` has no existing component, the new image appears immediately and the overlay fades in
and back out over it. If `alias` already has a component, the *current* content fades up to
`color` first, is swapped for the new content at the exact moment the screen is a solid `color`
(so the content change itself is invisible), and the new content then fades back down from `color`
to normal - see flashReplace.

### Parameters

#### target

[`TransitionTarget`](../../../type-aliases/TransitionTarget.md)

The alias of the canvas element, which is also the asset to show, or `{ alias, component }` to show a different asset (an asset alias or URL, an array of them for an [ImageContainer](../../../classes/ImageContainer.md), or an existing canvas element) under that alias. A video URL adds a [VideoSprite](../../../classes/VideoSprite.md).

#### props?

[`FlashInOutProps`](../../../interfaces/FlashInOutProps.md)

The properties of the effect

#### priority?

`UPDATE_PRIORITY`

The priority of the effect

### Returns

`Promise`\<`string`[] \| `undefined`\>

A promise that contains the ids of the tickers that are used in the effect. The promise is resolved when the image is loaded.

## Call Signature

> **flashIn**(`alias`, `component?`, `props?`, `priority?`): `Promise`\<`string`[] \| `undefined`\>

Defined in: [src/canvas/functions/canvas-transition.ts:2135](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/functions/canvas-transition.ts#L2135)

### Parameters

#### alias

`string`

#### component?

[`TransitionComponent`](../../../type-aliases/TransitionComponent.md)

#### props?

[`FlashInOutProps`](../../../interfaces/FlashInOutProps.md)

#### priority?

`UPDATE_PRIORITY`

### Returns

`Promise`\<`string`[] \| `undefined`\>

### Deprecated

Use `flashIn({ alias, component }, props, priority)`, or `flashIn(alias, props, priority)`
when the alias is also the asset.
