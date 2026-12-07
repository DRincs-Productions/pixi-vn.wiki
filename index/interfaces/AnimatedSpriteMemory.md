[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / AnimatedSpriteMemory

# Interface: AnimatedSpriteMemory

Defined in: [src/canvas/interfaces/memory/AnimatedSpriteMemory.ts:8](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/canvas/interfaces/memory/AnimatedSpriteMemory.ts#L8)

The memory of an [AnimatedSprite](../classes/AnimatedSprite.md). It is used to save the state of the animation.
The `onComplete`, `onFrameChange` and `onLoop` callbacks are not saved.

## Extends

- [`SpriteBaseMemory`](SpriteBaseMemory.md)

## Properties

### accessible?

> `optional` **accessible?**: `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/accessibility/accessibilityTarget.d.ts:31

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`accessible`](SpriteBaseMemory.md#accessible)

***

### accessibleChildren?

> `optional` **accessibleChildren?**: `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/accessibility/accessibilityTarget.d.ts:126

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`accessibleChildren`](SpriteBaseMemory.md#accessiblechildren)

***

### accessibleHint?

> `optional` **accessibleHint?**: `string` \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/accessibility/accessibilityTarget.d.ts:56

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`accessibleHint`](SpriteBaseMemory.md#accessiblehint)

***

### accessiblePointerEvents?

> `optional` **accessiblePointerEvents?**: `PointerEvents`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/accessibility/accessibilityTarget.d.ts:100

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`accessiblePointerEvents`](SpriteBaseMemory.md#accessiblepointerevents)

***

### accessibleText?

> `optional` **accessibleText?**: `string` \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/accessibility/accessibilityTarget.d.ts:111

Sets the text content of the shadow div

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`accessibleText`](SpriteBaseMemory.md#accessibletext)

***

### accessibleTitle?

> `optional` **accessibleTitle?**: `string` \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/accessibility/accessibilityTarget.d.ts:44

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`accessibleTitle`](SpriteBaseMemory.md#accessibletitle)

***

### accessibleType?

> `optional` **accessibleType?**: keyof HTMLElementTagNameMap

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/accessibility/accessibilityTarget.d.ts:86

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`accessibleType`](SpriteBaseMemory.md#accessibletype)

***

### align?

> `optional` **align?**: `number` \| `Partial`\<`PointData`\>

Defined in: [src/canvas/components/AdditionalPositionsExtension.ts:13](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/canvas/components/AdditionalPositionsExtension.ts#L13)

is a way to set the position of the element in the canvas. compared to position, align, it is a percentage used to determine the proximity from the edges of the canvas.
For example:
- if you set align to 0.5, the element will be in the center of the canvas.
- if you set align to 0, the left end and a top end of the element will be in the left end and top end of the canvas.
- if you set align to 1, the right end and a bottom end of the element will be in the right end and bottom end of the canvas.

**Important:** The PixiContainer.pivot field does not affect the alignment.

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`align`](SpriteBaseMemory.md#align)

***

### alpha?

> `optional` **alpha?**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:235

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

 - [Container#visible](../classes/VideoSprite.md#visible) For toggling visibility
 - [Container#renderable](../classes/VideoSprite.md#renderable) For render control

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`alpha`](SpriteBaseMemory.md#alpha)

***

### anchor?

> `optional` **anchor?**: `number` \| `PointData`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite/Sprite.d.ts:73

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

`AnimatedSpriteMemory`.[`anchor`](#anchor)

***

### angle?

> `optional` **angle?**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:247

The angle of the object in degrees.

> [!NOTE] 'rotation' and 'angle' have the same effect on a display object;
> rotation is in radians, angle is in degrees.

#### Example

```ts
new Container({ angle: 45 }); // Rotate 45 degrees
new Container({ angle: 90 }); // Rotate 90 degrees
```

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`angle`](SpriteBaseMemory.md#angle)

***

### animationSpeed?

> `optional` **animationSpeed?**: `number`

Defined in: [src/canvas/interfaces/memory/AnimatedSpriteMemory.ts:13](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/canvas/interfaces/memory/AnimatedSpriteMemory.ts#L13)

***

### autoGarbageCollect?

> `optional` **autoGarbageCollect?**: `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/view/ViewContainer.d.ts:29

If set to true, the resource will be garbage collected automatically when it is not used.

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`autoGarbageCollect`](SpriteBaseMemory.md#autogarbagecollect)

***

### autoUpdate?

> `optional` **autoUpdate?**: `boolean`

Defined in: [src/canvas/interfaces/memory/AnimatedSpriteMemory.ts:16](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/canvas/interfaces/memory/AnimatedSpriteMemory.ts#L16)

***

### blendMode?

> `optional` **blendMode?**: `BLEND_MODES`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:206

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

 - [Container#alpha](../classes/VideoSprite.md#alpha) For transparency
 - [Container#tint](../classes/VideoSprite.md#tint) For color adjustments

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`blendMode`](SpriteBaseMemory.md#blendmode)

***

### boundsArea?

> `optional` **boundsArea?**: `Rectangle`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:403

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`boundsArea`](SpriteBaseMemory.md#boundsarea)

***

### cacheAsTexture?

> `optional` **cacheAsTexture?**: (`val`) => `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/cacheAsTextureMixin.d.ts:5

#### Parameters

##### val

`boolean` \| `CacheAsTextureOptions`

#### Returns

`void`

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`cacheAsTexture`](SpriteBaseMemory.md#cacheastexture)

***

### children?

> `readonly` `optional` **children?**: `ContainerChild`[]

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:265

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`children`](SpriteBaseMemory.md#children)

***

### cullable?

> `optional` **cullable?**: `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/culling/cullingMixin.d.ts:69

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`cullable`](SpriteBaseMemory.md#cullable)

***

### cullableChildren?

> `optional` **cullableChildren?**: `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/culling/cullingMixin.d.ts:92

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`cullableChildren`](SpriteBaseMemory.md#cullablechildren)

***

### cullArea?

> `optional` **cullArea?**: `Rectangle`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/culling/cullingMixin.d.ts:49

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`cullArea`](SpriteBaseMemory.md#cullarea)

***

### currentFrame?

> `optional` **currentFrame?**: `number`

Defined in: [src/canvas/interfaces/memory/AnimatedSpriteMemory.ts:17](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/canvas/interfaces/memory/AnimatedSpriteMemory.ts#L17)

***

### cursor?

> `optional` **cursor?**: `Cursor` \| `string` & `object`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:187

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`cursor`](SpriteBaseMemory.md#cursor)

***

### eventMode?

> `optional` **eventMode?**: `EventMode`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:225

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`eventMode`](SpriteBaseMemory.md#eventmode)

***

### filters?

> `optional` **filters?**: `Filter` \| readonly `Filter`[]

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/effectsMixin.d.ts:37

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

Filter For filter base class

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`filters`](SpriteBaseMemory.md#filters)

***

### height?

> `optional` **height?**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/measureMixin.d.ts:29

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`height`](SpriteBaseMemory.md#height)

***

### hitArea?

> `optional` **hitArea?**: `IHitArea` \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:297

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`hitArea`](SpriteBaseMemory.md#hitarea)

***

### index?

> `optional` **index?**: `number`

Defined in: [src/canvas/interfaces/memory/CanvasBaseItemMemory.ts:11](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/canvas/interfaces/memory/CanvasBaseItemMemory.ts#L11)

The index of the container in its parent, if it has one

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`index`](SpriteBaseMemory.md#index)

***

### interactive?

> `optional` **interactive?**: `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:238

Whether this object should fire UI events. This is an alias for `eventMode` set to `'static'` or `'passive'`.
Setting this to true will enable interaction events like `pointerdown`, `click`, etc.
Setting it to false will disable all interaction events on this object.

#### See

[Container.eventMode](../classes/VideoSprite.md#eventmode)

#### Example

```ts
// Enable interaction events
sprite.interactive = true;  // Sets eventMode = 'static'
sprite.interactive = false; // Sets eventMode = 'passive'
```

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`interactive`](SpriteBaseMemory.md#interactive)

***

### interactiveChildren?

> `optional` **interactiveChildren?**: `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:261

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`interactiveChildren`](SpriteBaseMemory.md#interactivechildren)

***

### isRenderGroup?

> `optional` **isRenderGroup?**: `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:188

#### See

Container#isRenderGroup

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`isRenderGroup`](SpriteBaseMemory.md#isrendergroup)

***

### label?

> `optional` **label?**: `string`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/findMixin.d.ts:8

The instance label of the object.

#### Default

```ts
null
```

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`label`](SpriteBaseMemory.md#label)

***

### loadIsStarted?

> `optional` **loadIsStarted?**: `boolean`

Defined in: [src/canvas/interfaces/memory/AnimatedSpriteMemory.ts:19](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/canvas/interfaces/memory/AnimatedSpriteMemory.ts#L19)

***

### loop?

> `optional` **loop?**: `boolean`

Defined in: [src/canvas/interfaces/memory/AnimatedSpriteMemory.ts:14](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/canvas/interfaces/memory/AnimatedSpriteMemory.ts#L14)

***

### mask?

> `optional` **mask?**: `Mask`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/effectsMixin.d.ts:22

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`mask`](SpriteBaseMemory.md#mask)

***

### onclick?

> `optional` **onclick?**: `FederatedEventHandler`\<`FederatedPointerEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:317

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`onclick`](SpriteBaseMemory.md#onclick)

***

### oncontextmenu?

> `optional` **oncontextmenu?**: `FederatedEventHandler`\<`FederatedPointerEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:338

Property-based event handler for the `contextmenu` event.
Fired when the browser is about to open its context menu over the object, such as on a right click.
Call `event.preventDefault()` to keep the browser menu closed.

#### Example

```ts
const sprite = new Sprite(texture);
sprite.eventMode = 'static';

// Using emitter handler
sprite.on('contextmenu', (event) => {
    event.preventDefault();
});
// Using property-based handler
sprite.oncontextmenu = (event) => {
    event.preventDefault();
};
```

#### Default

```ts
null
```

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`oncontextmenu`](SpriteBaseMemory.md#oncontextmenu)

***

### onEvents?

> `optional` **onEvents?**: [`OnEventsHandlers`](OnEventsHandlers.md)

Defined in: [src/canvas/components/ListenerExtension.ts:30](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/canvas/components/ListenerExtension.ts#L30)

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`onEvents`](SpriteBaseMemory.md#onevents)

***

### onglobalmousemove?

> `optional` **onglobalmousemove?**: `FederatedEventHandler`\<`FederatedPointerEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:451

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`onglobalmousemove`](SpriteBaseMemory.md#onglobalmousemove)

***

### onglobalpointermove?

> `optional` **onglobalpointermove?**: `FederatedEventHandler`\<`FederatedPointerEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:658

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`onglobalpointermove`](SpriteBaseMemory.md#onglobalpointermove)

***

### onglobaltouchmove?

> `optional` **onglobaltouchmove?**: `FederatedEventHandler`\<`FederatedPointerEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:969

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`onglobaltouchmove`](SpriteBaseMemory.md#onglobaltouchmove)

***

### onmousedown?

> `optional` **onmousedown?**: `FederatedEventHandler`\<`FederatedPointerEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:360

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`onmousedown`](SpriteBaseMemory.md#onmousedown)

***

### onmouseenter?

> `optional` **onmouseenter?**: `FederatedEventHandler`\<`FederatedPointerEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:380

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`onmouseenter`](SpriteBaseMemory.md#onmouseenter)

***

### onmouseleave?

> `optional` **onmouseleave?**: `FederatedEventHandler`\<`FederatedPointerEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:400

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`onmouseleave`](SpriteBaseMemory.md#onmouseleave)

***

### onmousemove?

> `optional` **onmousemove?**: `FederatedEventHandler`\<`FederatedPointerEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:422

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`onmousemove`](SpriteBaseMemory.md#onmousemove)

***

### onmouseout?

> `optional` **onmouseout?**: `FederatedEventHandler`\<`FederatedPointerEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:471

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`onmouseout`](SpriteBaseMemory.md#onmouseout)

***

### onmouseover?

> `optional` **onmouseover?**: `FederatedEventHandler`\<`FederatedPointerEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:491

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`onmouseover`](SpriteBaseMemory.md#onmouseover)

***

### onmouseup?

> `optional` **onmouseup?**: `FederatedEventHandler`\<`FederatedPointerEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:511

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`onmouseup`](SpriteBaseMemory.md#onmouseup)

***

### onmouseupoutside?

> `optional` **onmouseupoutside?**: `FederatedEventHandler`\<`FederatedPointerEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:532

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`onmouseupoutside`](SpriteBaseMemory.md#onmouseupoutside)

***

### onpointercancel?

> `optional` **onpointercancel?**: `FederatedEventHandler`\<`FederatedPointerEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:552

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`onpointercancel`](SpriteBaseMemory.md#onpointercancel)

***

### onpointerdown?

> `optional` **onpointerdown?**: `FederatedEventHandler`\<`FederatedPointerEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:572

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`onpointerdown`](SpriteBaseMemory.md#onpointerdown)

***

### onpointerenter?

> `optional` **onpointerenter?**: `FederatedEventHandler`\<`FederatedPointerEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:592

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`onpointerenter`](SpriteBaseMemory.md#onpointerenter)

***

### onpointerleave?

> `optional` **onpointerleave?**: `FederatedEventHandler`\<`FederatedPointerEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:611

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`onpointerleave`](SpriteBaseMemory.md#onpointerleave)

***

### onpointermove?

> `optional` **onpointermove?**: `FederatedEventHandler`\<`FederatedPointerEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:631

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`onpointermove`](SpriteBaseMemory.md#onpointermove)

***

### onpointerout?

> `optional` **onpointerout?**: `FederatedEventHandler`\<`FederatedPointerEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:678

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`onpointerout`](SpriteBaseMemory.md#onpointerout)

***

### onpointerover?

> `optional` **onpointerover?**: `FederatedEventHandler`\<`FederatedPointerEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:698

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`onpointerover`](SpriteBaseMemory.md#onpointerover)

***

### onpointertap?

> `optional` **onpointertap?**: `FederatedEventHandler`\<`FederatedPointerEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:718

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`onpointertap`](SpriteBaseMemory.md#onpointertap)

***

### onpointerup?

> `optional` **onpointerup?**: `FederatedEventHandler`\<`FederatedPointerEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:738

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`onpointerup`](SpriteBaseMemory.md#onpointerup)

***

### onpointerupoutside?

> `optional` **onpointerupoutside?**: `FederatedEventHandler`\<`FederatedPointerEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:759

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`onpointerupoutside`](SpriteBaseMemory.md#onpointerupoutside)

***

### onRender?

> `optional` **onRender?**: ((`renderer`) => `void`) \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/onRenderMixin.d.ts:25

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

**renderer**

The renderer instance

#### See

Renderer For renderer capabilities

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`onRender`](SpriteBaseMemory.md#onrender)

***

### onrightclick?

> `optional` **onrightclick?**: `FederatedEventHandler`\<`FederatedPointerEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:780

Property-based event handler for the `rightclick` event.
Fired when the right mouse button is pressed and released on the object.
To keep the browser's context menu closed, listen for `contextmenu` instead.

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`onrightclick`](SpriteBaseMemory.md#onrightclick)

***

### onrightdown?

> `optional` **onrightdown?**: `FederatedEventHandler`\<`FederatedPointerEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:800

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`onrightdown`](SpriteBaseMemory.md#onrightdown)

***

### onrightup?

> `optional` **onrightup?**: `FederatedEventHandler`\<`FederatedPointerEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:820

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`onrightup`](SpriteBaseMemory.md#onrightup)

***

### onrightupoutside?

> `optional` **onrightupoutside?**: `FederatedEventHandler`\<`FederatedPointerEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:841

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`onrightupoutside`](SpriteBaseMemory.md#onrightupoutside)

***

### ontap?

> `optional` **ontap?**: `FederatedEventHandler`\<`FederatedPointerEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:861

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`ontap`](SpriteBaseMemory.md#ontap)

***

### ontouchcancel?

> `optional` **ontouchcancel?**: `FederatedEventHandler`\<`FederatedPointerEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:881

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`ontouchcancel`](SpriteBaseMemory.md#ontouchcancel)

***

### ontouchend?

> `optional` **ontouchend?**: `FederatedEventHandler`\<`FederatedPointerEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:901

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`ontouchend`](SpriteBaseMemory.md#ontouchend)

***

### ontouchendoutside?

> `optional` **ontouchendoutside?**: `FederatedEventHandler`\<`FederatedPointerEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:922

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`ontouchendoutside`](SpriteBaseMemory.md#ontouchendoutside)

***

### ontouchmove?

> `optional` **ontouchmove?**: `FederatedEventHandler`\<`FederatedPointerEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:942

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`ontouchmove`](SpriteBaseMemory.md#ontouchmove)

***

### ontouchstart?

> `optional` **ontouchstart?**: `FederatedEventHandler`\<`FederatedPointerEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:989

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`ontouchstart`](SpriteBaseMemory.md#ontouchstart)

***

### onwheel?

> `optional` **onwheel?**: `FederatedEventHandler`\<`FederatedWheelEvent`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:1011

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`onwheel`](SpriteBaseMemory.md#onwheel)

***

### origin?

> `optional` **origin?**: `number` \| `PointData`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:334

The origin point around which the container rotates and scales.
Unlike pivot, changing origin will not move the container's position.

#### Example

```ts
new Container({ origin: new Point(100, 100) }); // Rotate around point (100,100)
new Container({ origin: 50 }); // Rotate around point (50, 50)
new Container({ origin: { x: 150, y: 150 } }); // Rotate around point (150, 150)
```

#### Inherited from

`AnimatedSpriteMemory`.[`origin`](#origin)

***

### parent?

> `readonly` `optional` **parent?**: `Container`\<`ContainerChild`\>

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:273

The display object container that contains this display object.
This represents the parent-child relationship in the display tree.

#### See

 - [Container#addChild](../classes/Container.md#addchild) For adding to a parent
 - [Container#removeChild](../classes/Container.md#removechild) For removing from parent

#### Inherited from

`AnimatedSpriteMemory`.[`parent`](#parent)

***

### parentLabel?

> `optional` **parentLabel?**: `string`

Defined in: [src/canvas/interfaces/memory/CanvasBaseItemMemory.ts:15](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/canvas/interfaces/memory/CanvasBaseItemMemory.ts#L15)

The label of the parent container, if it has one

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`parentLabel`](SpriteBaseMemory.md#parentlabel)

***

### percentagePosition?

> `optional` **percentagePosition?**: `number` \| `Partial`\<`PointData`\>

Defined in: [src/canvas/components/AdditionalPositionsExtension.ts:43](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/canvas/components/AdditionalPositionsExtension.ts#L43)

is a way to set the position of the element in the canvas calculated in percentage.
For example, if you set the PixiContainer.pivot to 0.5, and:
- if you set percentagePosition to 0.5, the element will be in the center of the canvas.
- If you set percentagePosition to 0, the center of the element will be in the left end and top end of the canvas.
- If you set percentagePosition to 1, the center of the element will be in the right end and bottom end of the canvas.

**Important:** The PixiContainer.pivot field does affect the percentagePosition.

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`percentagePosition`](SpriteBaseMemory.md#percentageposition)

***

### percentageX?

> `optional` **percentageX?**: `number`

Defined in: [src/canvas/components/AdditionalPositionsExtension.ts:53](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/canvas/components/AdditionalPositionsExtension.ts#L53)

is a way to set the position of the element in the canvas calculated in percentage.
For example, if you set the PixiContainer.pivot to 0.5, and:
- if you set percentagePosition to 0.5, the element will be in the center of the canvas.
- If you set percentagePosition to 0, the center of the element will be in the left end and top end of the canvas.
- If you set percentagePosition to 1, the center of the element will be in the right end and bottom end of the canvas.

**Important:** The PixiContainer.pivot field does affect the percentagePosition.

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`percentageX`](SpriteBaseMemory.md#percentagex)

***

### percentageY?

> `optional` **percentageY?**: `number`

Defined in: [src/canvas/components/AdditionalPositionsExtension.ts:63](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/canvas/components/AdditionalPositionsExtension.ts#L63)

is a way to set the position of the element in the canvas calculated in percentage.
For example, if you set the PixiContainer.pivot to 0.5, and:
- if you set percentagePosition to 0.5, the element will be in the center of the canvas.
- If you set percentagePosition to 0, the center of the element will be in the left end and top end of the canvas.
- If you set percentagePosition to 1, the center of the element will be in the right end and bottom end of the canvas.

**Important:** The PixiContainer.pivot field does affect the percentagePosition.

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`percentageY`](SpriteBaseMemory.md#percentagey)

***

### pivot?

> `optional` **pivot?**: `number` \| `PointData`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:323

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`pivot`](SpriteBaseMemory.md#pivot)

***

### pixivnFilters?

> `optional` **pixivnFilters?**: `FilterMemory`[]

Defined in: [src/canvas/interfaces/memory/CanvasBaseItemMemory.ts:25](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/canvas/interfaces/memory/CanvasBaseItemMemory.ts#L25)

The filters applied to this element, if any - kept separate from the real, live `Filter[]`
`.filters` (inherited from the PixiJS options types this memory interface also extends) since a
memory object is serialized data, not construction options. Only filters registered with
filterDecorator/RegisteredFilters can be saved - any other `Filter` instance found
on `.filters` is skipped (with a warning) when exporting.

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`pixivnFilters`](SpriteBaseMemory.md#pixivnfilters)

***

### pixivnId

> **pixivnId**: `string`

Defined in: [src/canvas/interfaces/memory/CanvasBaseItemMemory.ts:7](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/canvas/interfaces/memory/CanvasBaseItemMemory.ts#L7)

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`pixivnId`](SpriteBaseMemory.md#pixivnid)

***

### playing?

> `optional` **playing?**: `boolean`

Defined in: [src/canvas/interfaces/memory/AnimatedSpriteMemory.ts:18](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/canvas/interfaces/memory/AnimatedSpriteMemory.ts#L18)

***

### position?

> `optional` **position?**: `PointData`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:343

The coordinate of the object relative to the local coordinates of the parent.

#### Example

```ts
new Container({ position: new Point(100, 200) }); // Set position to (100, 200)
new Container({ position: { x: 150, y: 150 } }); // Set position to (150, 150)
```

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`position`](SpriteBaseMemory.md#position)

***

### renderable?

> `optional` **renderable?**: `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:286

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

 - [Container#visible](../classes/VideoSprite.md#visible) For skipping transform updates
 - [Container#alpha](../classes/VideoSprite.md#alpha) For transparency

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`renderable`](SpriteBaseMemory.md#renderable)

***

### rotation?

> `optional` **rotation?**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:298

The rotation of the object in radians.

> [!NOTE] 'rotation' and 'angle' have the same effect on a display object;
> rotation is in radians, angle is in degrees.

#### Example

```ts
new Container({ rotation: Math.PI / 4 }); // Rotate 45 degrees
new Container({ rotation: Math.PI / 2 }); // Rotate 90 degrees
```

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`rotation`](SpriteBaseMemory.md#rotation)

***

### roundPixels?

> `optional` **roundPixels?**: `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite/Sprite.d.ts:86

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`roundPixels`](SpriteBaseMemory.md#roundpixels)

***

### scale?

> `optional` **scale?**: `number` \| `PointData`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:310

The scale factors of this object along the local coordinate axes.

The default scale is (1, 1).

#### Example

```ts
new Container({ scale: new Point(2, 2) }); // Scale by 2x
new Container({ scale: 0.5 }); // Scale by 0.5x
new Container({ scale: { x: 1.5, y: 1.5 } }); // Scale by 1.5x
```

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`scale`](SpriteBaseMemory.md#scale)

***

### setMask?

> `optional` **setMask?**: (`options`) => `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/effectsMixin.d.ts:23

#### Parameters

##### options

`Partial`\<`MaskOptionsAndMask`\>

#### Returns

`void`

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`setMask`](SpriteBaseMemory.md#setmask)

***

### skew?

> `optional` **skew?**: `PointData`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:354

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`skew`](SpriteBaseMemory.md#skew)

***

### sortableChildren?

> `optional` **sortableChildren?**: `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/sortMixin.d.ts:48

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`sortableChildren`](SpriteBaseMemory.md#sortablechildren)

***

### sortDirty?

> `optional` **sortDirty?**: `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/sortMixin.d.ts:32

**`Internal`**

Should children be sorted by zIndex at the next render call.

Will get automatically set to true if a new child is added, or if a child's zIndex changes.

#### Default

```ts
false
@internal
```

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`sortDirty`](SpriteBaseMemory.md#sortdirty)

***

### source?

> `optional` **source?**: [`AnimatedSpriteSource`](AnimatedSpriteSource.md)

Defined in: [src/canvas/interfaces/memory/AnimatedSpriteMemory.ts:12](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/canvas/interfaces/memory/AnimatedSpriteMemory.ts#L12)

The description of the frames, used to rebuild the textures on restore.

***

### tabIndex?

> `optional` **tabIndex?**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/accessibility/accessibilityTarget.d.ts:72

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`tabIndex`](SpriteBaseMemory.md#tabindex)

***

### texture?

> `optional` **texture?**: `Texture`\<`TextureSource`\<`any`\>\>

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite/Sprite.d.ts:57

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`texture`](SpriteBaseMemory.md#texture)

***

### textureData?

> `optional` **textureData?**: [`AssetMemory`](AssetMemory.md)

Defined in: [src/canvas/interfaces/memory/SpriteMemory.ts:12](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/canvas/interfaces/memory/SpriteMemory.ts#L12)

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`textureData`](SpriteBaseMemory.md#texturedata)

***

### tint?

> `optional` **tint?**: `ColorSource`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:222

The tint applied to the sprite.

This can be any valid ColorSource.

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

 - [Container#alpha](../classes/VideoSprite.md#alpha) For transparency
 - [Container#visible](../classes/VideoSprite.md#visible) For visibility control

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`tint`](SpriteBaseMemory.md#tint)

***

### updateAnchor?

> `optional` **updateAnchor?**: `boolean`

Defined in: [src/canvas/interfaces/memory/AnimatedSpriteMemory.ts:15](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/canvas/interfaces/memory/AnimatedSpriteMemory.ts#L15)

***

### visible?

> `optional` **visible?**: `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:367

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

 - [Container#renderable](../classes/VideoSprite.md#renderable) For render-only control
 - [Container#alpha](../classes/VideoSprite.md#alpha) For transparency

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`visible`](SpriteBaseMemory.md#visible)

***

### width?

> `optional` **width?**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/measureMixin.d.ts:20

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

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`width`](SpriteBaseMemory.md#width)

***

### x?

> `optional` **x?**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:377

The position of the container on the x axis relative to the local coordinates of the parent.

An alias to position.x

#### Example

```ts
new Container({ x: 100 }); // Set x position to 100
```

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`x`](SpriteBaseMemory.md#x)

***

### xAlign?

> `optional` **xAlign?**: `number`

Defined in: [src/canvas/components/AdditionalPositionsExtension.ts:23](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/canvas/components/AdditionalPositionsExtension.ts#L23)

is a way to set the position of the element in the canvas. compared to position, align, it is a percentage used to determine the proximity from the edges of the canvas.
For example:
- if you set align to 0.5, the element will be in the center of the canvas.
- if you set align to 0, the left end and a top end of the element will be in the left end and top end of the canvas.
- if you set align to 1, the right end and a bottom end of the element will be in the right end and bottom end of the canvas.

**Important:** The PixiContainer.pivot field does not affect the alignment.

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`xAlign`](SpriteBaseMemory.md#xalign)

***

### y?

> `optional` **y?**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:387

The position of the container on the y axis relative to the local coordinates of the parent.

An alias to position.y

#### Example

```ts
new Container({ y: 200 }); // Set y position to 200
```

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`y`](SpriteBaseMemory.md#y)

***

### yAlign?

> `optional` **yAlign?**: `number`

Defined in: [src/canvas/components/AdditionalPositionsExtension.ts:33](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/canvas/components/AdditionalPositionsExtension.ts#L33)

is a way to set the position of the element in the canvas. compared to position, align, it is a percentage used to determine the proximity from the edges of the canvas.
For example:
- if you set align to 0.5, the element will be in the center of the canvas.
- if you set align to 0, the left end and a top end of the element will be in the left end and top end of the canvas.
- if you set align to 1, the right end and a bottom end of the element will be in the right end and bottom end of the canvas.

**Important:** The PixiContainer.pivot field does not affect the alignment.

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`yAlign`](SpriteBaseMemory.md#yalign)

***

### zIndex?

> `optional` **zIndex?**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/sortMixin.d.ts:24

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

 - [Container#sortableChildren](../classes/VideoSprite.md#sortablechildren) For enabling sorting
 - [Container#sortChildren](../classes/Container.md#sortchildren) For manual sorting

#### Default

```ts
0
```

#### Inherited from

[`SpriteBaseMemory`](SpriteBaseMemory.md).[`zIndex`](SpriteBaseMemory.md#zindex)
