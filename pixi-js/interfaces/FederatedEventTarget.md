[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / FederatedEventTarget

# ~~Interface: FederatedEventTarget~~

Defined in: node\_modules/pixi.js/lib/events/deprecatedTypes.d.ts:9

**`Internal`**

A simplified shape of an interactive object for the `eventTarget` property of a [FederatedEvent](../classes/FederatedEvent.md)

## Deprecated

since 8.1.4

## Extends

- [`EventEmitter`](../classes/EventEmitter.md).`EventTarget`.`Required`\<[`FederatedOptions`](FederatedOptions.md)\>

## Properties

### ~~\_internalEventMode~~

> **\_internalEventMode**: [`EventMode`](../type-aliases/EventMode.md)

Defined in: node\_modules/pixi.js/lib/events/deprecatedTypes.d.ts:14

***

### ~~children?~~

> `readonly` `optional` **children?**: readonly `FederatedEventTarget`[]

Defined in: node\_modules/pixi.js/lib/events/deprecatedTypes.d.ts:13

The children of this event target.

***

### ~~cursor~~

> **cursor**: [`Cursor`](../type-aliases/Cursor.md) \| `string` & `object`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:187

The cursor style to display when the mouse pointer is hovering over the object.
Accepts any valid CSS cursor value or custom cursor URL.

#### Example

```ts
// Common cursor types
sprite.cursor = 'pointer';     // Hand cursor for clickable elements
sprite.cursor = 'grab';        // Grab cursor for draggable elements
sprite.cursor = 'crosshair';   // Precise cursor for selection
sprite.cursor = 'not-allowed'; // Indicate disabled state

// Direction cursors
sprite.cursor = 'n-resize';    // North resize
sprite.cursor = 'ew-resize';   // East-west resize
sprite.cursor = 'nesw-resize'; // Northeast-southwest resize

// Custom cursor with fallback
sprite.cursor = 'url("custom.png"), auto';
sprite.cursor = 'url("cursor.cur") 2 2, pointer'; // With hotspot offset
```

#### Default

```ts
undefined
```

#### See

 - [EventSystem.cursorStyles](../classes/EventSystem.md#cursorstyles) For setting global cursor styles
 - [https://developer.mozilla.org/en-US/docs/Web/CSS/cursor](https://developer.mozilla.org/en-US/docs/Web/CSS/cursor) MDN Cursor Documentation

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`cursor`](FederatedOptions.md#cursor)

***

### ~~eventMode~~

> **eventMode**: [`EventMode`](../type-aliases/EventMode.md)

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:225

Enable interaction events for the Container. Touch, pointer and mouse events are supported.

#### Example

```ts
const sprite = new Sprite(texture);

// Enable standard interaction (like buttons)
sprite.eventMode = 'static';
sprite.on('pointerdown', () => console.log('clicked!'));

// Enable for moving objects
sprite.eventMode = 'dynamic';
sprite.on('pointermove', () => updatePosition());

// Disable all interaction
sprite.eventMode = 'none';

// Only allow child interactions
sprite.eventMode = 'passive';
```

Available modes:

- `'none'`: Ignores all interaction events, even on its children. Best for pure visuals.
- `'passive'`: **(default)** Does not emit events and ignores hit testing on itself and non-interactive
children. Interactive children will still emit events.
- `'auto'`: Does not emit events but is hit tested if parent is interactive. Same as `interactive = false` in v7.
- `'static'`: Emit events and is hit tested. Same as `interactive = true` in v7. Best for buttons/UI.
- `'dynamic'`: Like static but also receives synthetic events when pointer is idle. Best for moving objects.

Performance tips:
- Use `'none'` for pure visual elements
- Use `'passive'` for containers with some interactive children
- Use `'static'` for standard UI elements
- Use `'dynamic'` only when needed for moving/animated elements

#### Since

7.2.0

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`eventMode`](FederatedOptions.md#eventmode)

***

### ~~hitArea~~

> **hitArea**: [`IHitArea`](IHitArea.md) \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:297

Defines a custom hit area for pointer interaction testing. When set, this shape will be used
for hit testing instead of the container's standard bounds.

#### Example

```ts
import { Rectangle, Circle, Sprite } from 'pixi.js';

// Rectangular hit area
const button = new Sprite(texture);
button.eventMode = 'static';
button.hitArea = new Rectangle(0, 0, 100, 50);

// Circular hit area
const icon = new Sprite(texture);
icon.eventMode = 'static';
icon.hitArea = new Circle(32, 32, 32);

// Custom hit area with polygon
const custom = new Sprite(texture);
custom.eventMode = 'static';
custom.hitArea = new Polygon([0,0, 100,0, 100,100, 0,100]);

// Custom hit testing logic
sprite.hitArea = {
    contains(x: number, y: number) {
        // Custom collision detection
        return x >= 0 && x <= width && y >= 0 && y <= height;
    }
};
```

#### Remarks

- Takes precedence over the container's bounds for hit testing
- Can improve performance by simplifying collision checks
- Useful for irregular shapes or precise click areas

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`hitArea`](FederatedOptions.md#hitarea)

***

### ~~interactive~~

> **interactive**: `boolean`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:238

Whether this object should fire UI events. This is an alias for `eventMode` set to `'static'` or `'passive'`.
Setting this to true will enable interaction events like `pointerdown`, `click`, etc.
Setting it to false will disable all interaction events on this object.

#### See

[Container.eventMode](FederatedOptions.md#eventmode)

#### Example

```ts
// Enable interaction events
sprite.interactive = true;  // Sets eventMode = 'static'
sprite.interactive = false; // Sets eventMode = 'passive'
```

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`interactive`](FederatedOptions.md#interactive)

***

### ~~interactiveChildren~~

> **interactiveChildren**: `boolean`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:261

Controls whether children of this container can receive pointer events.

Setting this to false allows PixiJS to skip hit testing on all children,
improving performance for containers with many non-interactive children.

#### Default

```ts
true
```

#### Example

```ts
// Container with many visual-only children
const container = new Container();
container.interactiveChildren = false; // Skip hit testing children

// Menu with interactive buttons
const menu = new Container();
menu.interactiveChildren = true; // Test all children
menu.addChild(button1, button2, button3);

// Performance optimization
background.interactiveChildren = false;
foreground.interactiveChildren = true;
```

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`interactiveChildren`](FederatedOptions.md#interactivechildren)

***

### ~~isInteractive~~

> **isInteractive**: () => `boolean`

Defined in: node\_modules/pixi.js/lib/events/deprecatedTypes.d.ts:16

Returns true if the Container has interactive 'static' or 'dynamic'

#### Returns

`boolean`

***

### ~~onclick~~

> **onclick**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:317

Property-based event handler for the `click` event.
Fired when a pointer device (mouse, touch, etc.) completes a click action.

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';

// Using emitter handler
sprite.on('click', (event) => {
   console.log('Sprite clicked at:', event.global.x, event.global.y);
});
// Using property-based handler
sprite.onclick = (event) => {
    console.log('Clicked at:', event.global.x, event.global.y);
};
```

#### Default

```ts
null
```

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`onclick`](FederatedOptions.md#onclick)

***

### ~~onglobalmousemove~~

> **onglobalmousemove**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:430

Property-based event handler for the `globalmousemove` event.

Fired when the mouse moves anywhere, regardless of whether the pointer is over this object.
The object must have `eventMode` set to 'static' or 'dynamic' to receive this event.

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';

// Using emitter handler
sprite.on('globalmousemove', (event) => {
    // Move sprite to mouse position
    sprite.position.copyFrom(event.global);
});
// Using property-based handler
sprite.onglobalmousemove = (event) => {
    // Move sprite to mouse position
    sprite.position.copyFrom(event.global);
};
```

#### Default

```ts
null
```

#### Remarks

- Fires even when the mouse is outside the object's bounds
- Useful for drag operations or global mouse tracking
- Must have `eventMode` set appropriately to receive events
- Part of the global move events family along with `globalpointermove` and `globaltouchmove`

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`onglobalmousemove`](FederatedOptions.md#onglobalmousemove)

***

### ~~onglobalpointermove~~

> **onglobalpointermove**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:637

Property-based event handler for the `globalpointermove` event.

Fired when the pointer moves anywhere, regardless of whether the pointer is over this object.
The object must have `eventMode` set to 'static' or 'dynamic' to receive this event.

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';

// Using emitter handler
sprite.on('globalpointermove', (event) => {
    sprite.position.set(event.global.x, event.global.y);
});
// Using property-based handler
sprite.onglobalpointermove = (event) => {
    sprite.position.set(event.global.x, event.global.y);
};
```

#### Default

```ts
null
```

#### Remarks

- Fires even when the mouse is outside the object's bounds
- Useful for drag operations or global mouse tracking
- Must have `eventMode` set appropriately to receive events
- Part of the global move events family along with `globalpointermove` and `globaltouchmove`

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`onglobalpointermove`](FederatedOptions.md#onglobalpointermove)

***

### ~~onglobaltouchmove~~

> **onglobaltouchmove**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:947

Property-based event handler for the `globaltouchmove` event.

Fired when a touch interaction moves anywhere, regardless of whether the pointer is over this object.
The object must have `eventMode` set to 'static' or 'dynamic' to receive this event.

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';

// Using emitter handler
sprite.on('globaltouchmove', (event) => {
    sprite.position.set(event.global.x, event.global.y);
});
// Using property-based handler
sprite.onglobaltouchmove = (event) => {
    sprite.position.set(event.global.x, event.global.y);
};
```

#### Default

```ts
null
```

#### Remarks

- Fires even when the touch is outside the object's bounds
- Useful for drag operations or global touch tracking
- Must have `eventMode` set appropriately to receive events
- Part of the global move events family along with `globalpointermove` and `globalmousemove`

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`onglobaltouchmove`](FederatedOptions.md#onglobaltouchmove)

***

### ~~onmousedown~~

> **onmousedown**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:339

Property-based event handler for the `mousedown` event.
Fired when a mouse button is pressed while the pointer is over the object.

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';

// Using emitter handler
sprite.on('mousedown', (event) => {
   sprite.alpha = 0.5; // Visual feedback
   console.log('Mouse button:', event.button);
});
// Using property-based handler
sprite.onmousedown = (event) => {
    sprite.alpha = 0.5; // Visual feedback
    console.log('Mouse button:', event.button);
};
```

#### Default

```ts
null
```

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`onmousedown`](FederatedOptions.md#onmousedown)

***

### ~~onmouseenter~~

> **onmouseenter**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:359

Property-based event handler for the `mouseenter` event.
Fired when the mouse pointer enters the bounds of the object. Does not bubble.

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';

// Using emitter handler
sprite.on('mouseenter', (event) => {
    sprite.scale.set(1.1);
});
// Using property-based handler
sprite.onmouseenter = (event) => {
    sprite.scale.set(1.1);
};
```

#### Default

```ts
null
```

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`onmouseenter`](FederatedOptions.md#onmouseenter)

***

### ~~onmouseleave~~

> **onmouseleave**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:379

Property-based event handler for the `mouseleave` event.
Fired when the pointer leaves the bounds of the display object. Does not bubble.

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';

// Using emitter handler
sprite.on('mouseleave', (event) => {
   sprite.scale.set(1.0);
});
// Using property-based handler
sprite.onmouseleave = (event) => {
    sprite.scale.set(1.0);
};
```

#### Default

```ts
null
```

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`onmouseleave`](FederatedOptions.md#onmouseleave)

***

### ~~onmousemove~~

> **onmousemove**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:401

Property-based event handler for the `mousemove` event.
Fired when the pointer moves while over the display object.

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';

// Using emitter handler
sprite.on('mousemove', (event) => {
   // Get coordinates relative to the sprite
  console.log('Local:', event.getLocalPosition(sprite));
});
// Using property-based handler
sprite.onmousemove = (event) => {
    // Get coordinates relative to the sprite
    console.log('Local:', event.getLocalPosition(sprite));
};
```

#### Default

```ts
null
```

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`onmousemove`](FederatedOptions.md#onmousemove)

***

### ~~onmouseout~~

> **onmouseout**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:450

Property-based event handler for the `mouseout` event.
Fired when the pointer moves out of the bounds of the display object.

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';

// Using emitter handler
sprite.on('mouseout', (event) => {
   sprite.scale.set(1.0);
});
// Using property-based handler
sprite.onmouseout = (event) => {
    sprite.scale.set(1.0);
};
```

#### Default

```ts
null
```

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`onmouseout`](FederatedOptions.md#onmouseout)

***

### ~~onmouseover~~

> **onmouseover**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:470

Property-based event handler for the `mouseover` event.
Fired when the pointer moves onto the bounds of the display object.

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';

// Using emitter handler
sprite.on('mouseover', (event) => {
     sprite.scale.set(1.1);
});
// Using property-based handler
sprite.onmouseover = (event) => {
    sprite.scale.set(1.1);
};
```

#### Default

```ts
null
```

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`onmouseover`](FederatedOptions.md#onmouseover)

***

### ~~onmouseup~~

> **onmouseup**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:490

Property-based event handler for the `mouseup` event.
Fired when a mouse button is released over the display object.

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';

// Using emitter handler
sprite.on('mouseup', (event) => {
    sprite.scale.set(1.0);
});
// Using property-based handler
sprite.onmouseup = (event) => {
     sprite.scale.set(1.0);
};
```

#### Default

```ts
null
```

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`onmouseup`](FederatedOptions.md#onmouseup)

***

### ~~onmouseupoutside~~

> **onmouseupoutside**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:511

Property-based event handler for the `mouseupoutside` event.
Fired when a mouse button is released outside the display object that initially
registered a mousedown.

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';

// Using emitter handler
sprite.on('mouseupoutside', (event) => {
    sprite.scale.set(1.0);
});
// Using property-based handler
sprite.onmouseupoutside = (event) => {
    sprite.scale.set(1.0);
};
```

#### Default

```ts
null
```

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`onmouseupoutside`](FederatedOptions.md#onmouseupoutside)

***

### ~~onpointercancel~~

> **onpointercancel**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:531

Property-based event handler for the `pointercancel` event.
Fired when a pointer device interaction is canceled or lost.

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';

// Using emitter handler
sprite.on('pointercancel', (event) => {
    sprite.scale.set(1.0);
});
// Using property-based handler
sprite.onpointercancel = (event) => {
    sprite.scale.set(1.0);
};
```

#### Default

```ts
null
```

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`onpointercancel`](FederatedOptions.md#onpointercancel)

***

### ~~onpointerdown~~

> **onpointerdown**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:551

Property-based event handler for the `pointerdown` event.
Fired when a pointer device button (mouse, touch, pen, etc.) is pressed.

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';

// Using emitter handler
sprite.on('pointerdown', (event) => {
    sprite.position.set(event.global.x, event.global.y);
});
// Using property-based handler
sprite.onpointerdown = (event) => {
    sprite.position.set(event.global.x, event.global.y);
};
```

#### Default

```ts
null
```

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`onpointerdown`](FederatedOptions.md#onpointerdown)

***

### ~~onpointerenter~~

> **onpointerenter**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:571

Property-based event handler for the `pointerenter` event.
Fired when a pointer device enters the bounds of the display object. Does not bubble.

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';

// Using emitter handler
sprite.on('pointerenter', (event) => {
    sprite.scale.set(1.2);
});
// Using property-based handler
sprite.onpointerenter = (event) => {
    sprite.scale.set(1.2);
};
```

#### Default

```ts
null
```

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`onpointerenter`](FederatedOptions.md#onpointerenter)

***

### ~~onpointerleave~~

> **onpointerleave**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:590

Property-based event handler for the `pointerleave` event.
Fired when a pointer device leaves the bounds of the display object. Does not bubble.

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';
// Using emitter handler
sprite.on('pointerleave', (event) => {
    sprite.scale.set(1.0);
});
// Using property-based handler
sprite.onpointerleave = (event) => {
    sprite.scale.set(1.0);
};
```

#### Default

```ts
null
```

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`onpointerleave`](FederatedOptions.md#onpointerleave)

***

### ~~onpointermove~~

> **onpointermove**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:610

Property-based event handler for the `pointermove` event.
Fired when a pointer device moves while over the display object.

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';

// Using emitter handler
sprite.on('pointermove', (event) => {
    sprite.position.set(event.global.x, event.global.y);
});
// Using property-based handler
sprite.onpointermove = (event) => {
    sprite.position.set(event.global.x, event.global.y);
};
```

#### Default

```ts
null
```

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`onpointermove`](FederatedOptions.md#onpointermove)

***

### ~~onpointerout~~

> **onpointerout**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:657

Property-based event handler for the `pointerout` event.
Fired when the pointer moves out of the bounds of the display object.

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';

// Using emitter handler
sprite.on('pointerout', (event) => {
   sprite.scale.set(1.0);
});
// Using property-based handler
sprite.onpointerout = (event) => {
   sprite.scale.set(1.0);
};
```

#### Default

```ts
null
```

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`onpointerout`](FederatedOptions.md#onpointerout)

***

### ~~onpointerover~~

> **onpointerover**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:677

Property-based event handler for the `pointerover` event.
Fired when the pointer moves over the bounds of the display object.

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';

// Using emitter handler
sprite.on('pointerover', (event) => {
    sprite.scale.set(1.2);
});
// Using property-based handler
sprite.onpointerover = (event) => {
    sprite.scale.set(1.2);
};
```

#### Default

```ts
null
```

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`onpointerover`](FederatedOptions.md#onpointerover)

***

### ~~onpointertap~~

> **onpointertap**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:697

Property-based event handler for the `pointertap` event.
Fired when a pointer device completes a tap action (e.g., touch or mouse click).

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';

// Using emitter handler
sprite.on('pointertap', (event) => {
    console.log('Sprite tapped at:', event.global.x, event.global.y);
});
// Using property-based handler
sprite.onpointertap = (event) => {
    console.log('Sprite tapped at:', event.global.x, event.global.y);
};
```

#### Default

```ts
null
```

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`onpointertap`](FederatedOptions.md#onpointertap)

***

### ~~onpointerup~~

> **onpointerup**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:717

Property-based event handler for the `pointerup` event.
Fired when a pointer device button (mouse, touch, pen, etc.) is released.

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';

// Using emitter handler
sprite.on('pointerup', (event) => {
    sprite.scale.set(1.0);
});
// Using property-based handler
sprite.onpointerup = (event) => {
    sprite.scale.set(1.0);
};
```

#### Default

```ts
null
```

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`onpointerup`](FederatedOptions.md#onpointerup)

***

### ~~onpointerupoutside~~

> **onpointerupoutside**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:738

Property-based event handler for the `pointerupoutside` event.
Fired when a pointer device button is released outside the bounds of the display object
that initially registered a pointerdown.

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';

// Using emitter handler
sprite.on('pointerupoutside', (event) => {
    sprite.scale.set(1.0);
});
// Using property-based handler
sprite.onpointerupoutside = (event) => {
    sprite.scale.set(1.0);
};
```

#### Default

```ts
null
```

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`onpointerupoutside`](FederatedOptions.md#onpointerupoutside)

***

### ~~onrightclick~~

> **onrightclick**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:758

Property-based event handler for the `rightclick` event.
Fired when a right-click (context menu) action is performed on the object.

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';

// Using emitter handler
sprite.on('rightclick', (event) => {
    console.log('Right-clicked at:', event.global.x, event.global.y);
});
// Using property-based handler
sprite.onrightclick = (event) => {
    console.log('Right-clicked at:', event.global.x, event.global.y);
};
```

#### Default

```ts
null
```

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`onrightclick`](FederatedOptions.md#onrightclick)

***

### ~~onrightdown~~

> **onrightdown**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:778

Property-based event handler for the `rightdown` event.
Fired when a right mouse button is pressed down over the display object.

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';

// Using emitter handler
sprite.on('rightdown', (event) => {
    sprite.scale.set(0.9);
});
// Using property-based handler
sprite.onrightdown = (event) => {
    sprite.scale.set(0.9);
};
```

#### Default

```ts
null
```

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`onrightdown`](FederatedOptions.md#onrightdown)

***

### ~~onrightup~~

> **onrightup**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:798

Property-based event handler for the `rightup` event.
Fired when a right mouse button is released over the display object.

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';

// Using emitter handler
sprite.on('rightup', (event) => {
    sprite.scale.set(1.0);
});
// Using property-based handler
sprite.onrightup = (event) => {
    sprite.scale.set(1.0);
};
```

#### Default

```ts
null
```

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`onrightup`](FederatedOptions.md#onrightup)

***

### ~~onrightupoutside~~

> **onrightupoutside**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:819

Property-based event handler for the `rightupoutside` event.
Fired when a right mouse button is released outside the bounds of the display object
that initially registered a rightdown.

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';

// Using emitter handler
sprite.on('rightupoutside', (event) => {
    sprite.scale.set(1.0);
});
// Using property-based handler
sprite.onrightupoutside = (event) => {
    sprite.scale.set(1.0);
};
```

#### Default

```ts
null
```

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`onrightupoutside`](FederatedOptions.md#onrightupoutside)

***

### ~~ontap~~

> **ontap**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:839

Property-based event handler for the `tap` event.
Fired when a tap action (touch) is completed on the object.

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';

// Using emitter handler
sprite.on('tap', (event) => {
    console.log('Sprite tapped at:', event.global.x, event.global.y);
});
// Using property-based handler
sprite.ontap = (event) => {
    console.log('Sprite tapped at:', event.global.x, event.global.y);
};
```

#### Default

```ts
null
```

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`ontap`](FederatedOptions.md#ontap)

***

### ~~ontouchcancel~~

> **ontouchcancel**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:859

Property-based event handler for the `touchcancel` event.
Fired when a touch interaction is canceled, such as when the touch is interrupted.

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';

// Using emitter handler
sprite.on('touchcancel', (event) => {
    console.log('Touch canceled at:', event.global.x, event.global.y);
});
// Using property-based handler
sprite.ontouchcancel = (event) => {
    console.log('Touch canceled at:', event.global.x, event.global.y);
};
```

#### Default

```ts
null
```

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`ontouchcancel`](FederatedOptions.md#ontouchcancel)

***

### ~~ontouchend~~

> **ontouchend**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:879

Property-based event handler for the `touchend` event.
Fired when a touch interaction ends, such as when the finger is lifted from the screen.

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';

// Using emitter handler
sprite.on('touchend', (event) => {
    sprite.scale.set(1.0);
});
// Using property-based handler
sprite.ontouchend = (event) => {
   sprite.scale.set(1.0);
};
```

#### Default

```ts
null
```

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`ontouchend`](FederatedOptions.md#ontouchend)

***

### ~~ontouchendoutside~~

> **ontouchendoutside**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:900

Property-based event handler for the `touchendoutside` event.
Fired when a touch interaction ends outside the bounds of the display object
that initially registered a touchstart.

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';

// Using emitter handler
sprite.on('touchendoutside', (event) => {
    sprite.scale.set(1.0);
});
// Using property-based handler
sprite.ontouchendoutside = (event) => {
    sprite.scale.set(1.0);
};
```

#### Default

```ts
null
```

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`ontouchendoutside`](FederatedOptions.md#ontouchendoutside)

***

### ~~ontouchmove~~

> **ontouchmove**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:920

Property-based event handler for the `touchmove` event.
Fired when a touch interaction moves while over the display object.

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';

// Using emitter handler
sprite.on('touchmove', (event) => {
    sprite.position.set(event.global.x, event.global.y);
});
// Using property-based handler
sprite.ontouchmove = (event) => {
    sprite.position.set(event.global.x, event.global.y);
};
```

#### Default

```ts
null
```

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`ontouchmove`](FederatedOptions.md#ontouchmove)

***

### ~~ontouchstart~~

> **ontouchstart**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:967

Property-based event handler for the `touchstart` event.
Fired when a touch interaction starts, such as when a finger touches the screen.

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';

// Using emitter handler
sprite.on('touchstart', (event) => {
    sprite.scale.set(0.9);
});
// Using property-based handler
sprite.ontouchstart = (event) => {
    sprite.scale.set(0.9);
};
```

#### Default

```ts
null
```

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`ontouchstart`](FederatedOptions.md#ontouchstart)

***

### ~~onwheel~~

> **onwheel**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedWheelEvent`](../classes/FederatedWheelEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:989

Property-based event handler for the `wheel` event.
Fired when the mouse wheel is scrolled while over the display object.

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';

// Using emitter handler
sprite.on('wheel', (event) => {
    sprite.scale.x += event.deltaY * 0.01; // Zoom in/out
    sprite.scale.y += event.deltaY * 0.01; // Zoom in/out
});
// Using property-based handler
sprite.onwheel = (event) => {
    sprite.scale.x += event.deltaY * 0.01; // Zoom in/out
    sprite.scale.y += event.deltaY * 0.01; // Zoom in/out
};
```

#### Default

```ts
null
```

#### Inherited from

[`FederatedOptions`](FederatedOptions.md).[`onwheel`](FederatedOptions.md#onwheel)

***

### ~~parent?~~

> `readonly` `optional` **parent?**: `FederatedEventTarget`

Defined in: node\_modules/pixi.js/lib/events/deprecatedTypes.d.ts:11

The parent of this event target.

## Methods

### ~~addEventListener()~~

> **addEventListener**(`type`, `callback`, `options?`): `void`

Defined in: node\_modules/typescript/lib/lib.dom.d.ts:11569

The **`addEventListener()`** method of the EventTarget interface sets up a function that will be called whenever the specified event is delivered to the target.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/EventTarget/addEventListener)

#### Parameters

##### type

`string`

##### callback

`EventListenerOrEventListenerObject` \| `null`

##### options?

`boolean` \| `AddEventListenerOptions`

#### Returns

`void`

#### Inherited from

`EventTarget.addEventListener`

***

### ~~addListener()~~

> **addListener**\<`T`\>(`event`, `fn`, `context?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:45

#### Type Parameters

##### T

`T` *extends* `string` \| `symbol`

#### Parameters

##### event

`T`

##### fn

(...`args`) => `void`

##### context?

`any`

#### Returns

`this`

#### Inherited from

`EventEmitter.addListener`

***

### ~~dispatchEvent()~~

> **dispatchEvent**(`event`): `boolean`

Defined in: node\_modules/typescript/lib/lib.dom.d.ts:11575

The **`dispatchEvent()`** method of the EventTarget sends an Event to the object, (synchronously) invoking the affected event listeners in the appropriate order.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/EventTarget/dispatchEvent)

#### Parameters

##### event

`Event`

#### Returns

`boolean`

#### Inherited from

`EventTarget.dispatchEvent`

***

### ~~emit()~~

> **emit**\<`T`\>(`event`, ...`args`): `boolean`

Defined in: node\_modules/eventemitter3/index.d.ts:32

Calls each of the listeners registered for a given event.

#### Type Parameters

##### T

`T` *extends* `string` \| `symbol`

#### Parameters

##### event

`T`

##### args

...`any`[]

#### Returns

`boolean`

#### Inherited from

`EventEmitter.emit`

***

### ~~eventNames()~~

> **eventNames**(): (`string` \| `symbol`)[]

Defined in: node\_modules/eventemitter3/index.d.ts:15

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

(`string` \| `symbol`)[]

#### Inherited from

`EventEmitter.eventNames`

***

### ~~listenerCount()~~

> **listenerCount**(`event`): `number`

Defined in: node\_modules/eventemitter3/index.d.ts:27

Return the number of listeners listening to a given event.

#### Parameters

##### event

`string` \| `symbol`

#### Returns

`number`

#### Inherited from

`EventEmitter.listenerCount`

***

### ~~listeners()~~

> **listeners**\<`T`\>(`event`): (...`args`) => `void`[]

Defined in: node\_modules/eventemitter3/index.d.ts:20

Return the listeners registered for a given event.

#### Type Parameters

##### T

`T` *extends* `string` \| `symbol`

#### Parameters

##### event

`T`

#### Returns

(...`args`) => `void`[]

#### Inherited from

`EventEmitter.listeners`

***

### ~~off()~~

> **off**\<`T`\>(`event`, `fn?`, `context?`, `once?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:69

#### Type Parameters

##### T

`T` *extends* `string` \| `symbol`

#### Parameters

##### event

`T`

##### fn?

(...`args`) => `void`

##### context?

`any`

##### once?

`boolean`

#### Returns

`this`

#### Inherited from

`EventEmitter.off`

***

### ~~on()~~

> **on**\<`T`\>(`event`, `fn`, `context?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:40

Add a listener for a given event.

#### Type Parameters

##### T

`T` *extends* `string` \| `symbol`

#### Parameters

##### event

`T`

##### fn

(...`args`) => `void`

##### context?

`any`

#### Returns

`this`

#### Inherited from

`EventEmitter.on`

***

### ~~once()~~

> **once**\<`T`\>(`event`, `fn`, `context?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:54

Add a one-time listener for a given event.

#### Type Parameters

##### T

`T` *extends* `string` \| `symbol`

#### Parameters

##### event

`T`

##### fn

(...`args`) => `void`

##### context?

`any`

#### Returns

`this`

#### Inherited from

`EventEmitter.once`

***

### ~~removeAllListeners()~~

> **removeAllListeners**(`event?`): `this`

Defined in: node\_modules/pixi.js/lib/events/deprecatedTypes.d.ts:18

Remove all listeners, or those of the specified event.

#### Parameters

##### event?

`string` \| `symbol`

#### Returns

`this`

#### Overrides

`EventEmitter.removeAllListeners`

***

### ~~removeEventListener()~~

> **removeEventListener**(`type`, `callback`, `options?`): `void`

Defined in: node\_modules/typescript/lib/lib.dom.d.ts:11581

The **`removeEventListener()`** method of the EventTarget interface removes an event listener previously registered with EventTarget.addEventListener() from the target.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/EventTarget/removeEventListener)

#### Parameters

##### type

`string`

##### callback

`EventListenerOrEventListenerObject` \| `null`

##### options?

`boolean` \| `EventListenerOptions`

#### Returns

`void`

#### Inherited from

`EventTarget.removeEventListener`

***

### ~~removeListener()~~

> **removeListener**\<`T`\>(`event`, `fn?`, `context?`, `once?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:63

Remove the listeners of a given event.

#### Type Parameters

##### T

`T` *extends* `string` \| `symbol`

#### Parameters

##### event

`T`

##### fn?

(...`args`) => `void`

##### context?

`any`

##### once?

`boolean`

#### Returns

`this`

#### Inherited from

`EventEmitter.removeListener`
