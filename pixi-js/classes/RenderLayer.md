[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / RenderLayer

# Class: RenderLayer

Defined in: node\_modules/pixi.js/lib/scene/layers/RenderLayer.d.ts:159

The RenderLayer API provides a way to control the rendering order of objects independently
of their logical parent-child relationships in the scene graph.
This allows developers to decouple how objects are transformed
(via their logical parent) from how they are rendered on the screen.

### Key Concepts

#### RenderLayers Control Rendering Order:
- RenderLayers define where in the render stack objects are drawn,
but they do not affect an object's transformations (e.g., position, scale, rotation) or logical hierarchy.
- RenderLayers can be added anywhere in the scene graph.

#### Logical Parenting Remains Unchanged:
- Objects still have a logical parent for transformations via addChild.
- Assigning an object to a layer does not reparent it.

#### Explicit Control:
- Developers assign objects to layers using renderLayer.add and remove them using renderLayer.remove.
---
### API Details

#### 1. Creating a RenderLayer
A RenderLayer is a lightweight object responsible for controlling render order.
It has no children or transformations of its own
but can be inserted anywhere in the scene graph to define its render position.
```js
const layer = new RenderLayer();
app.stage.addChild(layer); // Insert the layer into the scene graph
```

#### 2. Adding Objects to a Layer
Use renderLayer.add to assign an object to a layer.
This overrides the object's default render order defined by its logical parent.
```js
const rect = new Graphics();
container.addChild(rect);    // Add to logical parent
layer.attach(rect);      // Control render order via the layer
```

#### 3. Removing Objects from a Layer
To stop an object from being rendered in the layer, use remove.
```js
layer.remove(rect); // Stop rendering rect via the layer
```
When an object is removed from its logical parent (removeChild), it is automatically removed from the layer.

#### 4. Re-Adding Objects to Layers
If an object is re-added to a logical parent, it does not automatically reassign itself to the layer.
Developers must explicitly reassign it.
```js
container.addChild(rect);    // Logical parent
layer.attach(rect);      // Explicitly reassign to the layer
```

#### 5. Layer Position in Scene Graph
A layer's position in the scene graph determines its render priority relative to other layers and objects.
Layers can be inserted anywhere in the scene graph.
```js
const backgroundLayer = new RenderLayer();
const uiLayer = new RenderLayer();

app.stage.addChild(backgroundLayer);
app.stage.addChild(world);
app.stage.addChild(uiLayer);
```
This is a new API and therefore considered experimental at this stage.
While the core is pretty robust, there are still a few tricky issues we need to tackle.
However, even with the known issues below, we believe this API is incredibly useful!

Known issues:
 - Interaction may not work as expected since hit testing does not account for the visual render order created by layers.
   For example, if an object is visually moved to the front via a layer, hit testing will still use its original position.
 - RenderLayers and their children must all belong to the same renderGroup to work correctly.
 - Filters on ancestor containers do not apply to children attached to a RenderLayer.
   This is because render layer children are rendered outside their parent's filter scope
   (filters capture children into a texture via push/pop, but render layer children skip
   their parent's collection and render at the layer's position instead).

## Standard

## Extends

- [`Container`](Container.md)

## Constructors

### Constructor

> **new RenderLayer**(`options?`): `RenderLayer`

Defined in: node\_modules/pixi.js/lib/scene/layers/RenderLayer.d.ts:250

Creates a new RenderLayer instance

#### Parameters

##### options?

[`RenderLayerOptions`](../interfaces/RenderLayerOptions.md)

Configuration options for the RenderLayer

#### Returns

`RenderLayer`

#### Overrides

[`Container`](Container.md).[`constructor`](Container.md#constructor)

## Properties

### \_\_devtoolIgnore?

> `optional` **\_\_devtoolIgnore?**: `boolean`

Defined in: node\_modules/@pixi/devtools/global.d.ts:35

#### Inherited from

[`Container`](Container.md).[`__devtoolIgnore`](Container.md#__devtoolignore)

***

### \_\_devtoolIgnoreChildren?

> `optional` **\_\_devtoolIgnoreChildren?**: `string`

Defined in: node\_modules/@pixi/devtools/global.d.ts:36

#### Inherited from

[`Container`](Container.md).[`__devtoolIgnoreChildren`](Container.md#__devtoolignorechildren)

***

### \_\_devtoolLocked?

> `optional` **\_\_devtoolLocked?**: `boolean`

Defined in: node\_modules/@pixi/devtools/global.d.ts:37

#### Inherited from

[`Container`](Container.md).[`__devtoolLocked`](Container.md#__devtoollocked)

***

### \_cx

> **\_cx**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:751

**`Internal`**

The X-coordinate value of the normalized local X axis,
the first column of the local transformation matrix without a scale.

#### Inherited from

[`Container`](Container.md).[`_cx`](Container.md#_cx)

***

### \_cy

> **\_cy**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:763

**`Internal`**

The X-coordinate value of the normalized local Y axis,
the second column of the local transformation matrix without a scale.

#### Inherited from

[`Container`](Container.md).[`_cy`](Container.md#_cy)

***

### \_pivot

> **\_pivot**: [`ObservablePoint`](ObservablePoint.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:734

**`Internal`**

The pivot point of the container that it rotates around.

#### Inherited from

[`Container`](Container.md).[`_pivot`](Container.md#_pivot)

***

### \_position

> **\_position**: [`ObservablePoint`](ObservablePoint.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:724

**`Internal`**

The coordinate of the object relative to the local coordinates of the parent.

#### Inherited from

[`Container`](Container.md).[`_position`](Container.md#_position)

***

### \_scale

> **\_scale**: [`ObservablePoint`](ObservablePoint.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:729

**`Internal`**

The scale factor of the object.

#### Inherited from

[`Container`](Container.md).[`_scale`](Container.md#_scale)

***

### \_skew

> **\_skew**: [`ObservablePoint`](ObservablePoint.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:745

**`Internal`**

The skew amount, on the x and y axis.

#### Inherited from

[`Container`](Container.md).[`_skew`](Container.md#_skew)

***

### \_sx

> **\_sx**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:757

**`Internal`**

The Y-coordinate value of the normalized local X axis,
the first column of the local transformation matrix without a scale.

#### Inherited from

[`Container`](Container.md).[`_sx`](Container.md#_sx)

***

### \_sy

> **\_sy**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:769

**`Internal`**

The Y-coordinate value of the normalized local Y axis,
the second column of the local transformation matrix without a scale.

#### Inherited from

[`Container`](Container.md).[`_sy`](Container.md#_sy)

***

### \_updateFlags

> **\_updateFlags**: `number`

Defined in: node\_modules/pixi.js/lib/scene/layers/RenderLayer.d.ts:222

**`Internal`**

#### Overrides

`Container._updateFlags`

***

### \_zIndex

> **\_zIndex**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/sortMixin.d.ts:60

**`Internal`**

#### Inherited from

[`Container`](Container.md).[`_zIndex`](Container.md#_zindex)

***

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

[`AccessibleOptions`](../interfaces/AccessibleOptions.md).[`accessible`](../interfaces/AccessibleOptions.md#accessible)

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

[`AccessibleOptions`](../interfaces/AccessibleOptions.md).[`accessibleChildren`](../interfaces/AccessibleOptions.md#accessiblechildren)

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

[`AccessibleOptions`](../interfaces/AccessibleOptions.md).[`accessibleHint`](../interfaces/AccessibleOptions.md#accessiblehint)

***

### accessiblePointerEvents?

> `optional` **accessiblePointerEvents?**: [`PointerEvents`](../type-aliases/PointerEvents.md)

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

[`AccessibleOptions`](../interfaces/AccessibleOptions.md).[`accessiblePointerEvents`](../interfaces/AccessibleOptions.md#accessiblepointerevents)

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

[`AccessibleOptions`](../interfaces/AccessibleOptions.md).[`accessibleText`](../interfaces/AccessibleOptions.md#accessibletext)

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

[`AccessibleOptions`](../interfaces/AccessibleOptions.md).[`accessibleTitle`](../interfaces/AccessibleOptions.md#accessibletitle)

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

[`AccessibleOptions`](../interfaces/AccessibleOptions.md).[`accessibleType`](../interfaces/AccessibleOptions.md#accessibletype)

***

### allowChildren

> **allowChildren**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:10

**`Internal`**

#### Inherited from

[`Container`](Container.md).[`allowChildren`](Container.md#allowchildren)

***

### boundsArea

> **boundsArea**: [`Rectangle`](Rectangle.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:815

An optional bounds area for this container. Setting this rectangle will stop the renderer
from recursively measuring the bounds of each children and instead use this single boundArea.

> [!IMPORTANT] This is great for optimisation! If for example you have a
> 1000 spinning particles and you know they all sit within a specific bounds,
> then setting it will mean the renderer will not need to measure the
> 1000 children to find the bounds. Instead it will just use the bounds you set.

#### Example

```ts
const container = new Container();
container.boundsArea = new Rectangle(0, 0, 500, 500);
```

#### Inherited from

[`Container`](Container.md).[`boundsArea`](Container.md#boundsarea)

***

### ~~cacheAsBitmap~~

> **cacheAsBitmap**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/cacheAsTextureMixin.d.ts:61

Legacy property for backwards compatibility with PixiJS v7 and below.
Use `cacheAsTexture` instead.

#### Deprecated

since 8.0.0

#### Inherited from

[`Container`](Container.md).[`cacheAsBitmap`](Container.md#cacheasbitmap)

***

### cacheAsTexture

> **cacheAsTexture**: (`val`) => `void`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/cacheAsTextureMixin.d.ts:45

Caches this container as a texture. This allows the container to be rendered as a single texture,
which can improve performance for complex static containers.

#### Parameters

##### val

`boolean` \| [`CacheAsTextureOptions`](../interfaces/CacheAsTextureOptions.md)

If true, enables caching with default options.
            If false, disables caching.
            Can also pass options object to configure caching behavior.

#### Returns

`void`

#### Example

```ts
// Basic caching
container.cacheAsTexture(true);

// With custom options
container.cacheAsTexture({
    resolution: 2,
    antialias: true,
});

// Disable caching
container.cacheAsTexture(false);

// Cache a complex UI
const ui = new Container();
// Add multiple children...
ui.cacheAsTexture(true);
ui.updateCacheTexture(); // Update if contents change
```

#### See

 - [Container#updateCacheTexture](Container.md#updatecachetexture) For updating cached content
 - [Container#isCachedAsTexture](../interfaces/CacheAsTextureMixin.md#iscachedastexture) For checking cache state

#### Inherited from

[`Container`](Container.md).[`cacheAsTexture`](Container.md#cacheastexture)

***

### children

> `readonly` **children**: [`ContainerChild`](../type-aliases/ContainerChild.md)[]

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:639

The array of children of this container. Each child must be a Container or extend from it.

The array is read-only, but its contents can be modified using Container methods.

#### Example

```ts
// Access children
const firstChild = container.children[0];
const lastChild = container.children[container.children.length - 1];
```

#### See

 - [Container#addChild](Container.md#addchild) For adding children
 - [Container#removeChild](Container.md#removechild) For removing children

#### Inherited from

[`Container`](Container.md).[`children`](Container.md#children)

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

[`CullingMixinConstructor`](../interfaces/CullingMixinConstructor.md).[`cullable`](../interfaces/CullingMixinConstructor.md#cullable)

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

[`CullingMixinConstructor`](../interfaces/CullingMixinConstructor.md).[`cullableChildren`](../interfaces/CullingMixinConstructor.md#cullablechildren)

***

### cullArea?

> `optional` **cullArea?**: [`Rectangle`](Rectangle.md)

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

[`CullingMixinConstructor`](../interfaces/CullingMixinConstructor.md).[`cullArea`](../interfaces/CullingMixinConstructor.md#cullarea)

***

### cursor?

> `optional` **cursor?**: [`Cursor`](../type-aliases/Cursor.md) \| `string` & `object`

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

 - [EventSystem.cursorStyles](EventSystem.md#cursorstyles) For setting global cursor styles
 - [https://developer.mozilla.org/en-US/docs/Web/CSS/cursor](https://developer.mozilla.org/en-US/docs/Web/CSS/cursor) MDN Cursor Documentation

#### Inherited from

[`Container`](Container.md).[`cursor`](Container.md#cursor)

***

### depthOfChildModified

> **depthOfChildModified**: () => `void`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/sortMixin.d.ts:74

**`Internal`**

#### Returns

`void`

#### Inherited from

[`Container`](Container.md).[`depthOfChildModified`](Container.md#depthofchildmodified)

***

### destroyed

> **destroyed**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/layers/RenderLayer.d.ts:226

**`Internal`**

#### Overrides

[`Container`](Container.md).[`destroyed`](Container.md#destroyed)

***

### didChange

> **didChange**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/layers/RenderLayer.d.ts:220

**`Internal`**

#### Overrides

`Container.didChange`

***

### effects?

> `optional` **effects?**: [`Effect`](../interfaces/Effect.md)[]

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/effectsMixin.d.ts:183

todo Needs docs

#### Advanced

#### Inherited from

[`Container`](Container.md).[`effects`](Container.md#effects)

***

### eventMode?

> `optional` **eventMode?**: [`EventMode`](../type-aliases/EventMode.md)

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

[`Container`](Container.md).[`eventMode`](Container.md#eventmode)

***

### filterArea?

> `optional` **filterArea?**: [`Rectangle`](Rectangle.md)

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/effectsMixin.d.ts:178

The area the filter is applied to. This is used as an optimization to define a specific region
for filter effects instead of calculating the display object bounds each frame.

> [!NOTE]
> Setting this to a custom Rectangle allows you to define a specific area for filter effects,
> which can improve performance by avoiding expensive bounds calculations.

#### Example

```ts
// Set specific filter area
container.filterArea = new Rectangle(0, 0, 100, 100);

// Optimize filter region
const screen = app.screen;
container.filterArea = new Rectangle(
    screen.x,
    screen.y,
    screen.width,
    screen.height
);
```

#### See

 - [Container#filters](Container.md#filters) For applying filters
 - [Rectangle](Rectangle.md) For area definition

#### Inherited from

[`Container`](Container.md).[`filterArea`](Container.md#filterarea)

***

### globalDisplayStatus

> **globalDisplayStatus**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:798

**`Internal`**

#### Inherited from

[`Container`](Container.md).[`globalDisplayStatus`](Container.md#globaldisplaystatus)

***

### groupAlpha

> **groupAlpha**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:780

**`Internal`**

#### Inherited from

[`Container`](Container.md).[`groupAlpha`](Container.md#groupalpha)

***

### groupBlendMode

> **groupBlendMode**: [`BLEND_MODES`](../type-aliases/BLEND_MODES.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:788

**`Internal`**

#### Inherited from

[`Container`](Container.md).[`groupBlendMode`](Container.md#groupblendmode)

***

### groupColor

> **groupColor**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:782

**`Internal`**

#### Inherited from

[`Container`](Container.md).[`groupColor`](Container.md#groupcolor)

***

### groupColorAlpha

> **groupColorAlpha**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:784

**`Internal`**

#### Inherited from

[`Container`](Container.md).[`groupColorAlpha`](Container.md#groupcoloralpha)

***

### groupTransform

> `readonly` **groupTransform**: [`Matrix`](Matrix.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:705

The group transform is a transform relative to the render group it belongs too.
If this container is render group then this will be an identity matrix. other wise it
will be the same as the relativeGroupTransform.
Use this value when actually rendering things to the screen

#### Advanced

#### Inherited from

[`Container`](Container.md).[`groupTransform`](Container.md#grouptransform)

***

### hitArea?

> `optional` **hitArea?**: [`IHitArea`](../interfaces/IHitArea.md) \| `null`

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

[`Container`](Container.md).[`hitArea`](Container.md#hitarea)

***

### interactive?

> `optional` **interactive?**: `boolean`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:238

Whether this object should fire UI events. This is an alias for `eventMode` set to `'static'` or `'passive'`.
Setting this to true will enable interaction events like `pointerdown`, `click`, etc.
Setting it to false will disable all interaction events on this object.

#### See

[Container.eventMode](../interfaces/FederatedOptions.md#eventmode)

#### Example

```ts
// Enable interaction events
sprite.interactive = true;  // Sets eventMode = 'static'
sprite.interactive = false; // Sets eventMode = 'passive'
```

#### Inherited from

[`Container`](Container.md).[`interactive`](Container.md#interactive)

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

[`Container`](Container.md).[`interactiveChildren`](Container.md#interactivechildren)

***

### isCachedAsTexture

> `readonly` **isCachedAsTexture**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/cacheAsTextureMixin.d.ts:75

Whether this container is currently cached as a texture.

#### Example

```ts
// Check cache state
if (container.isCachedAsTexture) {
    console.log('Container is cached');
}
```

#### See

 - [Container#cacheAsTexture](Container.md#cacheastexture) For enabling caching
 - [Container#updateCacheTexture](Container.md#updatecachetexture) For updating cache

#### Inherited from

[`Container`](Container.md).[`isCachedAsTexture`](Container.md#iscachedastexture)

***

### isInteractive

> **isInteractive**: () => `boolean`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:1040

Determines if the container is interactive or not

#### Returns

`boolean`

Whether the container is interactive or not

#### Since

7.2.0

#### Example

```ts
import { Sprite } from 'pixi.js';

const sprite = new Sprite(texture);
sprite.eventMode = 'static';
sprite.isInteractive(); // true

sprite.eventMode = 'dynamic';
sprite.isInteractive(); // true

sprite.eventMode = 'none';
sprite.isInteractive(); // false

sprite.eventMode = 'passive';
sprite.isInteractive(); // false

sprite.eventMode = 'auto';
sprite.isInteractive(); // false
```

#### Inherited from

[`Container`](Container.md).[`isInteractive`](Container.md#isinteractive)

***

### label

> **label**: `string`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/findMixin.d.ts:8

The instance label of the object.

#### Default

```ts
null
```

#### Inherited from

[`VideoSpriteMemory`](../../index/interfaces/VideoSpriteMemory.md).[`label`](../../index/interfaces/VideoSpriteMemory.md#label)

***

### layerParentId

> **layerParentId**: `string`

Defined in: node\_modules/pixi.js/lib/scene/layers/RenderLayer.d.ts:228

**`Internal`**

#### Overrides

[`Container`](Container.md).[`layerParentId`](Container.md#layerparentid)

***

### localAlpha

> **localAlpha**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:778

**`Internal`**

#### Inherited from

[`Container`](Container.md).[`localAlpha`](Container.md#localalpha)

***

### localBlendMode

> **localBlendMode**: [`BLEND_MODES`](../type-aliases/BLEND_MODES.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:786

**`Internal`**

#### Inherited from

[`Container`](Container.md).[`localBlendMode`](Container.md#localblendmode)

***

### localColor

> **localColor**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:776

**`Internal`**

#### Inherited from

[`Container`](Container.md).[`localColor`](Container.md#localcolor)

***

### localDisplayStatus

> **localDisplayStatus**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:796

**`Internal`**

This property holds three bits: culled, visible, renderable
the third bit represents culling (0 = culled, 1 = not culled) 0b100
the second bit represents visibility (0 = not visible, 1 = visible) 0b010
the first bit represents renderable (0 = not renderable, 1 = renderable) 0b001

#### Inherited from

[`Container`](Container.md).[`localDisplayStatus`](Container.md#localdisplaystatus)

***

### localTransform

> `readonly` **localTransform**: [`Matrix`](Matrix.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:688

Current transform of the object based on local factors: position, scale, other stuff.
This matrix represents the local transformation without any parent influence.

#### Example

```ts
// Basic transform access
const localMatrix = sprite.localTransform;
console.log(localMatrix.toString());
```

#### See

 - [Container#worldTransform](Container.md#worldtransform) For global transform
 - [Container#groupTransform](Container.md#grouptransform) For render group transform

#### Inherited from

[`Container`](Container.md).[`localTransform`](Container.md#localtransform)

***

### mask

> **mask**: [`Mask`](../type-aliases/Mask.md)

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/effectsMixin.d.ts:254

Sets a mask for the displayObject. A mask is an object that limits the visibility of an
object to the shape of the mask applied to it.

> [!IMPORTANT] In PixiJS a regular mask must be a [Graphics](Graphics.md) or a [Sprite](Sprite.md) object.
> This allows for much faster masking in canvas as it uses shape clipping.
> A mask of an object must be in the subtree of its parent.
> Otherwise, `getLocalBounds` may calculate incorrect bounds, which makes the container's width and height wrong.

Sprite masks read the red channel by default. Use [Container#setMask](../interfaces/EffectsMixin.md#setmask) with `channel: 'alpha'`
to read the alpha channel instead. See [MaskOptions#channel](../interfaces/MaskOptions.md#channel) for details.

#### Example

```ts
// Apply mask to sprite
const sprite = new Sprite(texture);
sprite.mask = graphics;

// Remove mask
sprite.mask = null;
```

#### See

 - [Graphics](Graphics.md) For creating mask shapes
 - [Sprite](Sprite.md) For texture-based masks
 - [Container#setMask](../interfaces/EffectsMixin.md#setmask) For advanced mask options including channel selection

#### Inherited from

[`Container`](Container.md).[`mask`](Container.md#mask)

***

### ~~name~~

> **name**: `string`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/findMixin.d.ts:24

The instance name of the object.

#### Deprecated

since 8.0.0

#### See

Container#label

#### Default

```ts
null
```

#### Inherited from

[`Container`](Container.md).[`name`](Container.md#name)

***

### onclick?

> `optional` **onclick?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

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

[`Container`](Container.md).[`onclick`](Container.md#onclick)

***

### onglobalmousemove?

> `optional` **onglobalmousemove?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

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

[`Container`](Container.md).[`onglobalmousemove`](Container.md#onglobalmousemove)

***

### onglobalpointermove?

> `optional` **onglobalpointermove?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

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

[`Container`](Container.md).[`onglobalpointermove`](Container.md#onglobalpointermove)

***

### onglobaltouchmove?

> `optional` **onglobaltouchmove?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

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

[`Container`](Container.md).[`onglobaltouchmove`](Container.md#onglobaltouchmove)

***

### onmousedown?

> `optional` **onmousedown?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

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

[`Container`](Container.md).[`onmousedown`](Container.md#onmousedown)

***

### onmouseenter?

> `optional` **onmouseenter?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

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

[`Container`](Container.md).[`onmouseenter`](Container.md#onmouseenter)

***

### onmouseleave?

> `optional` **onmouseleave?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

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

[`Container`](Container.md).[`onmouseleave`](Container.md#onmouseleave)

***

### onmousemove?

> `optional` **onmousemove?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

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

[`Container`](Container.md).[`onmousemove`](Container.md#onmousemove)

***

### onmouseout?

> `optional` **onmouseout?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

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

[`Container`](Container.md).[`onmouseout`](Container.md#onmouseout)

***

### onmouseover?

> `optional` **onmouseover?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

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

[`Container`](Container.md).[`onmouseover`](Container.md#onmouseover)

***

### onmouseup?

> `optional` **onmouseup?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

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

[`Container`](Container.md).[`onmouseup`](Container.md#onmouseup)

***

### onmouseupoutside?

> `optional` **onmouseupoutside?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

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

[`Container`](Container.md).[`onmouseupoutside`](Container.md#onmouseupoutside)

***

### onpointercancel?

> `optional` **onpointercancel?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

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

[`Container`](Container.md).[`onpointercancel`](Container.md#onpointercancel)

***

### onpointerdown?

> `optional` **onpointerdown?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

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

[`Container`](Container.md).[`onpointerdown`](Container.md#onpointerdown)

***

### onpointerenter?

> `optional` **onpointerenter?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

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

[`Container`](Container.md).[`onpointerenter`](Container.md#onpointerenter)

***

### onpointerleave?

> `optional` **onpointerleave?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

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

[`Container`](Container.md).[`onpointerleave`](Container.md#onpointerleave)

***

### onpointermove?

> `optional` **onpointermove?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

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

[`Container`](Container.md).[`onpointermove`](Container.md#onpointermove)

***

### onpointerout?

> `optional` **onpointerout?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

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

[`Container`](Container.md).[`onpointerout`](Container.md#onpointerout)

***

### onpointerover?

> `optional` **onpointerover?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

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

[`Container`](Container.md).[`onpointerover`](Container.md#onpointerover)

***

### onpointertap?

> `optional` **onpointertap?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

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

[`Container`](Container.md).[`onpointertap`](Container.md#onpointertap)

***

### onpointerup?

> `optional` **onpointerup?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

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

[`Container`](Container.md).[`onpointerup`](Container.md#onpointerup)

***

### onpointerupoutside?

> `optional` **onpointerupoutside?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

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

[`Container`](Container.md).[`onpointerupoutside`](Container.md#onpointerupoutside)

***

### onRender

> **onRender**: ((`renderer`) => `void`) \| `null`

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

[Renderer](../type-aliases/Renderer.md) For renderer capabilities

#### Inherited from

[`OnRenderMixinConstructor`](../interfaces/OnRenderMixinConstructor.md).[`onRender`](../interfaces/OnRenderMixinConstructor.md#onrender)

***

### onrightclick?

> `optional` **onrightclick?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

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

[`Container`](Container.md).[`onrightclick`](Container.md#onrightclick)

***

### onrightdown?

> `optional` **onrightdown?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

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

[`Container`](Container.md).[`onrightdown`](Container.md#onrightdown)

***

### onrightup?

> `optional` **onrightup?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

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

[`Container`](Container.md).[`onrightup`](Container.md#onrightup)

***

### onrightupoutside?

> `optional` **onrightupoutside?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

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

[`Container`](Container.md).[`onrightupoutside`](Container.md#onrightupoutside)

***

### ontap?

> `optional` **ontap?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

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

[`Container`](Container.md).[`ontap`](Container.md#ontap)

***

### ontouchcancel?

> `optional` **ontouchcancel?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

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

[`Container`](Container.md).[`ontouchcancel`](Container.md#ontouchcancel)

***

### ontouchend?

> `optional` **ontouchend?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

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

[`Container`](Container.md).[`ontouchend`](Container.md#ontouchend)

***

### ontouchendoutside?

> `optional` **ontouchendoutside?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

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

[`Container`](Container.md).[`ontouchendoutside`](Container.md#ontouchendoutside)

***

### ontouchmove?

> `optional` **ontouchmove?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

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

[`Container`](Container.md).[`ontouchmove`](Container.md#ontouchmove)

***

### ontouchstart?

> `optional` **ontouchstart?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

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

[`Container`](Container.md).[`ontouchstart`](Container.md#ontouchstart)

***

### onwheel?

> `optional` **onwheel?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedWheelEvent`](FederatedWheelEvent.md)\> \| `null`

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

[`Container`](Container.md).[`onwheel`](Container.md#onwheel)

***

### parent

> **parent**: [`Container`](Container.md)\<[`ContainerChild`](../type-aliases/ContainerChild.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/scene/layers/RenderLayer.d.ts:218

**`Internal`**

#### Overrides

[`Container`](Container.md).[`parent`](Container.md#parent)

***

### parentRenderLayer

> **parentRenderLayer**: `null`

Defined in: node\_modules/pixi.js/lib/scene/layers/RenderLayer.d.ts:224

**`Internal`**

#### Overrides

[`Container`](Container.md).[`parentRenderLayer`](Container.md#parentrenderlayer)

***

### relativeGroupTransform

> `readonly` **relativeGroupTransform**: [`Matrix`](Matrix.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:696

The relative group transform is a transform relative to the render group it belongs too. It will include all parent
transforms and up to the render group (think of it as kind of like a stage - but the stage can be nested).
If this container is is self a render group matrix will be relative to its parent render group

#### Advanced

#### Inherited from

[`Container`](Container.md).[`relativeGroupTransform`](Container.md#relativegrouptransform)

***

### renderLayerChildren

> `readonly` **renderLayerChildren**: [`Container`](Container.md)\<[`ContainerChild`](../type-aliases/ContainerChild.md)\>[]

Defined in: node\_modules/pixi.js/lib/scene/layers/RenderLayer.d.ts:216

The list of objects that this layer is responsible for rendering. Objects in this list maintain
their original parent in the scene graph but are rendered as part of this layer.

#### Example

```ts
const layer = new RenderLayer();
const sprite = new Sprite(texture);

// Add sprite to scene graph for transforms
container.addChild(sprite);

// Add to layer for render order control
layer.attach(sprite);
console.log(layer.renderLayerChildren.length); // 1

// Access objects in the layer
layer.renderLayerChildren.forEach(child => {
    console.log('Layer child:', child);
});

// Check if object is in layer
const isInLayer = layer.renderLayerChildren.includes(sprite);

// Clear all objects from layer
layer.detachAll();
console.log(layer.renderLayerChildren.length); // 0
```

#### See

 - [RenderLayer#attach](#attach) For adding objects to the layer
 - [RenderLayer#detach](#detach) For removing objects from the layer
 - [RenderLayer#detachAll](#detachall) For removing all objects from the layer

***

### renderPipeId

> `readonly` **renderPipeId**: `string`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:800

**`Internal`**

#### Inherited from

[`Container`](Container.md).[`renderPipeId`](Container.md#renderpipeid)

***

### sortableChildren

> **sortableChildren**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/layers/RenderLayer.d.ts:243

If true, the layer's children will be sorted by zIndex before rendering.
If false, you can manually sort the children using sortRenderLayerChildren when needed.

#### Default

```ts
false
```

#### Example

```ts
const layer = new RenderLayer({
    sortableChildren: true // Automatically sorts children by zIndex
});
```

#### See

 - [RenderLayer#sortRenderLayerChildren](#sortrenderlayerchildren) For manual sorting
 - [RenderLayer#sortFunction](#sortfunction) For customizing the sort logic
 - [Container#zIndex](DOMContainer.md#zindex) For the default sort property

#### Overrides

[`VideoSpriteMemory`](../../index/interfaces/VideoSpriteMemory.md).[`sortableChildren`](../../index/interfaces/VideoSpriteMemory.md#sortablechildren)

***

### sortChildren

> **sortChildren**: () => `void`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/sortMixin.d.ts:72

Sorts children by zIndex value. Only sorts if container is marked as dirty.

#### Returns

`void`

#### Example

```ts
// Basic sorting
particles.zIndex = 2;     // Will mark as dirty
container.sortChildren();
```

#### See

 - [Container#sortableChildren](DOMContainer.md#sortablechildren) For enabling automatic sorting
 - [Container#zIndex](DOMContainer.md#zindex) For setting child order

#### Inherited from

[`Container`](Container.md).[`sortChildren`](Container.md#sortchildren)

***

### sortDirty

> **sortDirty**: `boolean`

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

[`VideoSpriteMemory`](../../index/interfaces/VideoSpriteMemory.md).[`sortDirty`](../../index/interfaces/VideoSpriteMemory.md#sortdirty)

***

### sortFunction

> **sortFunction**: (`a`, `b`) => `number`

Defined in: node\_modules/pixi.js/lib/scene/layers/RenderLayer.d.ts:183

Function used to sort layer children if sortableChildren is true

#### Parameters

##### a

[`Container`](Container.md)

##### b

[`Container`](Container.md)

#### Returns

`number`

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

[`AccessibleOptions`](../interfaces/AccessibleOptions.md).[`tabIndex`](../interfaces/AccessibleOptions.md#tabindex)

***

### uid

> `readonly` **uid**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:610

**`Internal`**

unique id for this container

#### Inherited from

[`Container`](Container.md).[`uid`](Container.md#uid)

***

### updateCacheTexture

> **updateCacheTexture**: () => `void`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/cacheAsTextureMixin.d.ts:55

Updates the cached texture of this container. This will flag the container's cached texture
to be redrawn on the next render.

#### Returns

`void`

#### Example

```ts
// Basic update after changes
container.updateCacheTexture();
```

#### Inherited from

[`Container`](Container.md).[`updateCacheTexture`](Container.md#updatecachetexture)

***

### updateTick

> **updateTick**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:674

**`Internal`**

#### Inherited from

[`Container`](Container.md).[`updateTick`](Container.md#updatetick)

***

### zIndex

> **zIndex**: `number`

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

 - [Container#sortableChildren](DOMContainer.md#sortablechildren) For enabling sorting
 - [Container#sortChildren](Container.md#sortchildren) For manual sorting

#### Default

```ts
0
```

#### Inherited from

[`VideoSpriteMemory`](../../index/interfaces/VideoSpriteMemory.md).[`zIndex`](../../index/interfaces/VideoSpriteMemory.md#zindex)

***

### defaultOptions

> `static` **defaultOptions**: [`RenderLayerOptions`](../interfaces/RenderLayerOptions.md)

Defined in: node\_modules/pixi.js/lib/scene/layers/RenderLayer.d.ts:181

Default options for RenderLayer instances. These options control the sorting behavior
of objects within the render layer.

#### Example

```ts
// Create a custom render layer with modified default options
RenderLayer.defaultOptions = {
    sortableChildren: true,
    sortFunction: (a, b) => a.y - b.y // Sort by vertical position
};

// All new render layers will use these defaults
const layer1 = new RenderLayer();
// layer1 will have sortableChildren = true
```

#### See

 - RenderLayer For the main render layer class
 - [Container#zIndex](DOMContainer.md#zindex) For the default sort property
 - [RenderLayer#sortRenderLayerChildren](#sortrenderlayerchildren) For manual sorting

***

### prefixed

> `static` **prefixed**: `string` \| `boolean`

Defined in: node\_modules/eventemitter3/index.d.ts:9

#### Inherited from

[`Container`](Container.md).[`prefixed`](Container.md#prefixed)

## Accessors

### alpha

#### Get Signature

> **get** **alpha**(): `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1246

The opacity of the object relative to its parent's opacity.
Value ranges from 0 (fully transparent) to 1 (fully opaque).

##### Example

```ts
// Basic transparency
sprite.alpha = 0.5; // 50% opacity

// Inherited opacity
container.alpha = 0.5;
const child = new Sprite(texture);
child.alpha = 0.5;
container.addChild(child);
// child's effective opacity is 0.25 (0.5 * 0.5)
```

##### Default

```ts
1
```

##### See

 - [Container#visible](Container.md#visible) For toggling visibility
 - [Container#renderable](Container.md#renderable) For render control

##### Returns

`number`

#### Set Signature

> **set** **alpha**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1226

##### Parameters

###### value

`number`

##### Returns

`void`

#### Inherited from

[`Container`](Container.md).[`alpha`](Container.md#alpha)

***

### angle

#### Get Signature

> **get** **angle**(): `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1008

The angle of the object in degrees.

> [!NOTE] 'rotation' and 'angle' have the same effect on a display object;
> rotation is in radians, angle is in degrees.

##### Example

```ts
// Basic angle rotation
sprite.angle = 45; // 45 degrees

// Rotate around center
sprite.pivot.set(sprite.width / 2, sprite.height / 2);
sprite.angle = 180; // Half rotation

// Rotate around center with origin
sprite.origin.set(sprite.width / 2, sprite.height / 2);
sprite.angle = 180; // Half rotation

// Reset rotation
sprite.angle = 0;
```

##### Returns

`number`

#### Set Signature

> **set** **angle**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1009

##### Parameters

###### value

`number`

##### Returns

`void`

#### Inherited from

[`Container`](Container.md).[`angle`](Container.md#angle)

***

### blendMode

#### Get Signature

> **get** **blendMode**(): [`BLEND_MODES`](../type-aliases/BLEND_MODES.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1289

The blend mode to be applied to the sprite. Controls how pixels are blended when rendering.

Setting to 'normal' will reset to default blending.
> [!NOTE] More blend modes are available after importing the `pixi.js/advanced-blend-modes` sub-export.

##### Example

```ts
// Basic blend modes
sprite.blendMode = 'add';        // Additive blending
sprite.blendMode = 'multiply';   // Multiply colors
sprite.blendMode = 'screen';     // Screen blend

// Reset blend mode
sprite.blendMode = 'normal';     // Normal blending
```

##### Default

```ts
'normal'
```

##### See

 - [Container#alpha](Container.md#alpha) For transparency
 - [Container#tint](Container.md#tint) For color adjustments

##### Returns

[`BLEND_MODES`](../type-aliases/BLEND_MODES.md)

#### Set Signature

> **set** **blendMode**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1269

##### Parameters

###### value

[`BLEND_MODES`](../type-aliases/BLEND_MODES.md)

##### Returns

`void`

#### Inherited from

[`Container`](Container.md).[`blendMode`](Container.md#blendmode)

***

### filters

#### Get Signature

> **get** **filters**(): readonly [`Filter`](Filter.md)[]

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/effectsMixin.d.ts:277

Sets the filters for the displayObject.
Filters are visual effects that can be applied to any display object and its children.

> [!IMPORTANT] This is a WebGL/WebGPU only feature and will be ignored by the canvas renderer.

##### Example

```ts
new Container({
    filters: [new BlurFilter(2), new ColorMatrixFilter()],
});
```

##### See

[Filter](Filter.md) For filter base class

##### Returns

readonly [`Filter`](Filter.md)[]

#### Set Signature

> **set** **filters**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/effectsMixin.d.ts:276

Sets the filters for the displayObject.
Filters are visual effects that can be applied to any display object and its children.

> [!IMPORTANT] This is a WebGL/WebGPU only feature and will be ignored by the canvas renderer.

##### Example

```ts
// Add a single filter
sprite.filters = new BlurFilter(2);

// Apply multiple filters
container.filters = [
    new BlurFilter(2),
    new ColorMatrixFilter(),
];

// Remove filters
sprite.filters = null;
```

##### See

[Filter](Filter.md) For filter base class

##### Parameters

###### value

[`Filter`](Filter.md) \| [`Filter`](Filter.md)[] \| `null` \| `undefined`

##### Returns

`void`

#### Inherited from

[`Container`](Container.md).[`filters`](Container.md#filters)

***

### height

#### Get Signature

> **get** **height**(): `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1117

The height of the Container,
> [!NOTE] Changing the height will adjust the scale.y property of the container while maintaining its aspect ratio.
> [!NOTE] If you want to set both width and height at the same time, use [Container#setSize](Container.md#setsize)
as it is more optimized by not recalculating the local bounds twice.

##### Example

```ts
// Basic height setting
container.height = 200;
// Optimized height setting
container.setSize(100, 200);
```

##### Returns

`number`

#### Set Signature

> **set** **height**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1118

##### Parameters

###### value

`number`

##### Returns

`void`

#### Inherited from

[`Container`](Container.md).[`height`](Container.md#height)

***

### isRenderable

#### Get Signature

> **get** **isRenderable**(): `boolean`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1329

Whether or not the object should be rendered.

##### Advanced

##### Returns

`boolean`

#### Inherited from

[`Container`](Container.md).[`isRenderable`](Container.md#isrenderable)

***

### isRenderGroup

#### Get Signature

> **get** **isRenderGroup**(): `boolean`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:894

Returns true if this container is a render group.
This means that it will be rendered as a separate pass, with its own set of instructions

##### Advanced

##### Returns

`boolean`

#### Set Signature

> **set** **isRenderGroup**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:888

##### Parameters

###### value

`boolean`

##### Returns

`void`

#### Inherited from

[`Container`](Container.md).[`isRenderGroup`](Container.md#isrendergroup)

***

### origin

#### Get Signature

> **get** **origin**(): [`ObservablePoint`](ObservablePoint.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1087

**`Experimental`**

The origin point around which the container rotates and scales without affecting its position.
Unlike pivot, changing the origin will not move the container's position.

##### Example

```ts
// Rotate around center point
container.origin.set(container.width / 2, container.height / 2);
container.rotation = Math.PI; // Rotates around center

// Reset origin
container.origin.set(0, 0);
```

##### Returns

[`ObservablePoint`](ObservablePoint.md)

#### Set Signature

> **set** **origin**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1088

##### Parameters

###### value

`number` \| [`PointData`](../interfaces/PointData.md)

##### Returns

`void`

#### Inherited from

[`Container`](Container.md).[`origin`](Container.md#origin)

***

### pivot

#### Get Signature

> **get** **pivot**(): [`ObservablePoint`](ObservablePoint.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1023

The center of rotation, scaling, and skewing for this display object in its local space.
The `position` is the projection of `pivot` in the parent's local space.

By default, the pivot is the origin (0, 0).

##### Example

```ts
// Rotate around center
container.pivot.set(container.width / 2, container.height / 2);
container.rotation = Math.PI; // Rotates around center
```

##### Since

4.0.0

##### Returns

[`ObservablePoint`](ObservablePoint.md)

#### Set Signature

> **set** **pivot**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1024

##### Parameters

###### value

`number` \| [`PointData`](../interfaces/PointData.md)

##### Returns

`void`

#### Inherited from

[`Container`](Container.md).[`pivot`](Container.md#pivot)

***

### position

#### Get Signature

> **get** **position**(): [`ObservablePoint`](ObservablePoint.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:959

The coordinate of the object relative to the local coordinates of the parent.

##### Example

```ts
// Basic position setting
container.position.set(100, 200);
container.position.set(100); // Sets both x and y to 100
// Using point data
container.position = { x: 50, y: 75 };
```

##### Since

4.0.0

##### Returns

[`ObservablePoint`](ObservablePoint.md)

#### Set Signature

> **set** **position**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:960

##### Parameters

###### value

[`PointData`](../interfaces/PointData.md)

##### Returns

`void`

#### Inherited from

[`Container`](Container.md).[`position`](Container.md#position)

***

### renderable

#### Get Signature

> **get** **renderable**(): `boolean`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1323

Controls whether this object can be rendered. If false the object will not be drawn,
but the transform will still be updated. This is different from visible, which skips
transform updates.

##### Example

```ts
// Basic render control
sprite.renderable = false; // Skip rendering
sprite.renderable = true;  // Enable rendering
```

##### Default

```ts
true
```

##### See

 - [Container#visible](Container.md#visible) For skipping transform updates
 - [Container#alpha](Container.md#alpha) For transparency

##### Returns

`boolean`

#### Set Signature

> **set** **renderable**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1324

##### Parameters

###### value

`boolean`

##### Returns

`void`

#### Inherited from

[`Container`](Container.md).[`renderable`](Container.md#renderable)

***

### rotation

#### Get Signature

> **get** **rotation**(): `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:984

The rotation of the object in radians.

> [!NOTE] 'rotation' and 'angle' have the same effect on a display object;
> rotation is in radians, angle is in degrees.

##### Example

```ts
// Basic rotation
container.rotation = Math.PI / 4; // 45 degrees

// Convert from degrees
const degrees = 45;
container.rotation = degrees * Math.PI / 180;

// Rotate around center
container.pivot.set(container.width / 2, container.height / 2);
container.rotation = Math.PI; // 180 degrees

// Rotate around center with origin
container.origin.set(container.width / 2, container.height / 2);
container.rotation = Math.PI; // 180 degrees
```

##### Returns

`number`

#### Set Signature

> **set** **rotation**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:985

##### Parameters

###### value

`number`

##### Returns

`void`

#### Inherited from

[`Container`](Container.md).[`rotation`](Container.md#rotation)

***

### scale

#### Get Signature

> **get** **scale**(): [`ObservablePoint`](ObservablePoint.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1071

The scale factors of this object along the local coordinate axes.

The default scale is (1, 1).

##### Example

```ts
// Basic scaling
container.scale.set(2, 2); // Scales to double size
container.scale.set(2); // Scales uniformly to double size
container.scale = 2; // Scales uniformly to double size
// Scale to a specific width and height
container.setSize(200, 100); // Sets width to 200 and height to 100
```

##### Since

4.0.0

##### Returns

[`ObservablePoint`](ObservablePoint.md)

#### Set Signature

> **set** **scale**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1072

##### Parameters

###### value

`string` \| `number` \| [`PointData`](../interfaces/PointData.md)

##### Returns

`void`

#### Inherited from

[`Container`](Container.md).[`scale`](Container.md#scale)

***

### skew

#### Get Signature

> **get** **skew**(): [`ObservablePoint`](ObservablePoint.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1054

The skew factor for the object in radians. Skewing is a transformation that distorts
the object by rotating it differently at each point, creating a non-uniform shape.

##### Example

```ts
// Basic skewing
container.skew.set(0.5, 0); // Skew horizontally
container.skew.set(0, 0.5); // Skew vertically

// Skew with point data
container.skew = { x: 0.3, y: 0.3 }; // Diagonal skew

// Reset skew
container.skew.set(0, 0);

// Animate skew
app.ticker.add(() => {
    // Create wave effect
    container.skew.x = Math.sin(Date.now() / 1000) * 0.3;
});

// Combine with rotation
container.rotation = Math.PI / 4; // 45 degrees
container.skew.set(0.2, 0.2); // Skew the rotated object
```

##### Since

4.0.0

##### Default

```ts
{x: 0, y: 0}
```

##### Returns

[`ObservablePoint`](ObservablePoint.md)

#### Set Signature

> **set** **skew**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1055

##### Parameters

###### value

[`PointData`](../interfaces/PointData.md)

##### Returns

`void`

#### Inherited from

[`Container`](Container.md).[`skew`](Container.md#skew)

***

### tint

#### Get Signature

> **get** **tint**(): `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1268

The tint applied to the sprite.

This can be any valid [ColorSource](../type-aliases/ColorSource.md).

##### Example

```ts
// Basic color tinting
container.tint = 0xff0000; // Red tint
container.tint = 'red';    // Same as above
container.tint = '#00ff00'; // Green
container.tint = 'rgb(0,0,255)'; // Blue

// Remove tint
container.tint = 0xffffff; // White = no tint
container.tint = null;     // Also removes tint
```

##### Default

```ts
0xFFFFFF
```

##### See

 - [Container#alpha](Container.md#alpha) For transparency
 - [Container#visible](Container.md#visible) For visibility control

##### Returns

`number`

#### Set Signature

> **set** **tint**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1247

##### Parameters

###### value

[`ColorSource`](../type-aliases/ColorSource.md)

##### Returns

`void`

#### Inherited from

[`Container`](Container.md).[`tint`](Container.md#tint)

***

### visible

#### Get Signature

> **get** **visible**(): `boolean`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1303

The visibility of the object. If false the object will not be drawn,
and the transform will not be updated.

##### Example

```ts
// Basic visibility toggle
sprite.visible = false; // Hide sprite
sprite.visible = true;  // Show sprite
```

##### Default

```ts
true
```

##### See

 - [Container#renderable](Container.md#renderable) For render-only control
 - [Container#alpha](Container.md#alpha) For transparency

##### Returns

`boolean`

#### Set Signature

> **set** **visible**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1304

##### Parameters

###### value

`boolean`

##### Returns

`void`

#### Inherited from

[`Container`](Container.md).[`visible`](Container.md#visible)

***

### width

#### Get Signature

> **get** **width**(): `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1102

The width of the Container, setting this will actually modify the scale to achieve the value set.
> [!NOTE] Changing the width will adjust the scale.x property of the container while maintaining its aspect ratio.
> [!NOTE] If you want to set both width and height at the same time, use [Container#setSize](Container.md#setsize)
as it is more optimized by not recalculating the local bounds twice.

##### Example

```ts
// Basic width setting
container.width = 100;
// Optimized width setting
container.setSize(100, 100);
```

##### Returns

`number`

#### Set Signature

> **set** **width**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1103

##### Parameters

###### value

`number`

##### Returns

`void`

#### Inherited from

[`Container`](Container.md).[`width`](Container.md#width)

***

### worldTransform

#### Get Signature

> **get** **worldTransform**(): [`Matrix`](Matrix.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:922

Current transform of the object based on world (parent) factors.

This matrix represents the absolute transformation in the scene graph.

##### Example

```ts
// Get world position
const worldPos = container.worldTransform;
console.log(`World position: (${worldPos.tx}, ${worldPos.ty})`);
```

##### See

[Container#localTransform](Container.md#localtransform) For local space transform

##### Returns

[`Matrix`](Matrix.md)

#### Inherited from

[`Container`](Container.md).[`worldTransform`](Container.md#worldtransform)

***

### x

#### Get Signature

> **get** **x**(): `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:933

The position of the container on the x axis relative to the local coordinates of the parent.

An alias to position.x

##### Example

```ts
// Basic position
container.x = 100;
```

##### Returns

`number`

#### Set Signature

> **set** **x**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:934

##### Parameters

###### value

`number`

##### Returns

`void`

#### Inherited from

[`Container`](Container.md).[`x`](Container.md#x)

***

### y

#### Get Signature

> **get** **y**(): `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:945

The position of the container on the y axis relative to the local coordinates of the parent.

An alias to position.y

##### Example

```ts
// Basic position
container.y = 200;
```

##### Returns

`number`

#### Set Signature

> **set** **y**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:946

##### Parameters

###### value

`number`

##### Returns

`void`

#### Inherited from

[`Container`](Container.md).[`y`](Container.md#y)

## Methods

### \_getGlobalBoundsRecursive()

> **\_getGlobalBoundsRecursive**(`factorRenderLayers`, `bounds`, `_currentLayer`): `void`

Defined in: node\_modules/pixi.js/lib/scene/layers/RenderLayer.d.ts:397

**`Internal`**

Recursively calculates the global bounds of this RenderLayer and its children.

#### Parameters

##### factorRenderLayers

`boolean`

##### bounds

[`Bounds`](Bounds.md)

##### \_currentLayer

`RenderLayer`

#### Returns

`void`

#### Overrides

[`Container`](Container.md).[`_getGlobalBoundsRecursive`](Container.md#_getglobalboundsrecursive)

***

### addEventListener()

#### Call Signature

> **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:1072

Unlike `on` or `addListener` which are methods from EventEmitter, `addEventListener`
seeks to be compatible with the DOM's `addEventListener` with support for options.

##### Type Parameters

###### K

`K` *extends* keyof FederatedEventMap \| keyof GlobalFederatedEventMap

##### Parameters

###### type

`K`

The type of event to listen to.

###### listener

(`e`) => `any`

The listener callback or object.

###### options?

[`AddListenerOptions`](../type-aliases/AddListenerOptions.md)

Listener options, used for capture phase.

##### Returns

`void`

##### Example

```ts
// Tell the user whether they did a single, double, triple, or nth click.
button.addEventListener('click', {
    handleEvent(e): {
        let prefix;

        switch (e.detail) {
            case 1: prefix = 'single'; break;
            case 2: prefix = 'double'; break;
            case 3: prefix = 'triple'; break;
            default: prefix = e.detail + 'th'; break;
        }

        console.log('That was a ' + prefix + 'click');
    }
});

// But skip the first click!
button.parent.addEventListener('click', function blockClickOnce(e) {
    e.stopImmediatePropagation();
    button.parent.removeEventListener('click', blockClickOnce, true);
}, {
    capture: true,
});
```

##### Inherited from

[`Container`](Container.md).[`addEventListener`](Container.md#addeventlistener)

#### Call Signature

> **addEventListener**(`type`, `listener`, `options?`): `void`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:1073

##### Parameters

###### type

`string`

###### listener

`EventListenerOrEventListenerObject`

###### options?

[`AddListenerOptions`](../type-aliases/AddListenerOptions.md)

##### Returns

`void`

##### Inherited from

[`Container`](Container.md).[`addEventListener`](Container.md#addeventlistener)

***

### addListener()

> **addListener**\<`T`\>(`event`, `fn`, `context?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:45

#### Type Parameters

##### T

`T` *extends* keyof ContainerEvents\<ContainerChild\> \| keyof AnyEvent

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

`Container.addListener`

***

### attach()

> **attach**\<`U`\>(...`children`): `U`\[`0`\]

Defined in: node\_modules/pixi.js/lib/scene/layers/RenderLayer.d.ts:283

Adds one or more Containers to this render layer. The Containers will be rendered as part of this layer
while maintaining their original parent in the scene graph.

If the Container already belongs to a layer, it will be removed from the old layer before being added to this one.

#### Type Parameters

##### U

`U` *extends* [`Container`](Container.md)\<[`ContainerChild`](../type-aliases/ContainerChild.md)\>[]

#### Parameters

##### children

...`U`

The Container(s) to add to this layer. Can be any Container or array of Containers.

#### Returns

`U`\[`0`\]

The first child that was added, for method chaining

#### Example

```ts
const layer = new RenderLayer();
const container = new Container();
const sprite1 = new Sprite(texture1);
const sprite2 = new Sprite(texture2);

// Add sprites to scene graph for transforms
container.addChild(sprite1, sprite2);

// Add sprites to layer for render order control
layer.attach(sprite1, sprite2);

// Add single sprite with type checking
const typedSprite = layer.attach<Sprite>(new Sprite(texture3));
typedSprite.tint = 'red';

// Automatically removes from previous layer if needed
const otherLayer = new RenderLayer();
otherLayer.attach(sprite1); // Removes from previous layer
```

#### See

 - [RenderLayer#detach](#detach) For removing objects from the layer
 - [RenderLayer#detachAll](#detachall) For removing all objects from the layer
 - [Container#addChild](Container.md#addchild) For adding to scene graph hierarchy

***

### collectRenderables()

> **collectRenderables**(`instructionSet`, `renderer`, `_currentLayer`): `void`

Defined in: node\_modules/pixi.js/lib/scene/layers/RenderLayer.d.ts:355

**`Internal`**

Collects renderables for this layer and its children.
This method is called by the renderer to gather all objects that should be rendered in this layer.

#### Parameters

##### instructionSet

[`InstructionSet`](InstructionSet.md)

The set of instructions to collect renderables into.

##### renderer

[`Renderer`](../type-aliases/Renderer.md)

The renderer that is collecting renderables.

##### \_currentLayer

`RenderLayer`

The current render layer being processed.

#### Returns

`void`

#### Overrides

[`Container`](Container.md).[`collectRenderables`](Container.md#collectrenderables)

***

### collectRenderablesSimple()

> **collectRenderablesSimple**(`instructionSet`, `renderer`, `currentLayer`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/collectRenderablesMixin.d.ts:30

**`Internal`**

Collects renderables using a simple method, suitable for containers marked as simple.
This method iterates over the container's children and adds their renderables to the instruction set.

#### Parameters

##### instructionSet

[`InstructionSet`](InstructionSet.md)

The set of instructions to which the renderables will be added.

##### renderer

[`Renderer`](../type-aliases/Renderer.md)

The renderer responsible for rendering the scene.

##### currentLayer

`RenderLayer`

The current render layer being processed.

#### Returns

`void`

#### Inherited from

[`Container`](Container.md).[`collectRenderablesSimple`](Container.md#collectrenderablessimple)

***

### collectRenderablesWithEffects()

> **collectRenderablesWithEffects**(`instructionSet`, `renderer`, `currentLayer`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/collectRenderablesMixin.d.ts:39

**`Internal`**

Collects renderables using an advanced method, suitable for containers with complex processing needs.
This method handles additional effects and transformations that may be applied to the renderables.

#### Parameters

##### instructionSet

[`InstructionSet`](InstructionSet.md)

The set of instructions to which the renderables will be added.

##### renderer

[`Renderer`](../type-aliases/Renderer.md)

The renderer responsible for rendering the scene.

##### currentLayer

`RenderLayer`

The current render layer being processed.

#### Returns

`void`

#### Inherited from

[`Container`](Container.md).[`collectRenderablesWithEffects`](Container.md#collectrenderableswitheffects)

***

### destroy()

> **destroy**(`options?`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1343

Removes all internal references and listeners as well as removes children from the display list.
Do not use a Container after calling `destroy`.

#### Parameters

##### options?

[`DestroyOptions`](../type-aliases/DestroyOptions.md)

Options parameter. A boolean will act as if all options
 have been set to that value

#### Returns

`void`

#### Example

```ts
container.destroy();
container.destroy(true);
container.destroy({ children: true });
container.destroy({ children: true, texture: true, textureSource: true });
```

#### Inherited from

[`Container`](Container.md).[`destroy`](Container.md#destroy)

***

### detach()

> **detach**\<`U`\>(...`children`): `U`\[`0`\]

Defined in: node\_modules/pixi.js/lib/scene/layers/RenderLayer.d.ts:317

Removes one or more Containers from this render layer. The Containers will maintain their
original parent in the scene graph but will no longer be rendered as part of this layer.

#### Type Parameters

##### U

`U` *extends* [`Container`](Container.md)\<[`ContainerChild`](../type-aliases/ContainerChild.md)\>[]

#### Parameters

##### children

...`U`

The Container(s) to remove from this layer

#### Returns

`U`\[`0`\]

The first child that was removed, for method chaining

#### Example

```ts
const layer = new RenderLayer();
const container = new Container();
const sprite1 = new Sprite(texture1);
const sprite2 = new Sprite(texture2);

// Add sprites to scene graph and layer
container.addChild(sprite1, sprite2);
layer.attach(sprite1, sprite2);

// Remove single sprite from layer
layer.detach(sprite1);
// sprite1 is still child of container but not rendered in layer

// Remove multiple sprites at once
const otherLayer = new RenderLayer();
otherLayer.attach(sprite3, sprite4);
otherLayer.detach(sprite3, sprite4);

// Type-safe detachment
const typedSprite = layer.detach<Sprite>(spriteInLayer);
typedSprite.texture = newTexture; // TypeScript knows this is a Sprite
```

#### See

 - [RenderLayer#attach](#attach) For adding objects to the layer
 - [RenderLayer#detachAll](#detachall) For removing all objects from the layer
 - [Container#removeChild](Container.md#removechild) For removing from scene graph hierarchy

***

### detachAll()

> **detachAll**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/layers/RenderLayer.d.ts:346

Removes all objects from this render layer. Objects will maintain their
original parent in the scene graph but will no longer be rendered as part of this layer.

#### Returns

`void`

The RenderLayer instance for method chaining

#### Example

```ts
const layer = new RenderLayer();
const container = new Container();

// Add multiple sprites to scene graph and layer
const sprites = [
    new Sprite(texture1),
    new Sprite(texture2),
    new Sprite(texture3)
];

container.addChild(...sprites);  // Add to scene graph
layer.attach(...sprites);       // Add to render layer

// Later, remove all sprites from layer at once
layer.detachAll();
console.log(layer.renderLayerChildren.length); // 0
console.log(container.children.length);        // 3 (still in scene graph)
```

#### See

 - [RenderLayer#attach](#attach) For adding objects to the layer
 - [RenderLayer#detach](#detach) For removing individual objects
 - [Container#removeChildren](Container.md#removechildren) For removing from scene graph

***

### disableRenderGroup()

> **disableRenderGroup**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:906

This will disable the render group for this container.

#### Returns

`void`

#### Advanced

#### Inherited from

[`Container`](Container.md).[`disableRenderGroup`](Container.md#disablerendergroup)

***

### dispatchEvent()

> **dispatchEvent**(`e`): `boolean`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:1094

Dispatch the event on this [Container](Container.md) using the event's [EventBoundary](EventBoundary.md).

The target of the event is set to `this` and the `defaultPrevented` flag is cleared before dispatch.

#### Parameters

##### e

[`FederatedEvent`](FederatedEvent.md)

The event to dispatch.

#### Returns

`boolean`

Whether the [preventDefault](FederatedEvent.md#preventdefault)() method was not invoked.

#### Example

```ts
// Reuse a click event!
button.dispatchEvent(clickEvent);
```

#### Inherited from

[`Container`](Container.md).[`dispatchEvent`](Container.md#dispatchevent)

***

### emit()

> **emit**\<`T`\>(`event`, ...`args`): `boolean`

Defined in: node\_modules/eventemitter3/index.d.ts:32

Calls each of the listeners registered for a given event.

#### Type Parameters

##### T

`T` *extends* keyof ContainerEvents\<ContainerChild\> \| keyof AnyEvent

#### Parameters

##### event

`T`

##### args

...[`ArgumentMap`](../namespaces/EventEmitter/type-aliases/ArgumentMap.md)\<[`ContainerEvents`](../interfaces/ContainerEvents.md)\<[`ContainerChild`](../type-aliases/ContainerChild.md)\> & `AnyEvent`\>\[`Extract`\<`T`, keyof ContainerEvents\<ContainerChild\> \| keyof AnyEvent\>\]

#### Returns

`boolean`

#### Inherited from

`Container.emit`

***

### enableRenderGroup()

> **enableRenderGroup**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:901

Calling this enables a render group for this container.
This means it will be rendered as a separate set of instructions.
The transform of the container will also be handled on the GPU rather than the CPU.

#### Returns

`void`

#### Advanced

#### Inherited from

[`Container`](Container.md).[`enableRenderGroup`](Container.md#enablerendergroup)

***

### eventNames()

> **eventNames**(): (keyof ContainerEvents\<ContainerChild\> \| keyof AnyEvent)[]

Defined in: node\_modules/eventemitter3/index.d.ts:15

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

(keyof ContainerEvents\<ContainerChild\> \| keyof AnyEvent)[]

#### Inherited from

`Container.eventNames`

***

### getBounds()

> **getBounds**(`skipUpdate?`, `bounds?`): [`Bounds`](Bounds.md)

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/measureMixin.d.ts:88

Calculates and returns the (world) bounds of the display object as a Rectangle.
Takes into account transforms and child bounds.

#### Parameters

##### skipUpdate?

`boolean`

Setting to `true` will stop the transforms of the scene graph from
 being updated. This means the calculation returned MAY be out of date BUT will give you a
 nice performance boost.

##### bounds?

[`Bounds`](Bounds.md)

Optional bounds to store the result of the bounds calculation

#### Returns

[`Bounds`](Bounds.md)

The minimum axis-aligned rectangle in world space that fits around this object

#### Example

```ts
// Basic bounds calculation
const bounds = sprite.getBounds();
console.log(`World bounds: ${bounds.x}, ${bounds.y}, ${bounds.width}, ${bounds.height}`);

// Reuse bounds object for performance
const recycleBounds = new Bounds();
sprite.getBounds(false, recycleBounds);

// Skip update for performance
const fastBounds = sprite.getBounds(true);
```

#### Remarks

- Includes transform calculations
- Updates scene graph by default
- Can reuse bounds objects
- Common in hit testing

#### See

 - [Container#getLocalBounds](../interfaces/MeasureMixin.md#getlocalbounds) For untransformed bounds
 - [Bounds](Bounds.md) For bounds properties

#### Inherited from

[`Container`](Container.md).[`getBounds`](Container.md#getbounds)

***

### getChildByLabel()

> **getChildByLabel**(`label`, `deep?`): [`Container`](Container.md)\<[`ContainerChild`](../type-aliases/ContainerChild.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/findMixin.d.ts:53

Returns the first child in the container with the specified label.
Recursive searches are done in a pre-order traversal.

#### Parameters

##### label

`string` \| `RegExp`

Instance label to search for

##### deep?

`boolean`

Whether to search recursively through children

#### Returns

[`Container`](Container.md)\<[`ContainerChild`](../type-aliases/ContainerChild.md)\> \| `null`

The first child with the specified label, or null if none found

#### Example

```ts
// Basic label search
const child = container.getChildByLabel('player');

// Search with regular expression
const enemy = container.getChildByLabel(/enemy-\d+/);

// Deep search through children
const deepChild = container.getChildByLabel('powerup', true);
```

#### See

 - [Container#getChildrenByLabel](Container.md#getchildrenbylabel) For finding all matches
 - [Container#label](DOMContainer.md#label) For setting labels

#### Inherited from

[`Container`](Container.md).[`getChildByLabel`](Container.md#getchildbylabel)

***

### ~~getChildByName()~~

> **getChildByName**(`label`, `deep?`): [`Container`](Container.md)\<[`ContainerChild`](../type-aliases/ContainerChild.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/findMixin.d.ts:32

#### Parameters

##### label

`string` \| `RegExp`

Instance name.

##### deep?

`boolean`

Whether to search recursively

#### Returns

[`Container`](Container.md)\<[`ContainerChild`](../type-aliases/ContainerChild.md)\> \| `null`

The child with the specified name.

#### Deprecated

since 8.0.0

#### See

Container#getChildByLabel

#### Inherited from

[`Container`](Container.md).[`getChildByName`](Container.md#getchildbyname)

***

### getChildrenByLabel()

> **getChildrenByLabel**(`label`, `deep?`, `out?`): [`Container`](Container.md)\<[`ContainerChild`](../type-aliases/ContainerChild.md)\>[]

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/findMixin.d.ts:74

Returns all children in the container with the specified label.
Recursive searches are done in a pre-order traversal.

#### Parameters

##### label

`string` \| `RegExp`

Instance label to search for

##### deep?

`boolean`

Whether to search recursively through children

##### out?

[`Container`](Container.md)\<[`ContainerChild`](../type-aliases/ContainerChild.md)\>[]

Optional array to store matching children in

#### Returns

[`Container`](Container.md)\<[`ContainerChild`](../type-aliases/ContainerChild.md)\>[]

An array of children with the specified label

#### Example

```ts
// Basic label search
const enemies = container.getChildrenByLabel('enemy');
// Search with regular expression
const powerups = container.getChildrenByLabel(/powerup-\d+/);
// Deep search with collection
const buttons = [];
container.getChildrenByLabel('button', true, buttons);
```

#### See

 - [Container#getChildByLabel](Container.md#getchildbylabel) For finding first match
 - [Container#label](DOMContainer.md#label) For setting labels

#### Inherited from

[`Container`](Container.md).[`getChildrenByLabel`](Container.md#getchildrenbylabel)

***

### getFastGlobalBounds()

> **getFastGlobalBounds**(`factorRenderLayers?`, `bounds?`): [`Bounds`](Bounds.md)

Defined in: node\_modules/pixi.js/lib/scene/layers/RenderLayer.d.ts:402

Computes an approximate global bounding box for the container and its children.
This method is optimized for speed by using axis-aligned bounding boxes (AABBs),
and uses the last render results from when it updated the transforms. This function does not update them.
which may result in slightly larger bounds but never smaller than the actual bounds.

for accurate (but less performant) results use `container.getGlobalBounds`

#### Parameters

##### factorRenderLayers?

`boolean`

A flag indicating whether to consider render layers in the calculation.

##### bounds?

[`Bounds`](Bounds.md)

The output bounds object to store the result. If not provided, a new one is created.

#### Returns

[`Bounds`](Bounds.md)

The computed bounds.

#### Advanced

#### Overrides

[`Container`](Container.md).[`getFastGlobalBounds`](Container.md#getfastglobalbounds)

***

### getGlobalAlpha()

> **getGlobalAlpha**(`skipUpdate?`): `number`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/getGlobalMixin.d.ts:35

Returns the global (compound) alpha of the container within the scene.

#### Parameters

##### skipUpdate?

`boolean`

Performance optimization flag:
  - If false (default): Recalculates the entire alpha chain through parents for accuracy
  - If true: Uses cached worldAlpha from the last render pass for better performance

#### Returns

`number`

The resulting alpha value (between 0 and 1)

#### Example

```ts
// Accurate but slower - recalculates entire alpha chain
const preciseAlpha = container.getGlobalAlpha();

// Faster but may be outdated - uses cached alpha
const cachedAlpha = container.getGlobalAlpha(true);
```

#### Inherited from

[`Container`](Container.md).[`getGlobalAlpha`](Container.md#getglobalalpha)

***

### getGlobalPosition()

> **getGlobalPosition**(`point?`, `skipUpdate?`): [`Point`](Point.md)

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/toLocalGlobalMixin.d.ts:36

Returns the global position of the container, taking into account the container hierarchy.

#### Parameters

##### point?

[`Point`](Point.md)

The optional point to write the global value to

##### skipUpdate?

`boolean`

Should we skip the update transform

#### Returns

[`Point`](Point.md)

The updated point

#### Example

```ts
// Basic position check
const globalPos = sprite.getGlobalPosition();
console.log(`Global: (${globalPos.x}, ${globalPos.y})`);

// Reuse point object
const point = new Point();
sprite.getGlobalPosition(point);

// Skip transform update for performance
const fastPos = container.getGlobalPosition(undefined, true);
```

#### See

 - [Container#toGlobal](../interfaces/ToLocalGlobalMixin.md#toglobal) For converting specific points
 - [Container#toLocal](../interfaces/ToLocalGlobalMixin.md#tolocal) For converting to local space

#### Inherited from

[`Container`](Container.md).[`getGlobalPosition`](Container.md#getglobalposition)

***

### getGlobalTint()

> **getGlobalTint**(`skipUpdate?`): `number`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/getGlobalMixin.d.ts:72

Returns the global (compound) tint color of the container within the scene.

#### Parameters

##### skipUpdate?

`boolean`

Performance optimization flag:
  - If false (default): Recalculates the entire tint chain through parents for accuracy
  - If true: Uses cached worldColor from the last render pass for better performance

#### Returns

`number`

The resulting tint color as a 24-bit RGB number (0xRRGGBB)

#### Example

```ts
// Accurate but slower - recalculates entire tint chain
const preciseTint = container.getGlobalTint();

// Faster but may be outdated - uses cached tint
const cachedTint = container.getGlobalTint(true);
```

#### Inherited from

[`Container`](Container.md).[`getGlobalTint`](Container.md#getglobaltint)

***

### getGlobalTransform()

> **getGlobalTransform**(`matrix?`, `skipUpdate?`): [`Matrix`](Matrix.md)

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/getGlobalMixin.d.ts:56

Returns the global transform matrix of the container within the scene.

#### Parameters

##### matrix?

[`Matrix`](Matrix.md)

Optional matrix to store the result. If not provided, a new Matrix will be created.

##### skipUpdate?

`boolean`

Performance optimization flag:
  - If false (default): Recalculates the entire transform chain for accuracy
  - If true: Uses cached worldTransform from the last render pass for better performance

#### Returns

[`Matrix`](Matrix.md)

The resulting transformation matrix (either the input matrix or a new one)

#### Example

```ts
// Accurate but slower - recalculates entire transform chain
const preciseTransform = container.getGlobalTransform();

// Faster but may be outdated - uses cached transform
const cachedTransform = container.getGlobalTransform(undefined, true);

// Reuse existing matrix
const existingMatrix = new Matrix();
container.getGlobalTransform(existingMatrix);
```

#### Inherited from

[`Container`](Container.md).[`getGlobalTransform`](Container.md#getglobaltransform)

***

### getLocalBounds()

> **getLocalBounds**(): [`Bounds`](Bounds.md)

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/measureMixin.d.ts:58

Retrieves the local bounds of the container as a Bounds object.
Uses cached values when possible for better performance.

#### Returns

[`Bounds`](Bounds.md)

The bounding area

#### Example

```ts
// Basic bounds check
const bounds = container.getLocalBounds();
console.log(`Width: ${bounds.width}, Height: ${bounds.height}`);
// subsequent calls will reuse the cached bounds
const cachedBounds = container.getLocalBounds();
console.log(bounds === cachedBounds); // true
```

#### See

 - [Container#getBounds](../interfaces/MeasureMixin.md#getbounds) For world space bounds
 - [Bounds](Bounds.md) For bounds properties

#### Inherited from

[`Container`](Container.md).[`getLocalBounds`](Container.md#getlocalbounds)

***

### getSize()

> **getSize**(`out?`): [`Size`](../interfaces/Size.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1136

Retrieves the size of the container as a [Size][Size](../interfaces/Size.md) object.

This is faster than get the width and height separately.

#### Parameters

##### out?

[`Size`](../interfaces/Size.md)

Optional object to store the size in.

#### Returns

[`Size`](../interfaces/Size.md)

The size of the container.

#### Example

```ts
// Basic size retrieval
const size = container.getSize();
console.log(`Size: ${size.width}x${size.height}`);

// Reuse existing size object
const reuseSize = { width: 0, height: 0 };
container.getSize(reuseSize);
```

#### Inherited from

[`Container`](Container.md).[`getSize`](Container.md#getsize)

***

### listenerCount()

> **listenerCount**(`event`): `number`

Defined in: node\_modules/eventemitter3/index.d.ts:27

Return the number of listeners listening to a given event.

#### Parameters

##### event

keyof ContainerEvents\<ContainerChild\> \| keyof AnyEvent

#### Returns

`number`

#### Inherited from

`Container.listenerCount`

***

### listeners()

> **listeners**\<`T`\>(`event`): (...`args`) => `void`[]

Defined in: node\_modules/eventemitter3/index.d.ts:20

Return the listeners registered for a given event.

#### Type Parameters

##### T

`T` *extends* keyof ContainerEvents\<ContainerChild\> \| keyof AnyEvent

#### Parameters

##### event

`T`

#### Returns

(...`args`) => `void`[]

#### Inherited from

`Container.listeners`

***

### off()

> **off**\<`T`\>(`event`, `fn?`, `context?`, `once?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:69

#### Type Parameters

##### T

`T` *extends* keyof ContainerEvents\<ContainerChild\> \| keyof AnyEvent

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

`Container.off`

***

### on()

> **on**\<`T`\>(`event`, `fn`, `context?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:40

Add a listener for a given event.

#### Type Parameters

##### T

`T` *extends* keyof ContainerEvents\<ContainerChild\> \| keyof AnyEvent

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

`Container.on`

***

### once()

> **once**\<`T`\>(`event`, `fn`, `context?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:54

Add a one-time listener for a given event.

#### Type Parameters

##### T

`T` *extends* keyof ContainerEvents\<ContainerChild\> \| keyof AnyEvent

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

`Container.once`

***

### removeAllListeners()

> **removeAllListeners**(`event?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:79

Remove all listeners, or those of the specified event.

#### Parameters

##### event?

keyof ContainerEvents\<ContainerChild\> \| keyof AnyEvent

#### Returns

`this`

#### Inherited from

`Container.removeAllListeners`

***

### removeEventListener()

#### Call Signature

> **removeEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:1082

Unlike `off` or `removeListener` which are methods from EventEmitter, `removeEventListener`
seeks to be compatible with the DOM's `removeEventListener` with support for options.

##### Type Parameters

###### K

`K` *extends* keyof FederatedEventMap \| keyof GlobalFederatedEventMap

##### Parameters

###### type

`K`

The type of event the listener is bound to.

###### listener

(`e`) => `any`

The listener callback or object.

###### options?

[`RemoveListenerOptions`](../type-aliases/RemoveListenerOptions.md)

The original listener options.
This is required to deregister a capture phase listener.

##### Returns

`void`

##### Inherited from

[`Container`](Container.md).[`removeEventListener`](Container.md#removeeventlistener)

#### Call Signature

> **removeEventListener**(`type`, `listener`, `options?`): `void`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:1083

##### Parameters

###### type

`string`

###### listener

`EventListenerOrEventListenerObject`

###### options?

[`RemoveListenerOptions`](../type-aliases/RemoveListenerOptions.md)

##### Returns

`void`

##### Inherited from

[`Container`](Container.md).[`removeEventListener`](Container.md#removeeventlistener)

***

### removeFromParent()

> **removeFromParent**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:203

Remove the Container from its parent Container. If the Container has no parent, do nothing.

#### Returns

`void`

#### Example

```ts
// Basic removal
sprite.removeFromParent();

// With validation
if (sprite.parent) {
    sprite.removeFromParent();
}
```

#### See

 - [Container#addChild](Container.md#addchild) For adding to a new parent
 - [Container#removeChild](Container.md#removechild) For parent removing children

#### Inherited from

[`Container`](Container.md).[`removeFromParent`](Container.md#removefromparent)

***

### removeListener()

> **removeListener**\<`T`\>(`event`, `fn?`, `context?`, `once?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:63

Remove the listeners of a given event.

#### Type Parameters

##### T

`T` *extends* keyof ContainerEvents\<ContainerChild\> \| keyof AnyEvent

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

`Container.removeListener`

***

### replaceChild()

> **replaceChild**\<`U`, `T`\>(`oldChild`, `newChild`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:249

Replace a child in the container with a new child. Copying the local transform from the old child to the new one.

#### Type Parameters

##### U

`U` *extends* [`ContainerChild`](../type-aliases/ContainerChild.md)

##### T

`T` *extends* [`ContainerChild`](../type-aliases/ContainerChild.md)

#### Parameters

##### oldChild

`U`

The child to replace.

##### newChild

`T`

The new child to add.

#### Returns

`void`

#### Inherited from

[`Container`](Container.md).[`replaceChild`](Container.md#replacechild)

***

### setFromMatrix()

> **setFromMatrix**(`matrix`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1223

Updates the local transform properties by decomposing the given matrix.
Extracts position, scale, rotation, and skew from a transformation matrix.

#### Parameters

##### matrix

[`Matrix`](Matrix.md)

The matrix to use for updating the transform

#### Returns

`void`

#### Example

```ts
// Basic matrix transform
const matrix = new Matrix()
    .translate(100, 100)
    .rotate(Math.PI / 4)
    .scale(2, 2);

container.setFromMatrix(matrix);

// Copy transform from another container
const source = new Container();
source.position.set(100, 100);
source.rotation = Math.PI / 2;

target.setFromMatrix(source.localTransform);

// Reset transform
container.setFromMatrix(Matrix.IDENTITY);
```

#### See

 - [Container#updateTransform](Container.md#updatetransform) For property-based updates
 - [Matrix#decompose](Matrix.md#decompose) For matrix decomposition details

#### Inherited from

[`Container`](Container.md).[`setFromMatrix`](Container.md#setfrommatrix)

***

### setMask()

> **setMask**(`options`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/effectsMixin.d.ts:229

Used to set mask and control mask options on a display object.
Allows for more detailed control over masking behavior compared to the mask property.

#### Parameters

##### options

`Partial`\<[`MaskOptionsAndMask`](../interfaces/MaskOptionsAndMask.md)\>

Configuration options for the mask

#### Returns

`void`

#### Example

```ts
import { Graphics, Sprite } from 'pixi.js';

// Create a circular mask
const graphics = new Graphics()
    .beginFill(0xFF3300)
    .drawCircle(100, 100, 50)
    .endFill();

// Apply mask with options
sprite.setMask({
    mask: graphics,
    inverse: true, // Create a hole effect
});

// Use the alpha channel for masking (useful for sprites with transparency)
sprite.setMask({
    mask: maskSprite,
    channel: 'alpha',
});

// Clear existing mask
sprite.setMask({ mask: null });
```

#### See

 - [Container#mask](../interfaces/EffectsMixin.md#mask) For simple masking
 - [MaskOptionsAndMask](../interfaces/MaskOptionsAndMask.md) For full options API
 - [MaskOptions#channel](../interfaces/MaskOptions.md#channel) For channel selection

#### Inherited from

[`Container`](Container.md).[`setMask`](Container.md#setmask)

***

### setSize()

> **setSize**(`value`, `height?`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1151

Sets the size of the container to the specified width and height.
This is more efficient than setting width and height separately as it only recalculates bounds once.

#### Parameters

##### value

`number` \| [`Optional`](../type-aliases/Optional.md)\<[`Size`](../interfaces/Size.md), `"height"`\>

This can be either a number or a [Size][Size](../interfaces/Size.md) object.

##### height?

`number`

The height to set. Defaults to the value of `width` if not provided.

#### Returns

`void`

#### Example

```ts
// Basic size setting
container.setSize(100, 200);

// Set uniform size
container.setSize(100); // Sets both width and height to 100
```

#### Inherited from

[`Container`](Container.md).[`setSize`](Container.md#setsize)

***

### sortRenderLayerChildren()

> **sortRenderLayerChildren**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/layers/RenderLayer.d.ts:389

Sort the layer's children using the defined sort function. This method allows manual sorting
of layer children and is automatically called during rendering if sortableChildren is true.

#### Returns

`void`

The RenderLayer instance for method chaining

#### Example

```ts
const layer = new RenderLayer();

// Add multiple sprites at different depths
const sprite1 = new Sprite(texture);
const sprite2 = new Sprite(texture);
const sprite3 = new Sprite(texture);

sprite1.zIndex = 3;
sprite2.zIndex = 1;
sprite3.zIndex = 2;

layer.attach(sprite1, sprite2, sprite3);

// Manual sorting with default zIndex sort
layer.sortRenderLayerChildren();
// Order is now: sprite2 (1), sprite3 (2), sprite1 (3)

// Custom sort by y position
layer.sortFunction = (a, b) => a.y - b.y;
layer.sortRenderLayerChildren();

// Automatic sorting
layer.sortableChildren = true; // Will sort each render
```

#### See

 - [RenderLayer#sortableChildren](#sortablechildren) For enabling automatic sorting
 - [RenderLayer#sortFunction](#sortfunction) For customizing the sort logic

***

### toGlobal()

> **toGlobal**\<`P`\>(`position`, `point?`, `skipUpdate?`): `P`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/toLocalGlobalMixin.d.ts:64

Calculates the global position of a point relative to this container.
Takes into account the container hierarchy and transforms.

#### Type Parameters

##### P

`P` *extends* [`PointData`](../interfaces/PointData.md) = [`Point`](Point.md)

#### Parameters

##### position

[`PointData`](../interfaces/PointData.md)

The local point to convert

##### point?

`P`

Optional point to store the result

##### skipUpdate?

`boolean`

Whether to skip transform updates

#### Returns

`P`

The global position

#### Example

```ts
// Basic point conversion
const localPoint = { x: 10, y: 20 };
const globalPoint = container.toGlobal(localPoint);

// With point reuse
const reusePoint = new Point();
container.toGlobal(localPoint, reusePoint);

// Performance optimization
const fastPoint = container.toGlobal(
    { x: 50, y: 50 },
    undefined,
    true // Skip transform update
);
```

#### See

 - [Container#toLocal](../interfaces/ToLocalGlobalMixin.md#tolocal) For reverse conversion
 - [Container#getGlobalPosition](../interfaces/ToLocalGlobalMixin.md#getglobalposition) For container position

#### Inherited from

[`Container`](Container.md).[`toGlobal`](Container.md#toglobal)

***

### toLocal()

> **toLocal**\<`P`\>(`position`, `from?`, `point?`, `skipUpdate?`): `P`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/toLocalGlobalMixin.d.ts:100

Calculates the local position of the container relative to another point.
Converts coordinates from any coordinate space to this container's local coordinate space.

#### Type Parameters

##### P

`P` *extends* [`PointData`](../interfaces/PointData.md) = [`Point`](Point.md)

#### Parameters

##### position

[`PointData`](../interfaces/PointData.md)

The world origin to calculate from

##### from?

[`Container`](Container.md)\<[`ContainerChild`](../type-aliases/ContainerChild.md)\>

The Container to calculate the global position from

##### point?

`P`

A Point object in which to store the value

##### skipUpdate?

`boolean`

Should we skip the update transform

#### Returns

`P`

A point object representing the position in local space

#### Example

```ts
// Basic coordinate conversion
const worldPoint = { x: 100, y: 100 };
const localPos = container.toLocal(worldPoint);

// Convert from another container
const fromSprite = new Sprite(texture);
fromSprite.position.set(50, 50);
const pointInSprite = { x: 10, y: 10 };
const localPoint = container.toLocal(pointInSprite, fromSprite);

// With point reuse for performance
const reusePoint = new Point();
container.toLocal(worldPoint, undefined, reusePoint);

// Skip transform update for static objects
const fastLocal = container.toLocal(
    worldPoint,
    undefined,
    undefined,
    true
);
```

#### See

 - [Container#toGlobal](../interfaces/ToLocalGlobalMixin.md#toglobal) For reverse conversion
 - [Container#getGlobalPosition](../interfaces/ToLocalGlobalMixin.md#getglobalposition) For container position

#### Inherited from

[`Container`](Container.md).[`toLocal`](Container.md#tolocal)

***

### updateLocalTransform()

> **updateLocalTransform**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1225

Updates the local transform.

#### Returns

`void`

#### Inherited from

[`Container`](Container.md).[`updateLocalTransform`](Container.md#updatelocaltransform)

***

### updateTransform()

> **updateTransform**(`opts`): `this`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1195

Updates the transform properties of the container.
Allows partial updates of transform properties for optimized manipulation.

#### Parameters

##### opts

`Partial`\<[`UpdateTransformOptions`](../interfaces/UpdateTransformOptions.md)\>

Transform options to update

#### Returns

`this`

This container, for chaining

#### Example

```ts
// Basic transform update
container.updateTransform({
    x: 100,
    y: 200,
    rotation: Math.PI / 4
});

// Scale and rotate around center
sprite.updateTransform({
    pivotX: sprite.width / 2,
    pivotY: sprite.height / 2,
    scaleX: 2,
    scaleY: 2,
    rotation: Math.PI
});

// Update position only
button.updateTransform({
    x: button.x + 10, // Move right
    y: button.y      // Keep same y
});
```

#### See

 - [Container#setFromMatrix](Container.md#setfrommatrix) For matrix-based transforms
 - [Container#position](Container.md#position) For direct position access

#### Inherited from

[`Container`](Container.md).[`updateTransform`](Container.md#updatetransform)

***

### ~~mixin()~~

> `static` **mixin**(`source`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:605

Mixes all enumerable properties and methods from a source object to Container.

#### Parameters

##### source

[`Dict`](../type-aliases/Dict.md)\<`any`\>

The source of properties and methods to mix in.

#### Returns

`void`

#### Deprecated

since 8.8.0

#### Inherited from

[`Container`](Container.md).[`mixin`](Container.md#mixin)
