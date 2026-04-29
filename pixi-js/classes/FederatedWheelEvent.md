[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / FederatedWheelEvent

# Class: FederatedWheelEvent

Defined in: node\_modules/pixi.js/lib/events/FederatedWheelEvent.d.ts:49

A specialized event class for wheel/scroll interactions in PixiJS applications.
Extends [FederatedMouseEvent](FederatedMouseEvent.md) to provide wheel-specific properties while
maintaining compatibility with the DOM WheelEvent interface.

Key features:
- Provides scroll delta information
- Supports different scroll modes (pixel, line, page)
- Inherits mouse event properties
- Normalizes cross-browser wheel events

## Example

```ts
// Basic wheel event handling
sprite.on('wheel', (event: FederatedWheelEvent) => {
    // Get scroll amount
    console.log('Vertical scroll:', event.deltaY);
    console.log('Horizontal scroll:', event.deltaX);

    // Check scroll mode
    if (event.deltaMode === FederatedWheelEvent.DOM_DELTA_LINE) {
        console.log('Scrolling by lines');
    } else if (event.deltaMode === FederatedWheelEvent.DOM_DELTA_PAGE) {
        console.log('Scrolling by pages');
    } else {
        console.log('Scrolling by pixels');
    }

    // Get scroll position
    console.log('Scroll at:', event.global.x, event.global.y);
});

// Common use case: Zoom control
container.on('wheel', (event: FederatedWheelEvent) => {
    // Prevent page scrolling
    event.preventDefault();

    // Zoom in/out based on scroll direction
    const zoomFactor = 1 + (event.deltaY / 1000);
    container.scale.set(container.scale.x * zoomFactor);
});
```

## See

 - [FederatedMouseEvent](FederatedMouseEvent.md) For base mouse event functionality
 - [https://developer.mozilla.org/en-US/docs/Web/API/WheelEvent](https://developer.mozilla.org/en-US/docs/Web/API/WheelEvent) DOM WheelEvent Interface
 - [EventSystem](EventSystem.md) For the event management system

## Standard

## Extends

- [`FederatedMouseEvent`](FederatedMouseEvent.md)

## Implements

- `WheelEvent`

## Constructors

### Constructor

> **new FederatedWheelEvent**(`manager`): `FederatedWheelEvent`

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:181

#### Parameters

##### manager

[`EventBoundary`](EventBoundary.md)

The event boundary which manages this event. Propagation can only occur
 within the boundary's jurisdiction.

#### Returns

`FederatedWheelEvent`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`constructor`](FederatedMouseEvent.md#constructor)

## Properties

### altKey

> **altKey**: `boolean`

Defined in: node\_modules/pixi.js/lib/events/FederatedMouseEvent.d.ts:48

Whether the "alt" key was pressed when this mouse event occurred.

#### Implementation of

`WheelEvent.altKey`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`altKey`](FederatedMouseEvent.md#altkey)

***

### AT\_TARGET

> `readonly` **AT\_TARGET**: `2` = `2`

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:291

The event propagation phase AT_TARGET that indicates that the event is at the target.

#### Default

```ts
2
```

#### Advanced

#### Implementation of

`WheelEvent.AT_TARGET`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`AT_TARGET`](FederatedMouseEvent.md#at_target)

***

### bubbles

> **bubbles**: `boolean`

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:107

Flags whether this event bubbles. This will take effect only if it is set before propagation.

#### Implementation of

`WheelEvent.bubbles`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`bubbles`](FederatedMouseEvent.md#bubbles)

***

### BUBBLING\_PHASE

> `readonly` **BUBBLING\_PHASE**: `3` = `3`

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:297

The event propagation phase BUBBLING_PHASE that indicates that the event is in the bubbling phase.

#### Default

```ts
3
```

#### Advanced

#### Implementation of

`WheelEvent.BUBBLING_PHASE`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`BUBBLING_PHASE`](FederatedMouseEvent.md#bubbling_phase)

***

### button

> **button**: `number`

Defined in: node\_modules/pixi.js/lib/events/FederatedMouseEvent.d.ts:50

The specific button that was pressed in this mouse event.

#### Implementation of

`WheelEvent.button`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`button`](FederatedMouseEvent.md#button)

***

### buttons

> **buttons**: `number`

Defined in: node\_modules/pixi.js/lib/events/FederatedMouseEvent.d.ts:52

The button depressed when this event occurred.

#### Implementation of

`WheelEvent.buttons`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`buttons`](FederatedMouseEvent.md#buttons)

***

### cancelable

> `readonly` **cancelable**: `false` = `false`

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:114

Flags whether this event can be canceled using [FederatedEvent.preventDefault](FederatedEvent.md#preventdefault). This is always
false (for now).

#### Implementation of

`WheelEvent.cancelable`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`cancelable`](FederatedMouseEvent.md#cancelable)

***

### ~~cancelBubble~~

> **cancelBubble**: `boolean`

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:109

#### Deprecated

since 7.0.0

#### Implementation of

`WheelEvent.cancelBubble`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`cancelBubble`](FederatedMouseEvent.md#cancelbubble)

***

### CAPTURING\_PHASE

> `readonly` **CAPTURING\_PHASE**: `1` = `1`

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:285

The event propagation phase CAPTURING_PHASE that indicates that the event is in the capturing phase.

#### Default

```ts
1
```

#### Advanced

#### Implementation of

`WheelEvent.CAPTURING_PHASE`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`CAPTURING_PHASE`](FederatedMouseEvent.md#capturing_phase)

***

### client

> **client**: [`Point`](Point.md)

Defined in: node\_modules/pixi.js/lib/events/FederatedMouseEvent.d.ts:62

The coordinates of the mouse event relative to the canvas.

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`client`](FederatedMouseEvent.md#client)

***

### ctrlKey

> **ctrlKey**: `boolean`

Defined in: node\_modules/pixi.js/lib/events/FederatedMouseEvent.d.ts:54

Whether the "control" key was pressed when this mouse event occurred.

#### Implementation of

`WheelEvent.ctrlKey`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`ctrlKey`](FederatedMouseEvent.md#ctrlkey)

***

### currentTarget

> **currentTarget**: [`Container`](Container.md)

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:123

The listeners of the event target that are being notified.

#### Implementation of

`WheelEvent.currentTarget`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`currentTarget`](FederatedMouseEvent.md#currenttarget)

***

### defaultPrevented

> **defaultPrevented**: `boolean`

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:125

Flags whether the default response of the user agent was prevent through this event.

#### Implementation of

`WheelEvent.defaultPrevented`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`defaultPrevented`](FederatedMouseEvent.md#defaultprevented)

***

### deltaMode

> **deltaMode**: `number`

Defined in: node\_modules/pixi.js/lib/events/FederatedWheelEvent.d.ts:54

The units of `deltaX`, `deltaY`, and `deltaZ`. This is one of `DOM_DELTA_LINE`,
`DOM_DELTA_PAGE`, `DOM_DELTA_PIXEL`.

#### Implementation of

`WheelEvent.deltaMode`

***

### deltaX

> **deltaX**: `number`

Defined in: node\_modules/pixi.js/lib/events/FederatedWheelEvent.d.ts:56

Horizontal scroll amount

#### Implementation of

`WheelEvent.deltaX`

***

### deltaY

> **deltaY**: `number`

Defined in: node\_modules/pixi.js/lib/events/FederatedWheelEvent.d.ts:58

Vertical scroll amount

#### Implementation of

`WheelEvent.deltaY`

***

### deltaZ

> **deltaZ**: `number`

Defined in: node\_modules/pixi.js/lib/events/FederatedWheelEvent.d.ts:60

z-axis scroll amount.

#### Implementation of

`WheelEvent.deltaZ`

***

### detail

> **detail**: `number`

Defined in: node\_modules/pixi.js/lib/events/FederatedMouseEvent.d.ts:78

This is the number of clicks that occurs in 200ms/click of each other.

#### Implementation of

`WheelEvent.detail`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`detail`](FederatedMouseEvent.md#detail)

***

### eventPhase

> **eventPhase**: `number`

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:130

The propagation phase.

#### Default

[FederatedEvent.NONE](FederatedEvent.md#none)

#### Implementation of

`WheelEvent.eventPhase`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`eventPhase`](FederatedMouseEvent.md#eventphase)

***

### global

> **global**: [`Point`](Point.md)

Defined in: node\_modules/pixi.js/lib/events/FederatedMouseEvent.d.ts:92

The pointer coordinates in world space.

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`global`](FederatedMouseEvent.md#global)

***

### isTrusted

> **isTrusted**: `boolean`

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:132

Flags whether this is a user-trusted event

#### Implementation of

`WheelEvent.isTrusted`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`isTrusted`](FederatedMouseEvent.md#istrusted)

***

### layer

> **layer**: [`Point`](Point.md)

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:166

The coordinates of the event relative to the nearest DOM layer. This is a non-standard property.

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`layer`](FederatedMouseEvent.md#layer)

***

### manager

> `readonly` **manager**: [`EventBoundary`](EventBoundary.md)

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:154

The [EventBoundary](EventBoundary.md) that manages this event. Null for root events.

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`manager`](FederatedMouseEvent.md#manager)

***

### metaKey

> **metaKey**: `boolean`

Defined in: node\_modules/pixi.js/lib/events/FederatedMouseEvent.d.ts:56

Whether the "meta" key was pressed when this mouse event occurred.

#### Implementation of

`WheelEvent.metaKey`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`metaKey`](FederatedMouseEvent.md#metakey)

***

### movement

> **movement**: [`Point`](Point.md)

Defined in: node\_modules/pixi.js/lib/events/FederatedMouseEvent.d.ts:80

The movement in this pointer relative to the last `mousemove` event.

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`movement`](FederatedMouseEvent.md#movement)

***

### nativeEvent

> **nativeEvent**: `MouseEvent` \| `PointerEvent` \| [`PixiTouch`](../interfaces/PixiTouch.md)

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:144

The native event that caused the foremost original event.

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`nativeEvent`](FederatedMouseEvent.md#nativeevent)

***

### NONE

> `readonly` **NONE**: `0` = `0`

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:279

The event propagation phase NONE that indicates that the event is not in any phase.

#### Default

```ts
0
```

#### Advanced

#### Implementation of

`WheelEvent.NONE`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`NONE`](FederatedMouseEvent.md#none)

***

### offset

> **offset**: [`Point`](Point.md)

Defined in: node\_modules/pixi.js/lib/events/FederatedMouseEvent.d.ts:86

The offset of the pointer coordinates w.r.t. target Container in world space. This is not supported at the moment.

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`offset`](FederatedMouseEvent.md#offset)

***

### originalEvent

> **originalEvent**: [`FederatedEvent`](FederatedEvent.md)\<`MouseEvent` \| `PointerEvent` \| [`PixiTouch`](../interfaces/PixiTouch.md)\>

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:146

The original event that caused this event, if any.

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`originalEvent`](FederatedMouseEvent.md#originalevent)

***

### page

> **page**: [`Point`](Point.md)

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:172

The coordinates of the event relative to the DOM document. This is a non-standard property.

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`page`](FederatedMouseEvent.md#page)

***

### path

> **path**: [`Container`](Container.md)\<[`ContainerChild`](../type-aliases/ContainerChild.md)\>[]

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:152

The composed path of the event's propagation. The `target` is at the end.

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`path`](FederatedMouseEvent.md#path)

***

### propagationImmediatelyStopped

> **propagationImmediatelyStopped**: `boolean`

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:150

Flags whether propagation was immediately stopped.

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`propagationImmediatelyStopped`](FederatedMouseEvent.md#propagationimmediatelystopped)

***

### propagationStopped

> **propagationStopped**: `boolean`

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:148

Flags whether propagation was stopped.

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`propagationStopped`](FederatedMouseEvent.md#propagationstopped)

***

### relatedTarget

> **relatedTarget**: `EventTarget`

Defined in: node\_modules/pixi.js/lib/events/FederatedMouseEvent.d.ts:58

This is currently not implemented in the Federated Events API.

#### Implementation of

`WheelEvent.relatedTarget`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`relatedTarget`](FederatedMouseEvent.md#relatedtarget)

***

### ~~returnValue~~

> **returnValue**: `boolean`

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:134

#### Deprecated

since 7.0.0

#### Implementation of

`WheelEvent.returnValue`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`returnValue`](FederatedMouseEvent.md#returnvalue)

***

### screen

> **screen**: [`Point`](Point.md)

Defined in: node\_modules/pixi.js/lib/events/FederatedMouseEvent.d.ts:101

The pointer coordinates in the renderer's [screen](AbstractRenderer.md#screen). This has slightly
different semantics than native PointerEvent screenX/screenY.

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`screen`](FederatedMouseEvent.md#screen)

***

### shiftKey

> **shiftKey**: `boolean`

Defined in: node\_modules/pixi.js/lib/events/FederatedMouseEvent.d.ts:60

Whether the "shift" key was pressed when this mouse event occurred.

#### Implementation of

`WheelEvent.shiftKey`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`shiftKey`](FederatedMouseEvent.md#shiftkey)

***

### ~~srcElement~~

> **srcElement**: `EventTarget`

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:136

#### Deprecated

since 7.0.0

#### Implementation of

`WheelEvent.srcElement`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`srcElement`](FederatedMouseEvent.md#srcelement)

***

### target

> **target**: [`Container`](Container.md)

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:138

The event target that this will be dispatched to.

#### Implementation of

`WheelEvent.target`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`target`](FederatedMouseEvent.md#target)

***

### timeStamp

> **timeStamp**: `number`

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:140

The timestamp of when the event was created.

#### Implementation of

`WheelEvent.timeStamp`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`timeStamp`](FederatedMouseEvent.md#timestamp)

***

### type

> **type**: `string`

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:142

The type of event, e.g. `"mouseup"`.

#### Implementation of

`WheelEvent.type`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`type`](FederatedMouseEvent.md#type)

***

### view

> **view**: `Window`

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:158

The global Window object.

#### Implementation of

`WheelEvent.view`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`view`](FederatedMouseEvent.md#view)

## Accessors

### clientX

#### Get Signature

> **get** **clientX**(): `number`

Defined in: node\_modules/pixi.js/lib/events/FederatedMouseEvent.d.ts:64

##### Returns

`number`

#### Implementation of

`WheelEvent.clientX`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`clientX`](FederatedMouseEvent.md#clientx)

***

### clientY

#### Get Signature

> **get** **clientY**(): `number`

Defined in: node\_modules/pixi.js/lib/events/FederatedMouseEvent.d.ts:66

##### Returns

`number`

#### Implementation of

`WheelEvent.clientY`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`clientY`](FederatedMouseEvent.md#clienty)

***

### data

#### Get Signature

> **get** **data**(): `this`

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:186

Fallback for the deprecated `InteractionEvent.data`.

##### Deprecated

since 7.0.0

##### Returns

`this`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`data`](FederatedMouseEvent.md#data)

***

### globalX

#### Get Signature

> **get** **globalX**(): `number`

Defined in: node\_modules/pixi.js/lib/events/FederatedMouseEvent.d.ts:94

##### Returns

`number`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`globalX`](FederatedMouseEvent.md#globalx)

***

### globalY

#### Get Signature

> **get** **globalY**(): `number`

Defined in: node\_modules/pixi.js/lib/events/FederatedMouseEvent.d.ts:96

##### Returns

`number`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`globalY`](FederatedMouseEvent.md#globaly)

***

### layerX

#### Get Signature

> **get** **layerX**(): `number`

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:168

##### Returns

`number`

#### Implementation of

`WheelEvent.layerX`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`layerX`](FederatedMouseEvent.md#layerx)

***

### layerY

#### Get Signature

> **get** **layerY**(): `number`

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:170

##### Returns

`number`

#### Implementation of

`WheelEvent.layerY`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`layerY`](FederatedMouseEvent.md#layery)

***

### movementX

#### Get Signature

> **get** **movementX**(): `number`

Defined in: node\_modules/pixi.js/lib/events/FederatedMouseEvent.d.ts:82

##### Returns

`number`

#### Implementation of

`WheelEvent.movementX`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`movementX`](FederatedMouseEvent.md#movementx)

***

### movementY

#### Get Signature

> **get** **movementY**(): `number`

Defined in: node\_modules/pixi.js/lib/events/FederatedMouseEvent.d.ts:84

##### Returns

`number`

#### Implementation of

`WheelEvent.movementY`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`movementY`](FederatedMouseEvent.md#movementy)

***

### offsetX

#### Get Signature

> **get** **offsetX**(): `number`

Defined in: node\_modules/pixi.js/lib/events/FederatedMouseEvent.d.ts:88

##### Returns

`number`

#### Implementation of

`WheelEvent.offsetX`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`offsetX`](FederatedMouseEvent.md#offsetx)

***

### offsetY

#### Get Signature

> **get** **offsetY**(): `number`

Defined in: node\_modules/pixi.js/lib/events/FederatedMouseEvent.d.ts:90

##### Returns

`number`

#### Implementation of

`WheelEvent.offsetY`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`offsetY`](FederatedMouseEvent.md#offsety)

***

### pageX

#### Get Signature

> **get** **pageX**(): `number`

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:174

##### Returns

`number`

#### Implementation of

`WheelEvent.pageX`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`pageX`](FederatedMouseEvent.md#pagex)

***

### pageY

#### Get Signature

> **get** **pageY**(): `number`

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:176

##### Returns

`number`

#### Implementation of

`WheelEvent.pageY`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`pageY`](FederatedMouseEvent.md#pagey)

***

### screenX

#### Get Signature

> **get** **screenX**(): `number`

Defined in: node\_modules/pixi.js/lib/events/FederatedMouseEvent.d.ts:106

The pointer coordinates in the renderer's screen. Alias for `screen.x`.

##### Returns

`number`

#### Implementation of

`WheelEvent.screenX`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`screenX`](FederatedMouseEvent.md#screenx)

***

### screenY

#### Get Signature

> **get** **screenY**(): `number`

Defined in: node\_modules/pixi.js/lib/events/FederatedMouseEvent.d.ts:111

The pointer coordinates in the renderer's screen. Alias for `screen.y`.

##### Returns

`number`

#### Implementation of

`WheelEvent.screenY`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`screenY`](FederatedMouseEvent.md#screeny)

***

### x

#### Get Signature

> **get** **x**(): `number`

Defined in: node\_modules/pixi.js/lib/events/FederatedMouseEvent.d.ts:71

Alias for [this.clientX](FederatedMouseEvent.md#clientx).

##### Returns

`number`

#### Implementation of

`WheelEvent.x`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`x`](FederatedMouseEvent.md#x)

***

### y

#### Get Signature

> **get** **y**(): `number`

Defined in: node\_modules/pixi.js/lib/events/FederatedMouseEvent.d.ts:76

Alias for [this.clientY](FederatedMouseEvent.md#clienty).

##### Returns

`number`

#### Implementation of

`WheelEvent.y`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`y`](FederatedMouseEvent.md#y)

## Methods

### composedPath()

> **composedPath**(): [`Container`](Container.md)\<[`ContainerChild`](../type-aliases/ContainerChild.md)\>[]

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:191

The propagation path for this event. Alias for [EventBoundary.propagationPath](EventBoundary.md#propagationpath).

#### Returns

[`Container`](Container.md)\<[`ContainerChild`](../type-aliases/ContainerChild.md)\>[]

#### Advanced

#### Implementation of

`WheelEvent.composedPath`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`composedPath`](FederatedMouseEvent.md#composedpath)

***

### getLocalPosition()

> **getLocalPosition**\<`P`\>(`container`, `point?`, `globalPos?`): `P`

Defined in: node\_modules/pixi.js/lib/events/FederatedMouseEvent.d.ts:140

Converts global coordinates into container-local coordinates.

This method transforms coordinates from world space to a container's local space,
useful for precise positioning and hit testing.

#### Type Parameters

##### P

`P` *extends* [`PointData`](../interfaces/PointData.md) = [`Point`](Point.md)

#### Parameters

##### container

[`Container`](Container.md)

The Container to get local coordinates for

##### point?

`P`

Optional Point object to store the result. If not provided, a new Point will be created

##### globalPos?

[`PointData`](../interfaces/PointData.md)

Optional custom global coordinates. If not provided, the event's global position is used

#### Returns

`P`

The local coordinates as a Point object

#### Example

```ts
// Basic usage - get local coordinates relative to a container
sprite.on('pointermove', (event: FederatedMouseEvent) => {
    // Get position relative to the sprite
    const localPos = event.getLocalPosition(sprite);
    console.log('Local position:', localPos.x, localPos.y);
});
// Using custom global coordinates
const customGlobal = new Point(100, 100);
sprite.on('pointermove', (event: FederatedMouseEvent) => {
    // Transform custom coordinates
    const localPos = event.getLocalPosition(sprite, undefined, customGlobal);
    console.log('Custom local position:', localPos.x, localPos.y);
});
```

#### See

 - [Container.worldTransform](Container.md#worldtransform) For the transformation matrix
 - [Point](Point.md) For the point class used to store coordinates

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`getLocalPosition`](FederatedMouseEvent.md#getlocalposition)

***

### getModifierState()

> **getModifierState**(`key`): `boolean`

Defined in: node\_modules/pixi.js/lib/events/FederatedMouseEvent.d.ts:145

Whether the modifier key was pressed when this event natively occurred.

#### Parameters

##### key

`string`

The modifier key.

#### Returns

`boolean`

#### Implementation of

`WheelEvent.getModifierState`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`getModifierState`](FederatedMouseEvent.md#getmodifierstate)

***

### preventDefault()

> **preventDefault**(): `void`

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:229

Prevent default behavior of both PixiJS and the user agent.

#### Returns

`void`

#### Example

```ts
sprite.on('click', (event) => {
    // Prevent both browser's default click behavior
    // and PixiJS's default handling
    event.preventDefault();

    // Custom handling
    customClickHandler();
});
```

#### Remarks

- Only works if the native event is cancelable
- Does not stop event propagation

#### Implementation of

`WheelEvent.preventDefault`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`preventDefault`](FederatedMouseEvent.md#preventdefault)

***

### stopImmediatePropagation()

> **stopImmediatePropagation**(): `void`

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:249

Stop this event from propagating to any additional listeners, including those
on the current target and any following targets in the propagation path.

#### Returns

`void`

#### Example

```ts
container.on('pointerdown', (event) => {
    // Stop all further event handling
    event.stopImmediatePropagation();

    // These handlers won't be called:
    // - Other pointerdown listeners on this container
    // - Any pointerdown listeners on parent containers
});
```

#### Remarks

- Immediately stops all event propagation
- Prevents other listeners on same target from being called
- More aggressive than stopPropagation()

#### Implementation of

`WheelEvent.stopImmediatePropagation`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`stopImmediatePropagation`](FederatedMouseEvent.md#stopimmediatepropagation)

***

### stopPropagation()

> **stopPropagation**(): `void`

Defined in: node\_modules/pixi.js/lib/events/FederatedEvent.d.ts:273

Stop this event from propagating to the next target in the propagation path.
The rest of the listeners on the current target will still be notified.

#### Returns

`void`

#### Example

```ts
child.on('pointermove', (event) => {
    // Handle event on child
    updateChild();

    // Prevent parent handlers from being called
    event.stopPropagation();
});

// This won't be called if child handles the event
parent.on('pointermove', (event) => {
    updateParent();
});
```

#### Remarks

- Stops event bubbling to parent containers
- Does not prevent other listeners on same target
- Less aggressive than stopImmediatePropagation()

#### Implementation of

`WheelEvent.stopPropagation`

#### Inherited from

[`FederatedMouseEvent`](FederatedMouseEvent.md).[`stopPropagation`](FederatedMouseEvent.md#stoppropagation)
