[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [transitions](../index.md) / wipeOut

# Function: wipeOut()

> **wipeOut**(`alias`, `props?`, `priority?`): `string`[] \| `undefined`

Defined in: [src/canvas/functions/canvas-transition.ts:1441](https://github.com/DRincs-Productions/pixi-vn/blob/febe30b69b05960b9b53c55c6afceea002ea5c27/src/canvas/functions/canvas-transition.ts#L1441)

Remove a image from the canvas with a wipe effect: the image is progressively concealed by a
moving boundary. See [wipeIn](wipeIn.md) and [WipeInOutProps](../../../interfaces/WipeInOutProps.md).

## Parameters

### alias

`string`

The unique alias of the image. You can use this alias to refer to this image

### props?

[`WipeInOutProps`](../../../interfaces/WipeInOutProps.md) = `{}`

The properties of the effect

### priority?

`UPDATE_PRIORITY`

The priority of the effect

## Returns

`string`[] \| `undefined`

The ids of the tickers that are used in the effect.
