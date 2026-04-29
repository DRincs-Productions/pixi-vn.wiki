[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / EventsTicker

# Class: EventsTicker

Defined in: node\_modules/pixi.js/lib/events/EventTicker.d.ts:50

This class handles automatic firing of PointerEvents
in the case where the pointer is stationary for too long.
This is to ensure that hit-tests are still run on moving objects.

## Since

7.2.0

## Advanced

## Properties

### domElement

> `static` **domElement**: `HTMLElement`

Defined in: node\_modules/pixi.js/lib/events/EventTicker.d.ts:7

The DOM element to listen to events on.

***

### events

> `static` **events**: [`EventSystem`](EventSystem.md)

Defined in: node\_modules/pixi.js/lib/events/EventTicker.d.ts:5

The event system.

***

### interactionFrequency

> `static` **interactionFrequency**: `number`

Defined in: node\_modules/pixi.js/lib/events/EventTicker.d.ts:9

The frequency that fake events will be fired.

## Accessors

### pauseUpdate

#### Get Signature

> **get** `static` **pauseUpdate**(): `boolean`

Defined in: node\_modules/pixi.js/lib/events/EventTicker.d.ts:20

Whether to pause the update checks or not.

##### Returns

`boolean`

#### Set Signature

> **set** `static` **pauseUpdate**(`paused`): `void`

Defined in: node\_modules/pixi.js/lib/events/EventTicker.d.ts:21

##### Parameters

###### paused

`boolean`

##### Returns

`void`

## Methods

### addTickerListener()

> `static` **addTickerListener**(): `void`

Defined in: node\_modules/pixi.js/lib/events/EventTicker.d.ts:23

Adds the ticker listener.

#### Returns

`void`

***

### destroy()

> `static` **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/events/EventTicker.d.ts:39

Destroys the event ticker.

#### Returns

`void`

***

### init()

> `static` **init**(`events`): `void`

Defined in: node\_modules/pixi.js/lib/events/EventTicker.d.ts:18

Initializes the event ticker.

#### Parameters

##### events

[`EventSystem`](EventSystem.md)

The event system.

#### Returns

`void`

***

### pointerMoved()

> `static` **pointerMoved**(): `void`

Defined in: node\_modules/pixi.js/lib/events/EventTicker.d.ts:27

Sets flag to not fire extra events when the user has already moved there mouse

#### Returns

`void`

***

### removeTickerListener()

> `static` **removeTickerListener**(): `void`

Defined in: node\_modules/pixi.js/lib/events/EventTicker.d.ts:25

Removes the ticker listener.

#### Returns

`void`
