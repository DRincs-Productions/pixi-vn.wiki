[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / EventSuppressorTarget

# Interface: EventSuppressorTarget\<Event, Args\>

Defined in: [src/canvas/components/EventSuppressor.ts:4](https://github.com/DRincs-Productions/pixi-vn/blob/b450af27061cfdc46ff9f240d5c5b0f6bbcd6ee0/src/canvas/components/EventSuppressor.ts#L4)

Anything that can emit an event with the given arguments, like a PixiJS container.

## Type Parameters

### Event

`Event` *extends* `string` \| `symbol` = `string` \| `symbol`

### Args

`Args` *extends* `unknown`[] = `unknown`[]

## Methods

### emit()

> **emit**(`event`, ...`args`): `boolean`

Defined in: [src/canvas/components/EventSuppressor.ts:8](https://github.com/DRincs-Productions/pixi-vn/blob/b450af27061cfdc46ff9f240d5c5b0f6bbcd6ee0/src/canvas/components/EventSuppressor.ts#L8)

#### Parameters

##### event

`Event`

##### args

...`Args`

#### Returns

`boolean`
