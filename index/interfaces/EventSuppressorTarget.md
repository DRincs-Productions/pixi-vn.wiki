[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / EventSuppressorTarget

# Interface: EventSuppressorTarget\<Event, Args\>

Defined in: [src/canvas/components/EventSuppressor.ts:4](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/canvas/components/EventSuppressor.ts#L4)

Anything that can emit an event with the given arguments, like a PixiJS container.

## Type Parameters

### Event

`Event` *extends* `string` \| `symbol` = `string` \| `symbol`

### Args

`Args` *extends* `unknown`[] = `unknown`[]

## Methods

### emit()

> **emit**(`event`, ...`args`): `boolean`

Defined in: [src/canvas/components/EventSuppressor.ts:8](https://github.com/DRincs-Productions/pixi-vn/blob/0d6647668fc1ee9e3289be8440f707b54233766c/src/canvas/components/EventSuppressor.ts#L8)

#### Parameters

##### event

`Event`

##### args

...`Args`

#### Returns

`boolean`
