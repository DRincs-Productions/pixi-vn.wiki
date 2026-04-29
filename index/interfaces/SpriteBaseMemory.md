[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [index](../README.md) / SpriteBaseMemory

# Interface: SpriteBaseMemory

Defined in: [src/canvas/interfaces/memory/SpriteMemory.ts:7](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/interfaces/memory/SpriteMemory.ts#L7)

Options for configuring a Sprite instance. Defines the texture, anchor point, and rendering behavior.

## Example

```ts
// Create a basic sprite with texture
const sprite = new Sprite({
    texture: Texture.from('sprite.png')
});

// Create a centered sprite with rounded position
const centeredSprite = new Sprite({
    texture: Texture.from('centered.png'),
    anchor: 0.5,        // Center point
    roundPixels: true,  // Crisp rendering
    x: 100,            // Position from ViewContainerOptions
    y: 100
});

// Create a sprite with specific anchor points
const anchoredSprite = new Sprite({
    texture: Texture.from('corner.png'),
    anchor: {
        x: 1,  // Right-aligned
        y: 0   // Top-aligned
    }
});
```

## Standard

## No Inherit Doc

## Extends

- [`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`CanvasBaseItemMemory`](CanvasBaseItemMemory.md).[`ListenerExtensionMemory`](ListenerExtensionMemory.md).[`AdditionalPositionsExtensionProps`](AdditionalPositionsExtensionProps.md)

## Extended by

- [`ImageSpriteMemory`](ImageSpriteMemory.md)
- [`SpriteMemory`](SpriteMemory.md)

## Properties

### accessible?

> `optional` **accessible?**: `boolean`

Defined in: node\_modules/pixi.js/lib/accessibility/accessibilityTarget.d.ts:31

Flag for if the object is accessible. If true AccessibilityManager will overlay a
shadow div with attributes set

#### Default

```ts
false
```

#### Example

```js
const container = new Container();
container.accessible = true;
```

#### Inherited from

[`AccessibleOptions`](../../pixi-js/interfaces/AccessibleOptions.md).[`accessible`](../../pixi-js/interfaces/AccessibleOptions.md#accessible)

***

### accessibleChildren?

> `optional` **accessibleChildren?**: `boolean`

Defined in: node\_modules/pixi.js/lib/accessibility/accessibilityTarget.d.ts:126

Setting to false will prevent any children inside this container to
be accessible. Defaults to true.

#### Default

```ts
true
```

#### Example

```js
const container = new Container();
container.accessible = true;
container.accessibleChildren = false; // This will prevent any children from being accessible

const sprite = new Sprite(texture);
sprite.accessible = true; // This will not work since accessibleChildren is false
```

#### Inherited from

[`AccessibleOptions`](../../pixi-js/interfaces/AccessibleOptions.md).[`accessibleChildren`](../../pixi-js/interfaces/AccessibleOptions.md#accessiblechildren)

***

### accessibleHint?

> `optional` **accessibleHint?**: `string` \| `null`

Defined in: node\_modules/pixi.js/lib/accessibility/accessibilityTarget.d.ts:56

Sets the aria-label attribute of the shadow div

#### Default

```ts
null
```

#### Advanced

#### Example

```js
const container = new Container();
container.accessible = true;
container.accessibleHint = 'This is a container';
```

#### Inherited from

[`AccessibleOptions`](../../pixi-js/interfaces/AccessibleOptions.md).[`accessibleHint`](../../pixi-js/interfaces/AccessibleOptions.md#accessiblehint)

***

### accessiblePointerEvents?

> `optional` **accessiblePointerEvents?**: [`PointerEvents`](../../pixi-js/type-aliases/PointerEvents.md)

Defined in: node\_modules/pixi.js/lib/accessibility/accessibilityTarget.d.ts:100

Specify the pointer-events the accessible div will use
Defaults to auto.

#### Default

```ts
'auto'
```

#### Advanced

#### Example

```js
const container = new Container();
container.accessible = true;
container.accessiblePointerEvents = 'none'; // or 'auto', 'visiblePainted', etc.
```

#### Inherited from

[`AccessibleOptions`](../../pixi-js/interfaces/AccessibleOptions.md).[`accessiblePointerEvents`](../../pixi-js/interfaces/AccessibleOptions.md#accessiblepointerevents)

***

### accessibleText?

> `optional` **accessibleText?**: `string` \| `null`

Defined in: node\_modules/pixi.js/lib/accessibility/accessibilityTarget.d.ts:111

Sets the text content of the shadow

#### Default

```ts
null
```

#### Example

```js
const container = new Container();
container.accessible = true;
container.accessibleText = 'This is a container';
```

#### Inherited from

[`AccessibleOptions`](../../pixi-js/interfaces/AccessibleOptions.md).[`accessibleText`](../../pixi-js/interfaces/AccessibleOptions.md#accessibletext)

***

### accessibleTitle?

> `optional` **accessibleTitle?**: `string` \| `null`

Defined in: node\_modules/pixi.js/lib/accessibility/accessibilityTarget.d.ts:44

Sets the title attribute of the shadow div
If accessibleTitle AND accessibleHint has not been this will default to 'container [tabIndex]'

#### Default

```ts
null
```

#### Example

```js
const container = new Container();
container.accessible = true;
container.accessibleTitle = 'My Container';
```

#### Inherited from

[`AccessibleOptions`](../../pixi-js/interfaces/AccessibleOptions.md).[`accessibleTitle`](../../pixi-js/interfaces/AccessibleOptions.md#accessibletitle)

***

### accessibleType?

> `optional` **accessibleType?**: keyof HTMLElementTagNameMap

Defined in: node\_modules/pixi.js/lib/accessibility/accessibilityTarget.d.ts:86

Specify the type of div the accessible layer is. Screen readers treat the element differently
depending on this type. Defaults to button.

#### Default

```ts
'button'
```

#### Advanced

#### Example

```js
const container = new Container();
container.accessible = true;
container.accessibleType = 'button'; // or 'link', 'checkbox', etc.
```

#### Inherited from

[`AccessibleOptions`](../../pixi-js/interfaces/AccessibleOptions.md).[`accessibleType`](../../pixi-js/interfaces/AccessibleOptions.md#accessibletype)

***

### align?

> `optional` **align?**: `number` \| `Partial`\<[`PointData`](../../pixi-js/interfaces/PointData.md)\>

Defined in: [src/canvas/components/AdditionalPositionsExtension.ts:13](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/AdditionalPositionsExtension.ts#L13)

is a way to set the position of the element in the canvas. compared to position, align, it is a percentage used to determine the proximity from the edges of the canvas.
For example:
- if you set align to 0.5, the element will be in the center of the canvas.
- if you set align to 0, the left end and a top end of the element will be in the left end and top end of the canvas.
- if you set align to 1, the right end and a bottom end of the element will be in the right end and bottom end of the canvas.

**Important:** The [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) field does not affect the alignment.

#### Inherited from

[`AdditionalPositionsExtensionProps`](AdditionalPositionsExtensionProps.md).[`align`](AdditionalPositionsExtensionProps.md#align)

***

### alpha?

> `optional` **alpha?**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:235

The opacity of the object relative to its parent's opacity.
Value ranges from 0 (fully transparent) to 1 (fully opaque).

#### Example

```ts
new Container({ alpha: 0.5 }); // 50% opacity
new Container({ alpha: 1 }); // Fully opaque
```

#### Default

```ts
1
```

#### See

 - [Container#visible](../../pixi-js/classes/Container.md#visible) For toggling visibility
 - [Container#renderable](../../pixi-js/classes/Container.md#renderable) For render control

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`alpha`](../../pixi-js/interfaces/SpriteOptions.md#alpha)

***

### anchor?

> `optional` **anchor?**: `number` \| [`PointData`](../../pixi-js/interfaces/PointData.md)

Defined in: node\_modules/pixi.js/lib/scene/sprite/Sprite.d.ts:73

The anchor point of the sprite (0-1 range).
Controls the origin point for rotation, scaling, and positioning.
Can be a number for uniform anchor or a PointData for separate x/y values.

#### Default

```ts
0
```

#### Example

```ts
// Centered anchor
anchor: 0.5
// Separate x/y anchor
anchor: { x: 0.5, y: 0.5 }
// Right-aligned anchor
anchor: { x: 1, y: 0 }
```

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`anchor`](../../pixi-js/interfaces/SpriteOptions.md#anchor)

***

### angle?

> `optional` **angle?**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:247

The angle of the object in degrees.

> [!NOTE] 'rotation' and 'angle' have the same effect on a display object;
> rotation is in radians, angle is in degrees.

#### Example

```ts
new Container({ angle: 45 }); // Rotate 45 degrees
new Container({ angle: 90 }); // Rotate 90 degrees
```

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`angle`](../../pixi-js/interfaces/SpriteOptions.md#angle)

***

### autoGarbageCollect?

> `optional` **autoGarbageCollect?**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/view/ViewContainer.d.ts:29

If set to true, the resource will be garbage collected automatically when it is not used.

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`autoGarbageCollect`](../../pixi-js/interfaces/SpriteOptions.md#autogarbagecollect)

***

### blendMode?

> `optional` **blendMode?**: [`BLEND_MODES`](../../pixi-js/type-aliases/BLEND_MODES.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:206

The blend mode to be applied to the sprite. Controls how pixels are blended when rendering.

Setting to 'normal' will reset to default blending.
> [!NOTE] More blend modes are available after importing the `pixi.js/advanced-blend-modes` sub-export.

#### Example

```ts
// Basic blend modes
new Container({ blendMode: 'normal' }); // Default blending
new Container({ blendMode: 'add' });    // Additive blending
new Container({ blendMode: 'multiply' }); // Multiply colors
new Container({ blendMode: 'screen' }); // Screen blend
```

#### Default

```ts
'normal'
```

#### See

 - [Container#alpha](../../pixi-js/classes/Container.md#alpha) For transparency
 - [Container#tint](../../pixi-js/classes/Container.md#tint) For color adjustments

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`blendMode`](../../pixi-js/interfaces/SpriteOptions.md#blendmode)

***

### boundsArea?

> `optional` **boundsArea?**: [`Rectangle`](../../pixi-js/classes/Rectangle.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:403

An optional bounds area for this container. Setting this rectangle will stop the renderer
from recursively measuring the bounds of each children and instead use this single boundArea.

> [!IMPORTANT] This is great for optimisation! If for example you have a
> 1000 spinning particles and you know they all sit within a specific bounds,
> then setting it will mean the renderer will not need to measure the
> 1000 children to find the bounds. Instead it will just use the bounds you set.

#### Example

```ts
const container = new Container({
   boundsArea: new Rectangle(0, 0, 500, 500) // Set a fixed bounds area
});
```

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`boundsArea`](../../pixi-js/interfaces/SpriteOptions.md#boundsarea)

***

### cacheAsTexture?

> `optional` **cacheAsTexture?**: (`val`) => `void`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/cacheAsTextureMixin.d.ts:5

#### Parameters

##### val

`boolean` \| [`CacheAsTextureOptions`](../../pixi-js/interfaces/CacheAsTextureOptions.md)

#### Returns

`void`

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`cacheAsTexture`](../../pixi-js/interfaces/SpriteOptions.md#cacheastexture)

***

### children?

> `readonly` `optional` **children?**: [`ContainerChild`](../../pixi-js/type-aliases/ContainerChild.md)[]

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:265

The array of children of this container. Each child must be a Container or extend from it.

The array is read-only, but its contents can be modified using Container methods.

#### Example

```ts
new Container({
   children: [
       new Container(), // First child
       new Container(), // Second child
   ],
});
```

#### See

 - [Container#addChild](../classes/Container.md#addchild) For adding children
 - [Container#removeChild](../classes/Container.md#removechild) For removing children

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`children`](../../pixi-js/interfaces/SpriteOptions.md#children)

***

### cullable?

> `optional` **cullable?**: `boolean`

Defined in: node\_modules/pixi.js/lib/culling/cullingMixin.d.ts:69

Controls whether this object should be culled when out of view.
When true, the object will not be rendered if its bounds are outside the visible area.

#### Example

```ts
const sprite = new Sprite(texture);

// Enable culling
sprite.cullable = true;

// Force object to always render
sprite.cullable = false;
```

#### Remarks

- Does not affect transform updates
- Applies to this object only
- Children follow their own cullable setting

#### Default

```ts
false
```

#### Inherited from

[`CullingMixinConstructor`](../../pixi-js/interfaces/CullingMixinConstructor.md).[`cullable`](../../pixi-js/interfaces/CullingMixinConstructor.md#cullable)

***

### cullableChildren?

> `optional` **cullableChildren?**: `boolean`

Defined in: node\_modules/pixi.js/lib/culling/cullingMixin.d.ts:92

Controls whether children of this container can be culled.
When false, skips recursive culling checks for better performance.

#### Example

```ts
const container = new Container();

// Enable container culling
container.cullable = true;

// Disable child culling for performance
container.cullableChildren = false;

// Children will always render if container is visible
container.addChild(sprite1, sprite2, sprite3);
```

#### Remarks

- Improves performance for static scenes
- Useful when children are always within container bounds
- Parent culling still applies

#### Default

```ts
true
```

#### Inherited from

[`CullingMixinConstructor`](../../pixi-js/interfaces/CullingMixinConstructor.md).[`cullableChildren`](../../pixi-js/interfaces/CullingMixinConstructor.md#cullablechildren)

***

### cullArea?

> `optional` **cullArea?**: [`Rectangle`](../../pixi-js/classes/Rectangle.md)

Defined in: node\_modules/pixi.js/lib/culling/cullingMixin.d.ts:49

Custom shape used for culling calculations instead of object bounds.
Defined in local space coordinates relative to the object.
> [!NOTE]
> Setting this to a custom Rectangle allows you to define a specific area for culling,
> which can improve performance by avoiding expensive bounds calculations.

#### Example

```ts
const container = new Container();

// Define custom culling boundary
container.cullArea = new Rectangle(0, 0, 800, 600);

// Reset to use object bounds
container.cullArea = null;
```

#### Remarks

- Improves performance by avoiding bounds calculations
- Useful for containers with many children
- Set to null to use object bounds

#### Default

```ts
null
```

#### Inherited from

[`CullingMixinConstructor`](../../pixi-js/interfaces/CullingMixinConstructor.md).[`cullArea`](../../pixi-js/interfaces/CullingMixinConstructor.md#cullarea)

***

### cursor?

> `optional` **cursor?**: [`Cursor`](../../pixi-js/type-aliases/Cursor.md) \| `string` & `object`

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

 - EventSystem.cursorStyles For setting global cursor styles
 - [https://developer.mozilla.org/en-US/docs/Web/CSS/cursor](https://developer.mozilla.org/en-US/docs/Web/CSS/cursor) MDN Cursor Documentation

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`cursor`](../../pixi-js/interfaces/SpriteOptions.md#cursor)

***

### eventMode?

> `optional` **eventMode?**: [`EventMode`](../../pixi-js/type-aliases/EventMode.md)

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`eventMode`](../../pixi-js/interfaces/SpriteOptions.md#eventmode)

***

### filters?

> `optional` **filters?**: [`Filter`](../../pixi-js/classes/Filter.md) \| readonly [`Filter`](../../pixi-js/classes/Filter.md)[]

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/effectsMixin.d.ts:37

Sets the filters for the displayObject.
Filters are visual effects that can be applied to any display object and its children.

> [!IMPORTANT] This is a WebGL/WebGPU only feature and will be ignored by the canvas renderer.

#### Example

```ts
new Container({
    filters: [new BlurFilter(2), new ColorMatrixFilter()],
});
```

#### See

[Filter](../../pixi-js/classes/Filter.md) For filter base class

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`filters`](../../pixi-js/interfaces/SpriteOptions.md#filters)

***

### height?

> `optional` **height?**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/measureMixin.d.ts:29

The height of the display object, in pixels.

#### Example

```ts
new Container({ height: 100});
```

#### Default

```ts
0
```

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`height`](../../pixi-js/interfaces/SpriteOptions.md#height)

***

### hitArea?

> `optional` **hitArea?**: [`IHitArea`](../../pixi-js/interfaces/IHitArea.md) \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`hitArea`](../../pixi-js/interfaces/SpriteOptions.md#hitarea)

***

### index?

> `optional` **index?**: `number`

Defined in: [src/canvas/interfaces/memory/CanvasBaseItemMemory.ts:9](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/interfaces/memory/CanvasBaseItemMemory.ts#L9)

The index of the container in its parent, if it has one

#### Inherited from

[`CanvasBaseItemMemory`](CanvasBaseItemMemory.md).[`index`](CanvasBaseItemMemory.md#index)

***

### interactive?

> `optional` **interactive?**: `boolean`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:238

Whether this object should fire UI events. This is an alias for `eventMode` set to `'static'` or `'passive'`.
Setting this to true will enable interaction events like `pointerdown`, `click`, etc.
Setting it to false will disable all interaction events on this object.

#### See

[Container.eventMode](../../pixi-js/interfaces/FederatedOptions.md#eventmode)

#### Example

```ts
// Enable interaction events
sprite.interactive = true;  // Sets eventMode = 'static'
sprite.interactive = false; // Sets eventMode = 'passive'
```

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`interactive`](../../pixi-js/interfaces/SpriteOptions.md#interactive)

***

### interactiveChildren?

> `optional` **interactiveChildren?**: `boolean`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`interactiveChildren`](../../pixi-js/interfaces/SpriteOptions.md#interactivechildren)

***

### isRenderGroup?

> `optional` **isRenderGroup?**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:188

#### See

Container#isRenderGroup

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`isRenderGroup`](../../pixi-js/interfaces/SpriteOptions.md#isrendergroup)

***

### label?

> `optional` **label?**: `string`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/findMixin.d.ts:8

The instance label of the object.

#### Default

```ts
null
```

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`label`](../../pixi-js/interfaces/SpriteOptions.md#label)

***

### mask?

> `optional` **mask?**: [`Mask`](../../pixi-js/type-aliases/Mask.md)

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/effectsMixin.d.ts:22

The mask to apply, which can be a Container or null.

If null, it clears the existing mask.

#### Example

```ts
// Set a mask
sprite.setMask({
    mask: graphics,
    inverse: false,
});

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`mask`](../../pixi-js/interfaces/SpriteOptions.md#mask)

***

### onclick?

> `optional` **onclick?**: [`FederatedEventHandler`](../../pixi-js/type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../../pixi-js/classes/FederatedPointerEvent.md)\> \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`onclick`](../../pixi-js/interfaces/SpriteOptions.md#onclick)

***

### onEvents?

> `optional` **onEvents?**: [`OnEventsHandlers`](OnEventsHandlers.md)

Defined in: [src/canvas/components/ListenerExtension.ts:6](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/ListenerExtension.ts#L6)

#### Inherited from

[`ListenerExtensionMemory`](ListenerExtensionMemory.md).[`onEvents`](ListenerExtensionMemory.md#onevents)

***

### onglobalmousemove?

> `optional` **onglobalmousemove?**: [`FederatedEventHandler`](../../pixi-js/type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../../pixi-js/classes/FederatedPointerEvent.md)\> \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`onglobalmousemove`](../../pixi-js/interfaces/SpriteOptions.md#onglobalmousemove)

***

### onglobalpointermove?

> `optional` **onglobalpointermove?**: [`FederatedEventHandler`](../../pixi-js/type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../../pixi-js/classes/FederatedPointerEvent.md)\> \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`onglobalpointermove`](../../pixi-js/interfaces/SpriteOptions.md#onglobalpointermove)

***

### onglobaltouchmove?

> `optional` **onglobaltouchmove?**: [`FederatedEventHandler`](../../pixi-js/type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../../pixi-js/classes/FederatedPointerEvent.md)\> \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`onglobaltouchmove`](../../pixi-js/interfaces/SpriteOptions.md#onglobaltouchmove)

***

### onmousedown?

> `optional` **onmousedown?**: [`FederatedEventHandler`](../../pixi-js/type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../../pixi-js/classes/FederatedPointerEvent.md)\> \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`onmousedown`](../../pixi-js/interfaces/SpriteOptions.md#onmousedown)

***

### onmouseenter?

> `optional` **onmouseenter?**: [`FederatedEventHandler`](../../pixi-js/type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../../pixi-js/classes/FederatedPointerEvent.md)\> \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`onmouseenter`](../../pixi-js/interfaces/SpriteOptions.md#onmouseenter)

***

### onmouseleave?

> `optional` **onmouseleave?**: [`FederatedEventHandler`](../../pixi-js/type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../../pixi-js/classes/FederatedPointerEvent.md)\> \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`onmouseleave`](../../pixi-js/interfaces/SpriteOptions.md#onmouseleave)

***

### onmousemove?

> `optional` **onmousemove?**: [`FederatedEventHandler`](../../pixi-js/type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../../pixi-js/classes/FederatedPointerEvent.md)\> \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`onmousemove`](../../pixi-js/interfaces/SpriteOptions.md#onmousemove)

***

### onmouseout?

> `optional` **onmouseout?**: [`FederatedEventHandler`](../../pixi-js/type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../../pixi-js/classes/FederatedPointerEvent.md)\> \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`onmouseout`](../../pixi-js/interfaces/SpriteOptions.md#onmouseout)

***

### onmouseover?

> `optional` **onmouseover?**: [`FederatedEventHandler`](../../pixi-js/type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../../pixi-js/classes/FederatedPointerEvent.md)\> \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`onmouseover`](../../pixi-js/interfaces/SpriteOptions.md#onmouseover)

***

### onmouseup?

> `optional` **onmouseup?**: [`FederatedEventHandler`](../../pixi-js/type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../../pixi-js/classes/FederatedPointerEvent.md)\> \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`onmouseup`](../../pixi-js/interfaces/SpriteOptions.md#onmouseup)

***

### onmouseupoutside?

> `optional` **onmouseupoutside?**: [`FederatedEventHandler`](../../pixi-js/type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../../pixi-js/classes/FederatedPointerEvent.md)\> \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`onmouseupoutside`](../../pixi-js/interfaces/SpriteOptions.md#onmouseupoutside)

***

### onpointercancel?

> `optional` **onpointercancel?**: [`FederatedEventHandler`](../../pixi-js/type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../../pixi-js/classes/FederatedPointerEvent.md)\> \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`onpointercancel`](../../pixi-js/interfaces/SpriteOptions.md#onpointercancel)

***

### onpointerdown?

> `optional` **onpointerdown?**: [`FederatedEventHandler`](../../pixi-js/type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../../pixi-js/classes/FederatedPointerEvent.md)\> \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`onpointerdown`](../../pixi-js/interfaces/SpriteOptions.md#onpointerdown)

***

### onpointerenter?

> `optional` **onpointerenter?**: [`FederatedEventHandler`](../../pixi-js/type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../../pixi-js/classes/FederatedPointerEvent.md)\> \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`onpointerenter`](../../pixi-js/interfaces/SpriteOptions.md#onpointerenter)

***

### onpointerleave?

> `optional` **onpointerleave?**: [`FederatedEventHandler`](../../pixi-js/type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../../pixi-js/classes/FederatedPointerEvent.md)\> \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`onpointerleave`](../../pixi-js/interfaces/SpriteOptions.md#onpointerleave)

***

### onpointermove?

> `optional` **onpointermove?**: [`FederatedEventHandler`](../../pixi-js/type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../../pixi-js/classes/FederatedPointerEvent.md)\> \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`onpointermove`](../../pixi-js/interfaces/SpriteOptions.md#onpointermove)

***

### onpointerout?

> `optional` **onpointerout?**: [`FederatedEventHandler`](../../pixi-js/type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../../pixi-js/classes/FederatedPointerEvent.md)\> \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`onpointerout`](../../pixi-js/interfaces/SpriteOptions.md#onpointerout)

***

### onpointerover?

> `optional` **onpointerover?**: [`FederatedEventHandler`](../../pixi-js/type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../../pixi-js/classes/FederatedPointerEvent.md)\> \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`onpointerover`](../../pixi-js/interfaces/SpriteOptions.md#onpointerover)

***

### onpointertap?

> `optional` **onpointertap?**: [`FederatedEventHandler`](../../pixi-js/type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../../pixi-js/classes/FederatedPointerEvent.md)\> \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`onpointertap`](../../pixi-js/interfaces/SpriteOptions.md#onpointertap)

***

### onpointerup?

> `optional` **onpointerup?**: [`FederatedEventHandler`](../../pixi-js/type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../../pixi-js/classes/FederatedPointerEvent.md)\> \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`onpointerup`](../../pixi-js/interfaces/SpriteOptions.md#onpointerup)

***

### onpointerupoutside?

> `optional` **onpointerupoutside?**: [`FederatedEventHandler`](../../pixi-js/type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../../pixi-js/classes/FederatedPointerEvent.md)\> \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`onpointerupoutside`](../../pixi-js/interfaces/SpriteOptions.md#onpointerupoutside)

***

### onRender?

> `optional` **onRender?**: ((`renderer`) => `void`) \| `null`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/onRenderMixin.d.ts:25

This callback is used when the container is rendered. It runs every frame during the render process,
making it ideal for per-frame updates and animations.

> [!NOTE] In v7 many users used `updateTransform` for this, however the way v8 renders objects is different
> and "updateTransform" is no longer called every frame

#### Example

```ts
// Basic rotation animation
const container = new Container();
container.onRender = () => {
    container.rotation += 0.01;
};

// Cleanup when done
container.onRender = null; // Removes callback
```

#### Param

The renderer instance

#### See

[Renderer](../../pixi-js/type-aliases/Renderer.md) For renderer capabilities

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`onRender`](../../pixi-js/interfaces/SpriteOptions.md#onrender)

***

### onrightclick?

> `optional` **onrightclick?**: [`FederatedEventHandler`](../../pixi-js/type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../../pixi-js/classes/FederatedPointerEvent.md)\> \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`onrightclick`](../../pixi-js/interfaces/SpriteOptions.md#onrightclick)

***

### onrightdown?

> `optional` **onrightdown?**: [`FederatedEventHandler`](../../pixi-js/type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../../pixi-js/classes/FederatedPointerEvent.md)\> \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`onrightdown`](../../pixi-js/interfaces/SpriteOptions.md#onrightdown)

***

### onrightup?

> `optional` **onrightup?**: [`FederatedEventHandler`](../../pixi-js/type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../../pixi-js/classes/FederatedPointerEvent.md)\> \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`onrightup`](../../pixi-js/interfaces/SpriteOptions.md#onrightup)

***

### onrightupoutside?

> `optional` **onrightupoutside?**: [`FederatedEventHandler`](../../pixi-js/type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../../pixi-js/classes/FederatedPointerEvent.md)\> \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`onrightupoutside`](../../pixi-js/interfaces/SpriteOptions.md#onrightupoutside)

***

### ontap?

> `optional` **ontap?**: [`FederatedEventHandler`](../../pixi-js/type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../../pixi-js/classes/FederatedPointerEvent.md)\> \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`ontap`](../../pixi-js/interfaces/SpriteOptions.md#ontap)

***

### ontouchcancel?

> `optional` **ontouchcancel?**: [`FederatedEventHandler`](../../pixi-js/type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../../pixi-js/classes/FederatedPointerEvent.md)\> \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`ontouchcancel`](../../pixi-js/interfaces/SpriteOptions.md#ontouchcancel)

***

### ontouchend?

> `optional` **ontouchend?**: [`FederatedEventHandler`](../../pixi-js/type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../../pixi-js/classes/FederatedPointerEvent.md)\> \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`ontouchend`](../../pixi-js/interfaces/SpriteOptions.md#ontouchend)

***

### ontouchendoutside?

> `optional` **ontouchendoutside?**: [`FederatedEventHandler`](../../pixi-js/type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../../pixi-js/classes/FederatedPointerEvent.md)\> \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`ontouchendoutside`](../../pixi-js/interfaces/SpriteOptions.md#ontouchendoutside)

***

### ontouchmove?

> `optional` **ontouchmove?**: [`FederatedEventHandler`](../../pixi-js/type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../../pixi-js/classes/FederatedPointerEvent.md)\> \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`ontouchmove`](../../pixi-js/interfaces/SpriteOptions.md#ontouchmove)

***

### ontouchstart?

> `optional` **ontouchstart?**: [`FederatedEventHandler`](../../pixi-js/type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](../../pixi-js/classes/FederatedPointerEvent.md)\> \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`ontouchstart`](../../pixi-js/interfaces/SpriteOptions.md#ontouchstart)

***

### onwheel?

> `optional` **onwheel?**: [`FederatedEventHandler`](../../pixi-js/type-aliases/FederatedEventHandler.md)\<[`FederatedWheelEvent`](../../pixi-js/classes/FederatedWheelEvent.md)\> \| `null`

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

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`onwheel`](../../pixi-js/interfaces/SpriteOptions.md#onwheel)

***

### origin?

> `optional` **origin?**: `number` \| [`PointData`](../../pixi-js/interfaces/PointData.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:334

The origin point around which the container rotates and scales.
Unlike pivot, changing origin will not move the container's position.

#### Example

```ts
new Container({ origin: new Point(100, 100) }); // Rotate around point (100,100)
new Container({ origin: 50 }); // Rotate around point (50, 50)
new Container({ origin: { x: 150, y: 150 } }); // Rotate around point (150, 150)
```

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`origin`](../../pixi-js/interfaces/SpriteOptions.md#origin)

***

### parent?

> `readonly` `optional` **parent?**: [`Container`](../../pixi-js/classes/Container.md)\<[`ContainerChild`](../../pixi-js/type-aliases/ContainerChild.md)\>

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:273

The display object container that contains this display object.
This represents the parent-child relationship in the display tree.

#### See

 - [Container#addChild](../classes/Container.md#addchild) For adding to a parent
 - [Container#removeChild](../classes/Container.md#removechild) For removing from parent

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`parent`](../../pixi-js/interfaces/SpriteOptions.md#parent)

***

### parentLabel?

> `optional` **parentLabel?**: `string`

Defined in: [src/canvas/interfaces/memory/CanvasBaseItemMemory.ts:13](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/interfaces/memory/CanvasBaseItemMemory.ts#L13)

The label of the parent container, if it has one

#### Inherited from

[`CanvasBaseItemMemory`](CanvasBaseItemMemory.md).[`parentLabel`](CanvasBaseItemMemory.md#parentlabel)

***

### percentagePosition?

> `optional` **percentagePosition?**: `number` \| `Partial`\<[`PointData`](../../pixi-js/interfaces/PointData.md)\>

Defined in: [src/canvas/components/AdditionalPositionsExtension.ts:43](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/AdditionalPositionsExtension.ts#L43)

is a way to set the position of the element in the canvas calculated in percentage.
For example, if you set the [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) to 0.5, and:
- if you set percentagePosition to 0.5, the element will be in the center of the canvas.
- If you set percentagePosition to 0, the center of the element will be in the left end and top end of the canvas.
- If you set percentagePosition to 1, the center of the element will be in the right end and bottom end of the canvas.

**Important:** The [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) field does affect the percentagePosition.

#### Inherited from

[`AdditionalPositionsExtensionProps`](AdditionalPositionsExtensionProps.md).[`percentagePosition`](AdditionalPositionsExtensionProps.md#percentageposition)

***

### percentageX?

> `optional` **percentageX?**: `number`

Defined in: [src/canvas/components/AdditionalPositionsExtension.ts:53](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/AdditionalPositionsExtension.ts#L53)

is a way to set the position of the element in the canvas calculated in percentage.
For example, if you set the [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) to 0.5, and:
- if you set percentagePosition to 0.5, the element will be in the center of the canvas.
- If you set percentagePosition to 0, the center of the element will be in the left end and top end of the canvas.
- If you set percentagePosition to 1, the center of the element will be in the right end and bottom end of the canvas.

**Important:** The [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) field does affect the percentagePosition.

#### Inherited from

[`AdditionalPositionsExtensionProps`](AdditionalPositionsExtensionProps.md).[`percentageX`](AdditionalPositionsExtensionProps.md#percentagex)

***

### percentageY?

> `optional` **percentageY?**: `number`

Defined in: [src/canvas/components/AdditionalPositionsExtension.ts:63](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/AdditionalPositionsExtension.ts#L63)

is a way to set the position of the element in the canvas calculated in percentage.
For example, if you set the [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) to 0.5, and:
- if you set percentagePosition to 0.5, the element will be in the center of the canvas.
- If you set percentagePosition to 0, the center of the element will be in the left end and top end of the canvas.
- If you set percentagePosition to 1, the center of the element will be in the right end and bottom end of the canvas.

**Important:** The [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) field does affect the percentagePosition.

#### Inherited from

[`AdditionalPositionsExtensionProps`](AdditionalPositionsExtensionProps.md).[`percentageY`](AdditionalPositionsExtensionProps.md#percentagey)

***

### pivot?

> `optional` **pivot?**: `number` \| [`PointData`](../../pixi-js/interfaces/PointData.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:323

The center of rotation, scaling, and skewing for this display object in its local space.
The `position` is the projection of `pivot` in the parent's local space.

By default, the pivot is the origin (0, 0).

#### Example

```ts
new Container({ pivot: new Point(100, 200) }); // Set pivot to (100, 200)
new Container({ pivot: 50 }); // Set pivot to (50, 50)
new Container({ pivot: { x: 150, y: 150 } }); // Set pivot to (150, 150)
```

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`pivot`](../../pixi-js/interfaces/SpriteOptions.md#pivot)

***

### pixivnId

> **pixivnId**: `string`

Defined in: [src/canvas/interfaces/memory/CanvasBaseItemMemory.ts:5](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/interfaces/memory/CanvasBaseItemMemory.ts#L5)

#### Inherited from

[`CanvasBaseItemMemory`](CanvasBaseItemMemory.md).[`pixivnId`](CanvasBaseItemMemory.md#pixivnid)

***

### position?

> `optional` **position?**: [`PointData`](../../pixi-js/interfaces/PointData.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:343

The coordinate of the object relative to the local coordinates of the parent.

#### Example

```ts
new Container({ position: new Point(100, 200) }); // Set position to (100, 200)
new Container({ position: { x: 150, y: 150 } }); // Set position to (150, 150)
```

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`position`](../../pixi-js/interfaces/SpriteOptions.md#position)

***

### renderable?

> `optional` **renderable?**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:286

Controls whether this object can be rendered. If false the object will not be drawn,
but the transform will still be updated. This is different from visible, which skips
transform updates.

#### Example

```ts
new Container({ renderable: false }); // Will not be drawn, but transforms will update
```

#### Default

```ts
true
```

#### See

 - [Container#visible](../../pixi-js/classes/Container.md#visible) For skipping transform updates
 - [Container#alpha](../../pixi-js/classes/Container.md#alpha) For transparency

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`renderable`](../../pixi-js/interfaces/SpriteOptions.md#renderable)

***

### rotation?

> `optional` **rotation?**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:298

The rotation of the object in radians.

> [!NOTE] 'rotation' and 'angle' have the same effect on a display object;
> rotation is in radians, angle is in degrees.

#### Example

```ts
new Container({ rotation: Math.PI / 4 }); // Rotate 45 degrees
new Container({ rotation: Math.PI / 2 }); // Rotate 90 degrees
```

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`rotation`](../../pixi-js/interfaces/SpriteOptions.md#rotation)

***

### roundPixels?

> `optional` **roundPixels?**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/sprite/Sprite.d.ts:86

Whether or not to round the x/y position to whole pixels.
Useful for crisp pixel art style rendering.

#### Default

```ts
false
```

#### Example

```ts
const sprite = new Sprite({
    texture: Texture.from('sprite.png'),
    roundPixels: true // Ensures crisp rendering
});
```

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`roundPixels`](../../pixi-js/interfaces/SpriteOptions.md#roundpixels)

***

### scale?

> `optional` **scale?**: `number` \| [`PointData`](../../pixi-js/interfaces/PointData.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:310

The scale factors of this object along the local coordinate axes.

The default scale is (1, 1).

#### Example

```ts
new Container({ scale: new Point(2, 2) }); // Scale by 2x
new Container({ scale: 0.5 }); // Scale by 0.5x
new Container({ scale: { x: 1.5, y: 1.5 } }); // Scale by 1.5x
```

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`scale`](../../pixi-js/interfaces/SpriteOptions.md#scale)

***

### setMask?

> `optional` **setMask?**: (`options`) => `void`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/effectsMixin.d.ts:23

#### Parameters

##### options

`Partial`\<[`MaskOptionsAndMask`](../../pixi-js/interfaces/MaskOptionsAndMask.md)\>

#### Returns

`void`

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`setMask`](../../pixi-js/interfaces/SpriteOptions.md#setmask)

***

### skew?

> `optional` **skew?**: [`PointData`](../../pixi-js/interfaces/PointData.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:354

The skew factor for the object in radians. Skewing is a transformation that distorts
the object by rotating it differently at each point, creating a non-uniform shape.

#### Example

```ts
new Container({ skew: new Point(0.1, 0.2) }); // Skew by 0.1 radians on x and 0.2 radians on y
new Container({ skew: { x: 0.1, y: 0.2 } }); // Skew by 0.1 radians on x and 0.2 radians on y
```

#### Default

```ts
{ x: 0, y: 0 }
```

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`skew`](../../pixi-js/interfaces/SpriteOptions.md#skew)

***

### sortableChildren?

> `optional` **sortableChildren?**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/sortMixin.d.ts:48

If set to true, the container will sort its children by `zIndex` value
when the next render is called, or manually if `sortChildren()` is called.

This actually changes the order of elements in the array of children,
so it will affect the rendering order.

> [!NOTE] Also be aware of that this may not work nicely with the `addChildAt()` function,
> as the `zIndex` sorting may cause the child to automatically sorted to another position.

#### Example

```ts
container.sortableChildren = true;
```

#### Default

```ts
false
```

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`sortableChildren`](../../pixi-js/interfaces/SpriteOptions.md#sortablechildren)

***

### sortDirty?

> `optional` **sortDirty?**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/sortMixin.d.ts:32

**`Internal`**

Should children be sorted by zIndex at the next render call.

Will get automatically set to true if a new child is added, or if a child's zIndex changes.

#### Default

```ts
false
@internal
```

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`sortDirty`](../../pixi-js/interfaces/SpriteOptions.md#sortdirty)

***

### tabIndex?

> `optional` **tabIndex?**: `number`

Defined in: node\_modules/pixi.js/lib/accessibility/accessibilityTarget.d.ts:72

Sets the tabIndex of the shadow div. You can use this to set the order of the
elements when using the tab key to navigate.

#### Default

```ts
0
```

#### Example

```js
const container = new Container();
container.accessible = true;
container.tabIndex = 0;

const sprite = new Sprite(texture);
sprite.accessible = true;
sprite.tabIndex = 1;
```

#### Inherited from

[`AccessibleOptions`](../../pixi-js/interfaces/AccessibleOptions.md).[`tabIndex`](../../pixi-js/interfaces/AccessibleOptions.md#tabindex)

***

### texture?

> `optional` **texture?**: [`Texture`](../../pixi-js/classes/Texture.md)\<[`TextureSource`](../../pixi-js/classes/TextureSource.md)\<`any`\>\>

Defined in: node\_modules/pixi.js/lib/scene/sprite/Sprite.d.ts:57

The texture to use for the sprite. If not provided, uses Texture.EMPTY

#### Default

```ts
Texture.EMPTY
```

#### Example

```ts
// Create a sprite with a texture
const sprite = new Sprite({
    texture: Texture.from('path/to/image.png')
});
// Update the texture later
sprite.texture = Texture.from('path/to/another-image.png');
```

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`texture`](../../pixi-js/interfaces/SpriteOptions.md#texture)

***

### textureData?

> `optional` **textureData?**: [`AssetMemory`](AssetMemory.md)

Defined in: [src/canvas/interfaces/memory/SpriteMemory.ts:12](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/interfaces/memory/SpriteMemory.ts#L12)

***

### tint?

> `optional` **tint?**: [`ColorSource`](../../pixi-js/type-aliases/ColorSource.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:222

The tint applied to the sprite.

This can be any valid [ColorSource](../../pixi-js/type-aliases/ColorSource.md).

#### Example

```ts
new Container({ tint: 0xff0000 }); // Red tint
new Container({ tint: 'blue' }); // Blue tint
new Container({ tint: '#00ff00' }); // Green tint
new Container({ tint: 'rgb(0,0,255)' }); // Blue tint
```

#### Default

```ts
0xFFFFFF
```

#### See

 - [Container#alpha](../../pixi-js/classes/Container.md#alpha) For transparency
 - [Container#visible](../../pixi-js/classes/Container.md#visible) For visibility control

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`tint`](../../pixi-js/interfaces/SpriteOptions.md#tint)

***

### visible?

> `optional` **visible?**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:367

The visibility of the object. If false the object will not be drawn,
and the transform will not be updated.

#### Example

```ts
new Container({ visible: false }); // Will not be drawn and transforms will not update
new Container({ visible: true }); // Will be drawn and transforms will update
```

#### Default

```ts
true
```

#### See

 - [Container#renderable](../../pixi-js/classes/Container.md#renderable) For render-only control
 - [Container#alpha](../../pixi-js/classes/Container.md#alpha) For transparency

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`visible`](../../pixi-js/interfaces/SpriteOptions.md#visible)

***

### width?

> `optional` **width?**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/measureMixin.d.ts:20

The width of the display object, in pixels.

#### Example

```ts
new Container({ width: 100});
```

#### Default

```ts
0
```

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`width`](../../pixi-js/interfaces/SpriteOptions.md#width)

***

### x?

> `optional` **x?**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:377

The position of the container on the x axis relative to the local coordinates of the parent.

An alias to position.x

#### Example

```ts
new Container({ x: 100 }); // Set x position to 100
```

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`x`](../../pixi-js/interfaces/SpriteOptions.md#x)

***

### xAlign?

> `optional` **xAlign?**: `number`

Defined in: [src/canvas/components/AdditionalPositionsExtension.ts:23](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/AdditionalPositionsExtension.ts#L23)

is a way to set the position of the element in the canvas. compared to position, align, it is a percentage used to determine the proximity from the edges of the canvas.
For example:
- if you set align to 0.5, the element will be in the center of the canvas.
- if you set align to 0, the left end and a top end of the element will be in the left end and top end of the canvas.
- if you set align to 1, the right end and a bottom end of the element will be in the right end and bottom end of the canvas.

**Important:** The [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) field does not affect the alignment.

#### Inherited from

[`AdditionalPositionsExtensionProps`](AdditionalPositionsExtensionProps.md).[`xAlign`](AdditionalPositionsExtensionProps.md#xalign)

***

### y?

> `optional` **y?**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:387

The position of the container on the y axis relative to the local coordinates of the parent.

An alias to position.y

#### Example

```ts
new Container({ y: 200 }); // Set y position to 200
```

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`y`](../../pixi-js/interfaces/SpriteOptions.md#y)

***

### yAlign?

> `optional` **yAlign?**: `number`

Defined in: [src/canvas/components/AdditionalPositionsExtension.ts:33](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/AdditionalPositionsExtension.ts#L33)

is a way to set the position of the element in the canvas. compared to position, align, it is a percentage used to determine the proximity from the edges of the canvas.
For example:
- if you set align to 0.5, the element will be in the center of the canvas.
- if you set align to 0, the left end and a top end of the element will be in the left end and top end of the canvas.
- if you set align to 1, the right end and a bottom end of the element will be in the right end and bottom end of the canvas.

**Important:** The [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) field does not affect the alignment.

#### Inherited from

[`AdditionalPositionsExtensionProps`](AdditionalPositionsExtensionProps.md).[`yAlign`](AdditionalPositionsExtensionProps.md#yalign)

***

### zIndex?

> `optional` **zIndex?**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/sortMixin.d.ts:24

The zIndex of the container.

Controls the rendering order of children within their parent container.

A higher value will mean it will be moved towards the front of the rendering order.

#### Example

```ts
// Add in any order
container.addChild(character, background, foreground);

// Adjust rendering order
background.zIndex = 0;
character.zIndex = 1;
foreground.zIndex = 2;
```

#### See

 - [Container#sortableChildren](../../pixi-js/classes/DOMContainer.md#sortablechildren) For enabling sorting
 - [Container#sortChildren](../../pixi-js/classes/Container.md#sortchildren) For manual sorting

#### Default

```ts
0
```

#### Inherited from

[`SpriteOptions`](../../pixi-js/interfaces/SpriteOptions.md).[`zIndex`](../../pixi-js/interfaces/SpriteOptions.md#zindex)
