[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / Container

# Class: Container\<C, Memory\>

Defined in: [src/canvas/components/Container.ts:42](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L42)

This class is a extension of the [PIXI.Container class](https://pixijs.com/8.x/examples/basic/container), it has the same properties and methods,
but it has the ability to be saved and loaded by the Pixi’VN library.

## Example

```ts
 const container = new Container();
 canvas.add(container);
 const texture = await Assets.load('https://pixijs.com/assets/bunny.png');
 for (let i = 0; i < 25; i++)
 {
     const bunny = new Sprite(texture);
     bunny.x = (i % 5) * 40;
     bunny.y = Math.floor(i / 5) * 40;
     container.addChild(bunny);
 }
```

## Extends

- `Container`\<`C`\>

## Extended by

- [`ImageContainer`](ImageContainer.md)

## Type Parameters

### C

`C` *extends* [`ContainerChild`](../type-aliases/ContainerChild.md) = [`ContainerChild`](../type-aliases/ContainerChild.md)

### Memory

`Memory` *extends* [`ContainerMemory`](../interfaces/ContainerMemory.md) = [`ContainerMemory`](../interfaces/ContainerMemory.md)

## Implements

- [`CanvasBaseItem`](CanvasBaseItem.md)\<`Memory`\>
- [`ListenerExtension`](../interfaces/ListenerExtension.md)
- [`AnchorExtension`](../interfaces/AnchorExtension.md)
- [`AdditionalPositionsExtension`](../interfaces/AdditionalPositionsExtension.md)

## Constructors

### Constructor

> **new Container**\<`C`, `Memory`\>(`options?`): `Container`\<`C`, `Memory`\>

Defined in: [src/canvas/components/Container.ts:53](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L53)

#### Parameters

##### options?

[`ContainerOptions`](../interfaces/ContainerOptions.md)\<`C`\>

#### Returns

`Container`\<`C`, `Memory`\>

#### Overrides

`PixiContainer<C>.constructor`

## Properties

### \_\_devtoolIgnore?

> `optional` **\_\_devtoolIgnore?**: `boolean`

Defined in: node\_modules/.bun/@pixi+devtools@2.0.1+b331c2047d30fd47/node\_modules/@pixi/devtools/global.d.ts:35

#### Inherited from

`PixiContainer.__devtoolIgnore`

***

### \_\_devtoolIgnoreChildren?

> `optional` **\_\_devtoolIgnoreChildren?**: `string`

Defined in: node\_modules/.bun/@pixi+devtools@2.0.1+b331c2047d30fd47/node\_modules/@pixi/devtools/global.d.ts:36

#### Inherited from

`PixiContainer.__devtoolIgnoreChildren`

***

### \_\_devtoolLocked?

> `optional` **\_\_devtoolLocked?**: `boolean`

Defined in: node\_modules/.bun/@pixi+devtools@2.0.1+b331c2047d30fd47/node\_modules/@pixi/devtools/global.d.ts:37

#### Inherited from

`PixiContainer.__devtoolLocked`

***

### \_cx

> **\_cx**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:751

**`Internal`**

The X-coordinate value of the normalized local X axis,
the first column of the local transformation matrix without a scale.

#### Inherited from

`PixiContainer._cx`

***

### \_cy

> **\_cy**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:763

**`Internal`**

The X-coordinate value of the normalized local Y axis,
the second column of the local transformation matrix without a scale.

#### Inherited from

`PixiContainer._cy`

***

### \_pivot

> **\_pivot**: `ObservablePoint`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:734

**`Internal`**

The pivot point of the container that it rotates around.

#### Inherited from

`PixiContainer._pivot`

***

### \_position

> **\_position**: `ObservablePoint`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:724

**`Internal`**

The coordinate of the object relative to the local coordinates of the parent.

#### Inherited from

`PixiContainer._position`

***

### \_scale

> **\_scale**: `ObservablePoint`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:729

**`Internal`**

The scale factor of the object.

#### Inherited from

`PixiContainer._scale`

***

### \_skew

> **\_skew**: `ObservablePoint`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:745

**`Internal`**

The skew amount, on the x and y axis.

#### Inherited from

`PixiContainer._skew`

***

### \_sx

> **\_sx**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:757

**`Internal`**

The Y-coordinate value of the normalized local X axis,
the first column of the local transformation matrix without a scale.

#### Inherited from

`PixiContainer._sx`

***

### \_sy

> **\_sy**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:769

**`Internal`**

The Y-coordinate value of the normalized local Y axis,
the second column of the local transformation matrix without a scale.

#### Inherited from

`PixiContainer._sy`

***

### \_zIndex

> **\_zIndex**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/sortMixin.d.ts:60

**`Internal`**

#### Inherited from

`PixiContainer._zIndex`

***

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

`PixiContainer.accessible`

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

`PixiContainer.accessibleChildren`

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

`PixiContainer.accessibleHint`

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

`PixiContainer.accessiblePointerEvents`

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

`PixiContainer.accessibleText`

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

`PixiContainer.accessibleTitle`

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

`PixiContainer.accessibleType`

***

### allowChildren

> **allowChildren**: `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:10

**`Internal`**

#### Inherited from

`PixiContainer.allowChildren`

***

### boundsArea

> **boundsArea**: `Rectangle`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:815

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

`PixiContainer.boundsArea`

***

### ~~cacheAsBitmap~~

> **cacheAsBitmap**: `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/cacheAsTextureMixin.d.ts:61

Legacy property for backwards compatibility with PixiJS v7 and below.
Use `cacheAsTexture` instead.

#### Deprecated

since 8.0.0

#### Inherited from

`PixiContainer.cacheAsBitmap`

***

### cacheAsTexture

> **cacheAsTexture**: (`val`) => `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/cacheAsTextureMixin.d.ts:45

Caches this container as a texture. This allows the container to be rendered as a single texture,
which can improve performance for complex static containers.

#### Parameters

##### val

`boolean` \| `CacheAsTextureOptions`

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

 - [Container#updateCacheTexture](#updatecachetexture) For updating cached content
 - [Container#isCachedAsTexture](VideoSprite.md#iscachedastexture) For checking cache state

#### Inherited from

`PixiContainer.cacheAsTexture`

***

### children

> `readonly` **children**: `C`[]

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:639

The array of children of this container. Each child must be a Container or extend from it.

The array is read-only, but its contents can be modified using Container methods.

#### Example

```ts
// Access children
const firstChild = container.children[0];
const lastChild = container.children[container.children.length - 1];
```

#### See

 - [Container#addChild](#addchild) For adding children
 - [Container#removeChild](#removechild) For removing children

#### Inherited from

`PixiContainer.children`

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

`PixiContainer.cullable`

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

`PixiContainer.cullableChildren`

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

`PixiContainer.cullArea`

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

`PixiContainer.cursor`

***

### depthOfChildModified

> **depthOfChildModified**: () => `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/sortMixin.d.ts:74

**`Internal`**

#### Returns

`void`

#### Inherited from

`PixiContainer.depthOfChildModified`

***

### destroyed

> **destroyed**: `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:719

Whether this object has been destroyed. If true, the object should no longer be used.
After an object is destroyed, all of its functionality is disabled and references are removed.

#### Example

```ts
// Cleanup with destroy
sprite.destroy();
console.log(sprite.destroyed); // true
```

#### Default

```ts
false
```

#### See

[Container#destroy](#destroy) For destroying objects

#### Inherited from

`PixiContainer.destroyed`

***

### effects?

> `optional` **effects?**: `Effect`[]

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/effectsMixin.d.ts:183

todo Needs docs

#### Advanced

#### Inherited from

`PixiContainer.effects`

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

`PixiContainer.eventMode`

***

### filterArea?

> `optional` **filterArea?**: `Rectangle`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/effectsMixin.d.ts:178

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

 - [Container#filters](#filters) For applying filters
 - [Rectangle](../variables/Rectangle.md) For area definition

#### Inherited from

`PixiContainer.filterArea`

***

### globalDisplayStatus

> **globalDisplayStatus**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:798

**`Internal`**

#### Inherited from

`PixiContainer.globalDisplayStatus`

***

### groupAlpha

> **groupAlpha**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:780

**`Internal`**

#### Inherited from

`PixiContainer.groupAlpha`

***

### groupBlendMode

> **groupBlendMode**: `BLEND_MODES`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:788

**`Internal`**

#### Inherited from

`PixiContainer.groupBlendMode`

***

### groupColor

> **groupColor**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:782

**`Internal`**

#### Inherited from

`PixiContainer.groupColor`

***

### groupColorAlpha

> **groupColorAlpha**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:784

**`Internal`**

#### Inherited from

`PixiContainer.groupColorAlpha`

***

### groupTransform

> `readonly` **groupTransform**: `Matrix`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:705

The group transform is a transform relative to the render group it belongs too.
If this container is render group then this will be an identity matrix. other wise it
will be the same as the relativeGroupTransform.
Use this value when actually rendering things to the screen

#### Advanced

#### Inherited from

`PixiContainer.groupTransform`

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

`PixiContainer.hitArea`

***

### interactive?

> `optional` **interactive?**: `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:238

Whether this object should fire UI events. This is an alias for `eventMode` set to `'static'` or `'passive'`.
Setting this to true will enable interaction events like `pointerdown`, `click`, etc.
Setting it to false will disable all interaction events on this object.

#### See

[Container.eventMode](VideoSprite.md#eventmode)

#### Example

```ts
// Enable interaction events
sprite.interactive = true;  // Sets eventMode = 'static'
sprite.interactive = false; // Sets eventMode = 'passive'
```

#### Inherited from

`PixiContainer.interactive`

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

`PixiContainer.interactiveChildren`

***

### isCachedAsTexture

> `readonly` **isCachedAsTexture**: `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/cacheAsTextureMixin.d.ts:75

Whether this container is currently cached as a texture.

#### Example

```ts
// Check cache state
if (container.isCachedAsTexture) {
    console.log('Container is cached');
}
```

#### See

 - [Container#cacheAsTexture](#cacheastexture) For enabling caching
 - [Container#updateCacheTexture](#updatecachetexture) For updating cache

#### Inherited from

`PixiContainer.isCachedAsTexture`

***

### isInteractive

> **isInteractive**: () => `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:1062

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

`PixiContainer.isInteractive`

***

### label

> **label**: `string`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/findMixin.d.ts:8

The instance label of the object.

#### Default

```ts
null
```

#### Inherited from

[`AnimatedSpriteMemory`](../interfaces/AnimatedSpriteMemory.md).[`label`](../interfaces/AnimatedSpriteMemory.md#label)

***

### layerParentId

> **layerParentId**: `string`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:829

**`Internal`**

#### Inherited from

`PixiContainer.layerParentId`

***

### localAlpha

> **localAlpha**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:778

**`Internal`**

#### Inherited from

`PixiContainer.localAlpha`

***

### localBlendMode

> **localBlendMode**: `BLEND_MODES`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:786

**`Internal`**

#### Inherited from

`PixiContainer.localBlendMode`

***

### localColor

> **localColor**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:776

**`Internal`**

#### Inherited from

`PixiContainer.localColor`

***

### localDisplayStatus

> **localDisplayStatus**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:796

**`Internal`**

This property holds three bits: culled, visible, renderable
the third bit represents culling (0 = culled, 1 = not culled) 0b100
the second bit represents visibility (0 = not visible, 1 = visible) 0b010
the first bit represents renderable (0 = not renderable, 1 = renderable) 0b001

#### Inherited from

`PixiContainer.localDisplayStatus`

***

### localTransform

> `readonly` **localTransform**: `Matrix`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:688

Current transform of the object based on local factors: position, scale, other stuff.
This matrix represents the local transformation without any parent influence.

#### Example

```ts
// Basic transform access
const localMatrix = sprite.localTransform;
console.log(localMatrix.toString());
```

#### See

 - [Container#worldTransform](VideoSprite.md#worldtransform) For global transform
 - [Container#groupTransform](VideoSprite.md#grouptransform) For render group transform

#### Inherited from

`PixiContainer.localTransform`

***

### mask

> **mask**: `Mask`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/effectsMixin.d.ts:254

Sets a mask for the displayObject. A mask is an object that limits the visibility of an
object to the shape of the mask applied to it.

> [!IMPORTANT] In PixiJS a regular mask must be a Graphics or a [Sprite](Sprite.md) object.
> This allows for much faster masking in canvas as it uses shape clipping.
> A mask of an object must be in the subtree of its parent.
> Otherwise, `getLocalBounds` may calculate incorrect bounds, which makes the container's width and height wrong.

Sprite masks read the red channel by default. Use [Container#setMask](VideoSprite.md#setmask) with `channel: 'alpha'`
to read the alpha channel instead. See MaskOptions#channel for details.

#### Example

```ts
// Apply mask to sprite
const sprite = new Sprite(texture);
sprite.mask = graphics;

// Remove mask
sprite.mask = null;
```

#### See

 - Graphics For creating mask shapes
 - [Sprite](Sprite.md) For texture-based masks
 - [Container#setMask](VideoSprite.md#setmask) For advanced mask options including channel selection

#### Inherited from

`PixiContainer.mask`

***

### ~~name~~

> **name**: `string`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/findMixin.d.ts:24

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

`PixiContainer.name`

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

`PixiContainer.onclick`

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

`PixiContainer.oncontextmenu`

***

### onEventsHandlers

> `readonly` **onEventsHandlers**: [`OnEventsHandlers`](../interfaces/OnEventsHandlers.md) = `{}`

Defined in: [src/canvas/components/Container.ts:95](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L95)

ListenerExtension

#### Implementation of

[`ListenerExtension`](../interfaces/ListenerExtension.md).[`onEventsHandlers`](../interfaces/ListenerExtension.md#oneventshandlers)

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

`PixiContainer.onglobalmousemove`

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

`PixiContainer.onglobalpointermove`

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

`PixiContainer.onglobaltouchmove`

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

`PixiContainer.onmousedown`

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

`PixiContainer.onmouseenter`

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

`PixiContainer.onmouseleave`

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

`PixiContainer.onmousemove`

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

`PixiContainer.onmouseout`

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

`PixiContainer.onmouseover`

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

`PixiContainer.onmouseup`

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

`PixiContainer.onmouseupoutside`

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

`PixiContainer.onpointercancel`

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

`PixiContainer.onpointerdown`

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

`PixiContainer.onpointerenter`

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

`PixiContainer.onpointerleave`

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

`PixiContainer.onpointermove`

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

`PixiContainer.onpointerout`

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

`PixiContainer.onpointerover`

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

`PixiContainer.onpointertap`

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

`PixiContainer.onpointerup`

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

`PixiContainer.onpointerupoutside`

***

### onRender

> **onRender**: ((`renderer`) => `void`) \| `null`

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

[`AnimatedSpriteMemory`](../interfaces/AnimatedSpriteMemory.md).[`onRender`](../interfaces/AnimatedSpriteMemory.md#onrender)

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

`PixiContainer.onrightclick`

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

`PixiContainer.onrightdown`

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

`PixiContainer.onrightup`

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

`PixiContainer.onrightupoutside`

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

`PixiContainer.ontap`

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

`PixiContainer.ontouchcancel`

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

`PixiContainer.ontouchend`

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

`PixiContainer.ontouchendoutside`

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

`PixiContainer.ontouchmove`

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

`PixiContainer.ontouchstart`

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

`PixiContainer.onwheel`

***

### parent

> `readonly` **parent**: `Container`\<`ContainerChild`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:659

The display object container that contains this display object.
This represents the parent-child relationship in the display tree.

#### Example

```ts
// Basic parent access
const parent = sprite.parent;

// Walk up the tree
let current = sprite;
while (current.parent) {
    console.log('Level up:', current.parent.constructor.name);
    current = current.parent;
}
```

#### See

 - [Container#addChild](#addchild) For adding to a parent
 - [Container#removeChild](#removechild) For removing from parent

#### Inherited from

`PixiContainer.parent`

***

### parentRenderLayer

> `readonly` **parentRenderLayer**: `RenderLayer` \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:672

The RenderLayer this container belongs to, if any.
If it belongs to a RenderLayer, it will be rendered from the RenderLayer's position in the scene.

#### Advanced

#### Inherited from

`PixiContainer.parentRenderLayer`

***

### pixivnId

> `readonly` **pixivnId**: `string` = `CANVAS_CONTAINER_ID`

Defined in: [src/canvas/components/Container.ts:68](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L68)

Get the id of the canvas element. This variable is used in the system to get the canvas element by id

#### Implementation of

[`CanvasBaseItem`](CanvasBaseItem.md).[`pixivnId`](CanvasBaseItem.md#pixivnid)

***

### relativeGroupTransform

> `readonly` **relativeGroupTransform**: `Matrix`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:696

The relative group transform is a transform relative to the render group it belongs too. It will include all parent
transforms and up to the render group (think of it as kind of like a stage - but the stage can be nested).
If this container is is self a render group matrix will be relative to its parent render group

#### Advanced

#### Inherited from

`PixiContainer.relativeGroupTransform`

***

### renderPipeId

> `readonly` **renderPipeId**: `string`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:800

**`Internal`**

#### Inherited from

`PixiContainer.renderPipeId`

***

### sortableChildren

> **sortableChildren**: `boolean`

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

[`AnimatedSpriteMemory`](../interfaces/AnimatedSpriteMemory.md).[`sortableChildren`](../interfaces/AnimatedSpriteMemory.md#sortablechildren)

***

### sortChildren

> **sortChildren**: () => `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/sortMixin.d.ts:72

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

 - [Container#sortableChildren](VideoSprite.md#sortablechildren) For enabling automatic sorting
 - [Container#zIndex](VideoSprite.md#zindex) For setting child order

#### Inherited from

`PixiContainer.sortChildren`

***

### sortDirty

> **sortDirty**: `boolean`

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

[`AnimatedSpriteMemory`](../interfaces/AnimatedSpriteMemory.md).[`sortDirty`](../interfaces/AnimatedSpriteMemory.md#sortdirty)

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

`PixiContainer.tabIndex`

***

### uid

> `readonly` **uid**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:610

**`Internal`**

unique id for this container

#### Inherited from

`PixiContainer.uid`

***

### updateCacheTexture

> **updateCacheTexture**: () => `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/cacheAsTextureMixin.d.ts:55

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

`PixiContainer.updateCacheTexture`

***

### updateTick

> **updateTick**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:674

**`Internal`**

#### Inherited from

`PixiContainer.updateTick`

***

### zIndex

> **zIndex**: `number`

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

 - [Container#sortableChildren](VideoSprite.md#sortablechildren) For enabling sorting
 - [Container#sortChildren](#sortchildren) For manual sorting

#### Default

```ts
0
```

#### Inherited from

[`AnimatedSpriteMemory`](../interfaces/AnimatedSpriteMemory.md).[`zIndex`](../interfaces/AnimatedSpriteMemory.md#zindex)

***

### prefixed

> `static` **prefixed**: `string` \| `boolean`

Defined in: node\_modules/.bun/eventemitter3@5.0.4/node\_modules/eventemitter3/index.d.ts:9

#### Inherited from

`PixiContainer.prefixed`

## Accessors

### align

#### Get Signature

> **get** **align**(): `number` \| `Partial`\<`PointData`\>

Defined in: [src/canvas/components/Container.ts:162](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L162)

is a way to set the position of the element in the canvas. compared to position, align, it is a percentage used to determine the proximity from the edges of the canvas.
For example:
- if you set align to 0.5, the element will be in the center of the canvas.
- if you set align to 0, the left end and a top end of the element will be in the left end and top end of the canvas.
- if you set align to 1, the right end and a bottom end of the element will be in the right end and bottom end of the canvas.

**Important:** The PixiContainer.pivot field does not affect the alignment.

##### Returns

`number` \| `Partial`\<`PointData`\>

#### Set Signature

> **set** **align**(`value`): `void`

Defined in: [src/canvas/components/Container.ts:150](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L150)

is a way to set the position of the element in the canvas. compared to position, align, it is a percentage used to determine the proximity from the edges of the canvas.
For example:
- if you set align to 0.5, the element will be in the center of the canvas.
- if you set align to 0, the left end and a top end of the element will be in the left end and top end of the canvas.
- if you set align to 1, the right end and a bottom end of the element will be in the right end and bottom end of the canvas.

**Important:** The PixiContainer.pivot field does not affect the alignment.

##### Parameters

###### value

`number` \| `Partial`\<`PointData`\>

##### Returns

`void`

is a way to set the position of the element in the canvas. compared to position, align, it is a percentage used to determine the proximity from the edges of the canvas.
For example:
- if you set align to 0.5, the element will be in the center of the canvas.
- if you set align to 0, the left end and a top end of the element will be in the left end and top end of the canvas.
- if you set align to 1, the right end and a bottom end of the element will be in the right end and bottom end of the canvas.

**Important:** The PixiContainer.pivot field does not affect the alignment.

#### Implementation of

[`AdditionalPositionsExtension`](../interfaces/AdditionalPositionsExtension.md).[`align`](../interfaces/AdditionalPositionsExtension.md#align)

***

### alpha

#### Get Signature

> **get** **alpha**(): `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:1246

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

 - [Container#visible](VideoSprite.md#visible) For toggling visibility
 - [Container#renderable](VideoSprite.md#renderable) For render control

##### Returns

`number`

#### Set Signature

> **set** **alpha**(`value`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:1226

##### Parameters

###### value

`number`

##### Returns

`void`

#### Inherited from

`PixiContainer.alpha`

***

### anchor

#### Get Signature

> **get** **anchor**(): `PointData`

Defined in: [src/canvas/components/Container.ts:121](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L121)

The anchor sets the origin point of the imageContainer. The default value is taken from the [Texture](../variables/Texture.md)
and passed to the constructor.

The default is `(0,0)`, this means the imageContainer's origin is the top left.

Setting the anchor to `(0.5,0.5)` means the imageContainer's origin is centered.

Setting the anchor to `(1,1)` would mean the imageContainer's origin point will be the bottom right corner.

If you pass only single parameter, it will set both x and y to the same value as shown in the example below.

##### Example

```ts
import { ImageContainer } from '@drincs/pixi-vn';

const imageContainer = new ImageContainer();
imageContainer.anchor = 0.5;
```

##### Returns

`PointData`

#### Set Signature

> **set** **anchor**(`value`): `void`

Defined in: [src/canvas/components/Container.ts:126](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L126)

The anchor sets the origin point of the imageContainer. The default value is taken from the [Texture](../variables/Texture.md)
and passed to the constructor.

The default is `(0,0)`, this means the imageContainer's origin is the top left.

Setting the anchor to `(0.5,0.5)` means the imageContainer's origin is centered.

Setting the anchor to `(1,1)` would mean the imageContainer's origin point will be the bottom right corner.

If you pass only single parameter, it will set both x and y to the same value as shown in the example below.

##### Example

```ts
import { ImageContainer } from '@drincs/pixi-vn';

const imageContainer = new ImageContainer();
imageContainer.anchor = 0.5;
```

##### Parameters

###### value

`number` \| `PointData`

##### Returns

`void`

The anchor sets the origin point of the imageContainer. The default value is taken from the [Texture](../variables/Texture.md)
and passed to the constructor.

The default is `(0,0)`, this means the imageContainer's origin is the top left.

Setting the anchor to `(0.5,0.5)` means the imageContainer's origin is centered.

Setting the anchor to `(1,1)` would mean the imageContainer's origin point will be the bottom right corner.

If you pass only single parameter, it will set both x and y to the same value as shown in the example below.

#### Example

```ts
import { ImageContainer } from '@drincs/pixi-vn';

const imageContainer = new ImageContainer();
imageContainer.anchor = 0.5;
```

#### Implementation of

[`AnchorExtension`](../interfaces/AnchorExtension.md).[`anchor`](../interfaces/AnchorExtension.md#anchor)

***

### angle

#### Get Signature

> **get** **angle**(): `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:1008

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

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:1009

##### Parameters

###### value

`number`

##### Returns

`void`

#### Inherited from

`PixiContainer.angle`

***

### blendMode

#### Get Signature

> **get** **blendMode**(): `BLEND_MODES`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:1289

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

 - [Container#alpha](VideoSprite.md#alpha) For transparency
 - [Container#tint](VideoSprite.md#tint) For color adjustments

##### Returns

`BLEND_MODES`

#### Set Signature

> **set** **blendMode**(`value`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:1269

##### Parameters

###### value

`BLEND_MODES`

##### Returns

`void`

#### Inherited from

`PixiContainer.blendMode`

***

### filters

#### Get Signature

> **get** **filters**(): readonly `Filter`[]

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/effectsMixin.d.ts:277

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

Filter For filter base class

##### Returns

readonly `Filter`[]

#### Set Signature

> **set** **filters**(`value`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/effectsMixin.d.ts:276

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

Filter For filter base class

##### Parameters

###### value

`Filter` \| `Filter`[] \| `null` \| `undefined`

##### Returns

`void`

#### Inherited from

`PixiContainer.filters`

***

### height

#### Get Signature

> **get** **height**(): `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:1117

The height of the Container,
> [!NOTE] Changing the height will adjust the scale.y property of the container while maintaining its aspect ratio.
> [!NOTE] If you want to set both width and height at the same time, use [Container#setSize](#setsize)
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

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:1118

##### Parameters

###### value

`number`

##### Returns

`void`

#### Inherited from

`PixiContainer.height`

***

### isRenderable

#### Get Signature

> **get** **isRenderable**(): `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:1329

Whether or not the object should be rendered.

##### Advanced

##### Returns

`boolean`

#### Inherited from

`PixiContainer.isRenderable`

***

### isRenderGroup

#### Get Signature

> **get** **isRenderGroup**(): `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:894

Returns true if this container is a render group.
This means that it will be rendered as a separate pass, with its own set of instructions

##### Advanced

##### Returns

`boolean`

#### Set Signature

> **set** **isRenderGroup**(`value`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:888

##### Parameters

###### value

`boolean`

##### Returns

`void`

#### Inherited from

`PixiContainer.isRenderGroup`

***

### memory

#### Get Signature

> **get** **memory**(): `Memory`

Defined in: [src/canvas/components/Container.ts:69](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L69)

This method return the memory of the canvas element.

##### Throws

when the method is not overridden in the subclass.

##### Returns

`Memory`

#### Implementation of

[`CanvasBaseItem`](CanvasBaseItem.md).[`memory`](CanvasBaseItem.md#memory)

***

### origin

#### Get Signature

> **get** **origin**(): `ObservablePoint`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:1087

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

`ObservablePoint`

#### Set Signature

> **set** **origin**(`value`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:1088

##### Parameters

###### value

`number` \| `PointData`

##### Returns

`void`

#### Inherited from

`PixiContainer.origin`

***

### percentagePosition

#### Get Signature

> **get** **percentagePosition**(): `number` \| `Partial`\<`PointData`\>

Defined in: [src/canvas/components/Container.ts:233](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L233)

is a way to set the position of the element in the canvas calculated in percentage.
For example, if you set the PixiContainer.pivot to 0.5, and:
- if you set percentagePosition to 0.5, the element will be in the center of the canvas.
- If you set percentagePosition to 0, the center of the element will be in the left end and top end of the canvas.
- If you set percentagePosition to 1, the center of the element will be in the right end and bottom end of the canvas.

**Important:** The PixiContainer.pivot field does affect the percentagePosition.

##### Returns

`number` \| `Partial`\<`PointData`\>

#### Set Signature

> **set** **percentagePosition**(`value`): `void`

Defined in: [src/canvas/components/Container.ts:221](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L221)

is a way to set the position of the element in the canvas calculated in percentage.
For example, if you set the PixiContainer.pivot to 0.5, and:
- if you set percentagePosition to 0.5, the element will be in the center of the canvas.
- If you set percentagePosition to 0, the center of the element will be in the left end and top end of the canvas.
- If you set percentagePosition to 1, the center of the element will be in the right end and bottom end of the canvas.

**Important:** The PixiContainer.pivot field does affect the percentagePosition.

##### Parameters

###### value

`number` \| `Partial`\<`PointData`\>

##### Returns

`void`

is a way to set the position of the element in the canvas calculated in percentage.
For example, if you set the PixiContainer.pivot to 0.5, and:
- if you set percentagePosition to 0.5, the element will be in the center of the canvas.
- If you set percentagePosition to 0, the center of the element will be in the left end and top end of the canvas.
- If you set percentagePosition to 1, the center of the element will be in the right end and bottom end of the canvas.

**Important:** The PixiContainer.pivot field does affect the percentagePosition.

#### Implementation of

[`AdditionalPositionsExtension`](../interfaces/AdditionalPositionsExtension.md).[`percentagePosition`](../interfaces/AdditionalPositionsExtension.md#percentageposition)

***

### percentageX

#### Get Signature

> **get** **percentageX**(): `number`

Defined in: [src/canvas/components/Container.ts:247](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L247)

is a way to set the position of the element in the canvas calculated in percentage.
For example, if you set the PixiContainer.pivot to 0.5, and:
- if you set percentagePosition to 0.5, the element will be in the center of the canvas.
- If you set percentagePosition to 0, the center of the element will be in the left end and top end of the canvas.
- If you set percentagePosition to 1, the center of the element will be in the right end and bottom end of the canvas.

**Important:** The PixiContainer.pivot field does affect the percentagePosition.

##### Returns

`number`

#### Set Signature

> **set** **percentageX**(`_value`): `void`

Defined in: [src/canvas/components/Container.ts:239](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L239)

is a way to set the position of the element in the canvas calculated in percentage.
For example, if you set the PixiContainer.pivot to 0.5, and:
- if you set percentagePosition to 0.5, the element will be in the center of the canvas.
- If you set percentagePosition to 0, the center of the element will be in the left end and top end of the canvas.
- If you set percentagePosition to 1, the center of the element will be in the right end and bottom end of the canvas.

**Important:** The PixiContainer.pivot field does affect the percentagePosition.

##### Parameters

###### \_value

`number`

##### Returns

`void`

is a way to set the position of the element in the canvas calculated in percentage.
For example, if you set the PixiContainer.pivot to 0.5, and:
- if you set percentagePosition to 0.5, the element will be in the center of the canvas.
- If you set percentagePosition to 0, the center of the element will be in the left end and top end of the canvas.
- If you set percentagePosition to 1, the center of the element will be in the right end and bottom end of the canvas.

**Important:** The PixiContainer.pivot field does affect the percentagePosition.

#### Implementation of

[`AdditionalPositionsExtension`](../interfaces/AdditionalPositionsExtension.md).[`percentageX`](../interfaces/AdditionalPositionsExtension.md#percentagex)

***

### percentageY

#### Get Signature

> **get** **percentageY**(): `number`

Defined in: [src/canvas/components/Container.ts:258](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L258)

is a way to set the position of the element in the canvas calculated in percentage.
For example, if you set the PixiContainer.pivot to 0.5, and:
- if you set percentagePosition to 0.5, the element will be in the center of the canvas.
- If you set percentagePosition to 0, the center of the element will be in the left end and top end of the canvas.
- If you set percentagePosition to 1, the center of the element will be in the right end and bottom end of the canvas.

**Important:** The PixiContainer.pivot field does affect the percentagePosition.

##### Returns

`number`

#### Set Signature

> **set** **percentageY**(`_value`): `void`

Defined in: [src/canvas/components/Container.ts:250](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L250)

is a way to set the position of the element in the canvas calculated in percentage.
For example, if you set the PixiContainer.pivot to 0.5, and:
- if you set percentagePosition to 0.5, the element will be in the center of the canvas.
- If you set percentagePosition to 0, the center of the element will be in the left end and top end of the canvas.
- If you set percentagePosition to 1, the center of the element will be in the right end and bottom end of the canvas.

**Important:** The PixiContainer.pivot field does affect the percentagePosition.

##### Parameters

###### \_value

`number`

##### Returns

`void`

is a way to set the position of the element in the canvas calculated in percentage.
For example, if you set the PixiContainer.pivot to 0.5, and:
- if you set percentagePosition to 0.5, the element will be in the center of the canvas.
- If you set percentagePosition to 0, the center of the element will be in the left end and top end of the canvas.
- If you set percentagePosition to 1, the center of the element will be in the right end and bottom end of the canvas.

**Important:** The PixiContainer.pivot field does affect the percentagePosition.

#### Implementation of

[`AdditionalPositionsExtension`](../interfaces/AdditionalPositionsExtension.md).[`percentageY`](../interfaces/AdditionalPositionsExtension.md#percentagey)

***

### pivot

#### Get Signature

> **get** **pivot**(): `ObservablePoint`

Defined in: [src/canvas/components/Container.ts:139](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L139)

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

`ObservablePoint`

#### Set Signature

> **set** **pivot**(`value`): `void`

Defined in: [src/canvas/components/Container.ts:142](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L142)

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

##### Parameters

###### value

`ObservablePoint`

##### Returns

`void`

#### Overrides

`PixiContainer.pivot`

***

### position

#### Get Signature

> **get** **position**(): `ObservablePoint`

Defined in: [src/canvas/components/Container.ts:325](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L325)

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

`ObservablePoint`

#### Set Signature

> **set** **position**(`value`): `void`

Defined in: [src/canvas/components/Container.ts:328](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L328)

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

##### Parameters

###### value

`ObservablePoint`

##### Returns

`void`

#### Overrides

`PixiContainer.position`

***

### positionInfo

#### Get Signature

> **get** **positionInfo**(): `object`

Defined in: [src/canvas/components/Container.ts:269](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L269)

##### Returns

`object`

###### type

> **type**: `"pixel"` \| `"percentage"` \| `"align"`

###### x

> **x**: `number`

###### y

> **y**: `number`

#### Set Signature

> **set** **positionInfo**(`value`): `void`

Defined in: [src/canvas/components/Container.ts:279](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L279)

##### Parameters

###### value

###### type?

`"pixel"` \| `"percentage"` \| `"align"`

###### x

`number`

###### y

`number`

##### Returns

`void`

#### Implementation of

[`AdditionalPositionsExtension`](../interfaces/AdditionalPositionsExtension.md).[`positionInfo`](../interfaces/AdditionalPositionsExtension.md#positioninfo)

***

### positionType

#### Get Signature

> **get** **positionType**(): `"pixel"` \| `"percentage"` \| `"align"`

Defined in: [src/canvas/components/Container.ts:261](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L261)

##### Returns

`"pixel"` \| `"percentage"` \| `"align"`

#### Implementation of

[`AdditionalPositionsExtension`](../interfaces/AdditionalPositionsExtension.md).[`positionType`](../interfaces/AdditionalPositionsExtension.md#positiontype)

***

### renderable

#### Get Signature

> **get** **renderable**(): `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:1323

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

 - [Container#visible](VideoSprite.md#visible) For skipping transform updates
 - [Container#alpha](VideoSprite.md#alpha) For transparency

##### Returns

`boolean`

#### Set Signature

> **set** **renderable**(`value`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:1324

##### Parameters

###### value

`boolean`

##### Returns

`void`

#### Inherited from

`PixiContainer.renderable`

***

### rotation

#### Get Signature

> **get** **rotation**(): `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:984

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

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:985

##### Parameters

###### value

`number`

##### Returns

`void`

#### Inherited from

`PixiContainer.rotation`

***

### scale

#### Get Signature

> **get** **scale**(): `ObservablePoint`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:1071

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

`ObservablePoint`

#### Set Signature

> **set** **scale**(`value`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:1072

##### Parameters

###### value

`string` \| `number` \| `PointData`

##### Returns

`void`

#### Inherited from

`PixiContainer.scale`

***

### skew

#### Get Signature

> **get** **skew**(): `ObservablePoint`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:1054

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

`ObservablePoint`

#### Set Signature

> **set** **skew**(`value`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:1055

##### Parameters

###### value

`PointData`

##### Returns

`void`

#### Inherited from

`PixiContainer.skew`

***

### tint

#### Get Signature

> **get** **tint**(): `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:1268

The tint applied to the sprite.

This can be any valid ColorSource.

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

 - [Container#alpha](VideoSprite.md#alpha) For transparency
 - [Container#visible](VideoSprite.md#visible) For visibility control

##### Returns

`number`

#### Set Signature

> **set** **tint**(`value`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:1247

##### Parameters

###### value

`ColorSource`

##### Returns

`void`

#### Inherited from

`PixiContainer.tint`

***

### visible

#### Get Signature

> **get** **visible**(): `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:1303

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

 - [Container#renderable](VideoSprite.md#renderable) For render-only control
 - [Container#alpha](VideoSprite.md#alpha) For transparency

##### Returns

`boolean`

#### Set Signature

> **set** **visible**(`value`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:1304

##### Parameters

###### value

`boolean`

##### Returns

`void`

#### Inherited from

`PixiContainer.visible`

***

### width

#### Get Signature

> **get** **width**(): `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:1102

The width of the Container, setting this will actually modify the scale to achieve the value set.
> [!NOTE] Changing the width will adjust the scale.x property of the container while maintaining its aspect ratio.
> [!NOTE] If you want to set both width and height at the same time, use [Container#setSize](#setsize)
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

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:1103

##### Parameters

###### value

`number`

##### Returns

`void`

#### Inherited from

`PixiContainer.width`

***

### worldTransform

#### Get Signature

> **get** **worldTransform**(): `Matrix`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:922

Current transform of the object based on world (parent) factors.

This matrix represents the absolute transformation in the scene graph.

##### Example

```ts
// Get world position
const worldPos = container.worldTransform;
console.log(`World position: (${worldPos.tx}, ${worldPos.ty})`);
```

##### See

[Container#localTransform](VideoSprite.md#localtransform) For local space transform

##### Returns

`Matrix`

#### Inherited from

`PixiContainer.worldTransform`

***

### x

#### Get Signature

> **get** **x**(): `number`

Defined in: [src/canvas/components/Container.ts:333](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L333)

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

Defined in: [src/canvas/components/Container.ts:336](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L336)

The position of the container on the x axis relative to the local coordinates of the parent.

An alias to position.x

##### Example

```ts
// Basic position
container.x = 100;
```

##### Parameters

###### value

`number`

##### Returns

`void`

#### Overrides

`PixiContainer.x`

***

### xAlign

#### Get Signature

> **get** **xAlign**(): `number`

Defined in: [src/canvas/components/Container.ts:190](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L190)

is a way to set the position of the element in the canvas. compared to position, align, it is a percentage used to determine the proximity from the edges of the canvas.
For example:
- if you set align to 0.5, the element will be in the center of the canvas.
- if you set align to 0, the left end and a top end of the element will be in the left end and top end of the canvas.
- if you set align to 1, the right end and a bottom end of the element will be in the right end and bottom end of the canvas.

**Important:** The PixiContainer.pivot field does not affect the alignment.

##### Returns

`number`

#### Set Signature

> **set** **xAlign**(`value`): `void`

Defined in: [src/canvas/components/Container.ts:182](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L182)

is a way to set the position of the element in the canvas. compared to position, align, it is a percentage used to determine the proximity from the edges of the canvas.
For example:
- if you set align to 0.5, the element will be in the center of the canvas.
- if you set align to 0, the left end and a top end of the element will be in the left end and top end of the canvas.
- if you set align to 1, the right end and a bottom end of the element will be in the right end and bottom end of the canvas.

**Important:** The PixiContainer.pivot field does not affect the alignment.

##### Parameters

###### value

`number`

##### Returns

`void`

is a way to set the position of the element in the canvas. compared to position, align, it is a percentage used to determine the proximity from the edges of the canvas.
For example:
- if you set align to 0.5, the element will be in the center of the canvas.
- if you set align to 0, the left end and a top end of the element will be in the left end and top end of the canvas.
- if you set align to 1, the right end and a bottom end of the element will be in the right end and bottom end of the canvas.

**Important:** The PixiContainer.pivot field does not affect the alignment.

#### Implementation of

[`AdditionalPositionsExtension`](../interfaces/AdditionalPositionsExtension.md).[`xAlign`](../interfaces/AdditionalPositionsExtension.md#xalign)

***

### y

#### Get Signature

> **get** **y**(): `number`

Defined in: [src/canvas/components/Container.ts:341](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L341)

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

Defined in: [src/canvas/components/Container.ts:344](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L344)

The position of the container on the y axis relative to the local coordinates of the parent.

An alias to position.y

##### Example

```ts
// Basic position
container.y = 200;
```

##### Parameters

###### value

`number`

##### Returns

`void`

#### Overrides

`PixiContainer.y`

***

### yAlign

#### Get Signature

> **get** **yAlign**(): `number`

Defined in: [src/canvas/components/Container.ts:209](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L209)

is a way to set the position of the element in the canvas. compared to position, align, it is a percentage used to determine the proximity from the edges of the canvas.
For example:
- if you set align to 0.5, the element will be in the center of the canvas.
- if you set align to 0, the left end and a top end of the element will be in the left end and top end of the canvas.
- if you set align to 1, the right end and a bottom end of the element will be in the right end and bottom end of the canvas.

**Important:** The PixiContainer.pivot field does not affect the alignment.

##### Returns

`number`

#### Set Signature

> **set** **yAlign**(`value`): `void`

Defined in: [src/canvas/components/Container.ts:201](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L201)

is a way to set the position of the element in the canvas. compared to position, align, it is a percentage used to determine the proximity from the edges of the canvas.
For example:
- if you set align to 0.5, the element will be in the center of the canvas.
- if you set align to 0, the left end and a top end of the element will be in the left end and top end of the canvas.
- if you set align to 1, the right end and a bottom end of the element will be in the right end and bottom end of the canvas.

**Important:** The PixiContainer.pivot field does not affect the alignment.

##### Parameters

###### value

`number`

##### Returns

`void`

is a way to set the position of the element in the canvas. compared to position, align, it is a percentage used to determine the proximity from the edges of the canvas.
For example:
- if you set align to 0.5, the element will be in the center of the canvas.
- if you set align to 0, the left end and a top end of the element will be in the left end and top end of the canvas.
- if you set align to 1, the right end and a bottom end of the element will be in the right end and bottom end of the canvas.

**Important:** The PixiContainer.pivot field does not affect the alignment.

#### Implementation of

[`AdditionalPositionsExtension`](../interfaces/AdditionalPositionsExtension.md).[`yAlign`](../interfaces/AdditionalPositionsExtension.md#yalign)

## Methods

### \_getGlobalBoundsRecursive()

> **\_getGlobalBoundsRecursive**(`factorRenderLayers`, `bounds`, `currentLayer`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/getFastGlobalBoundsMixin.d.ts:32

**`Internal`**

Recursively calculates the global bounds for the container and its children.
This method is used internally by getFastGlobalBounds to traverse the scene graph.

#### Parameters

##### factorRenderLayers

`boolean`

A flag indicating whether to consider render layers in the calculation.

##### bounds

`Bounds`

The bounds object to update with the calculated values.

##### currentLayer

`RenderLayer`

The current render layer being processed.

#### Returns

`void`

#### Inherited from

`PixiContainer._getGlobalBoundsRecursive`

***

### addChild()

> **addChild**\<`U`\>(...`children`): `U`\[`0`\]

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:864

Adds one or more children to the container.
The children will be rendered as part of this container's display list.

#### Type Parameters

##### U

`U` *extends* `C`[]

#### Parameters

##### children

...`U`

The Container(s) to add to the container

#### Returns

`U`\[`0`\]

The first child that was added

#### Example

```ts
// Add a single child
container.addChild(sprite);

// Add multiple children
container.addChild(background, player, foreground);

// Add with type checking
const sprite = container.addChild<Sprite>(new Sprite(texture));
sprite.tint = 'red';
```

#### See

 - [Container#removeChild](#removechild) For removing children
 - [Container#addChildAt](#addchildat) For adding at specific index

#### Inherited from

`PixiContainer.addChild`

***

### addChildAt()

> **addChildAt**\<`U`\>(`child`, `index`): `U`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:161

Adds a child to the container at a specified index. If the index is out of bounds an error will be thrown.
If the child is already in this container, it will be moved to the specified index.

When moving a child within the **same** container, `childAdded` and `added` events are
**not** emitted because the parent-child relationship hasn't changed. Events only fire when
a child is added from a different parent (or from no parent).

#### Type Parameters

##### U

`U` *extends* [`ContainerChild`](../type-aliases/ContainerChild.md)

#### Parameters

##### child

`U`

The child to add

##### index

`number`

The index where the child will be placed

#### Returns

`U`

The child that was added

#### Example

```ts
// Add at specific index
container.addChildAt(sprite, 0); // Add to front

// Move existing child (no events emitted)
const index = container.children.length - 1;
container.addChildAt(existingChild, index); // Move to back

// With error handling
try {
    container.addChildAt(sprite, 1000);
} catch (e) {
    console.warn('Index out of bounds');
}
```

#### Throws

If index is out of bounds

#### See

 - [Container#addChild](#addchild) For adding to the end
 - [Container#setChildIndex](#setchildindex) For moving existing children

#### Inherited from

`PixiContainer.addChildAt`

***

### addEventListener()

#### Call Signature

> **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:1094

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

`AddListenerOptions`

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

`PixiContainer.addEventListener`

#### Call Signature

> **addEventListener**(`type`, `listener`, `options?`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:1095

##### Parameters

###### type

`string`

###### listener

`EventListenerOrEventListenerObject`

###### options?

`AddListenerOptions`

##### Returns

`void`

##### Inherited from

`PixiContainer.addEventListener`

***

### addListener()

> **addListener**\<`T`\>(`event`, `fn`, `context?`): `this`

Defined in: node\_modules/.bun/eventemitter3@5.0.4/node\_modules/eventemitter3/index.d.ts:45

#### Type Parameters

##### T

`T` *extends* keyof AnyEvent \| keyof ContainerEvents\<C\>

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

`PixiContainer.addListener`

***

### collectRenderables()

> **collectRenderables**(`instructionSet`, `renderer`, `currentLayer`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/collectRenderablesMixin.d.ts:21

**`Internal`**

Collects all renderables from the container and its children, adding them to the instruction set.
This method decides whether to use a simple or advanced collection method based on the container's properties.

#### Parameters

##### instructionSet

`InstructionSet`

The set of instructions to which the renderables will be added.

##### renderer

`Renderer`

The renderer responsible for rendering the scene.

##### currentLayer

`RenderLayer`

The current render layer being processed.

#### Returns

`void`

#### Inherited from

`PixiContainer.collectRenderables`

***

### collectRenderablesSimple()

> **collectRenderablesSimple**(`instructionSet`, `renderer`, `currentLayer`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/collectRenderablesMixin.d.ts:30

**`Internal`**

Collects renderables using a simple method, suitable for containers marked as simple.
This method iterates over the container's children and adds their renderables to the instruction set.

#### Parameters

##### instructionSet

`InstructionSet`

The set of instructions to which the renderables will be added.

##### renderer

`Renderer`

The renderer responsible for rendering the scene.

##### currentLayer

`RenderLayer`

The current render layer being processed.

#### Returns

`void`

#### Inherited from

`PixiContainer.collectRenderablesSimple`

***

### collectRenderablesWithEffects()

> **collectRenderablesWithEffects**(`instructionSet`, `renderer`, `currentLayer`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/collectRenderablesMixin.d.ts:39

**`Internal`**

Collects renderables using an advanced method, suitable for containers with complex processing needs.
This method handles additional effects and transformations that may be applied to the renderables.

#### Parameters

##### instructionSet

`InstructionSet`

The set of instructions to which the renderables will be added.

##### renderer

`Renderer`

The renderer responsible for rendering the scene.

##### currentLayer

`RenderLayer`

The current render layer being processed.

#### Returns

`void`

#### Inherited from

`PixiContainer.collectRenderablesWithEffects`

***

### destroy()

> **destroy**(`options?`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:1343

Removes all internal references and listeners as well as removes children from the display list.
Do not use a Container after calling `destroy`.

#### Parameters

##### options?

`DestroyOptions`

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

`PixiContainer.destroy`

***

### disableRenderGroup()

> **disableRenderGroup**(): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:906

This will disable the render group for this container.

#### Returns

`void`

#### Advanced

#### Inherited from

`PixiContainer.disableRenderGroup`

***

### dispatchEvent()

> **dispatchEvent**(`e`): `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:1116

Dispatch the event on this Container using the event's EventBoundary.

The target of the event is set to `this` and the `defaultPrevented` flag is cleared before dispatch.

#### Parameters

##### e

[`FederatedEvent`](../interfaces/FederatedEvent.md)

The event to dispatch.

#### Returns

`boolean`

Whether the [preventDefault](../interfaces/FederatedEvent.md#preventdefault)() method was not invoked.

#### Example

```ts
// Reuse a click event!
button.dispatchEvent(clickEvent);
```

#### Inherited from

`PixiContainer.dispatchEvent`

***

### emit()

> **emit**\<`T`\>(`event`, ...`args`): `boolean`

Defined in: node\_modules/.bun/eventemitter3@5.0.4/node\_modules/eventemitter3/index.d.ts:32

Calls each of the listeners registered for a given event.

#### Type Parameters

##### T

`T` *extends* keyof AnyEvent \| keyof ContainerEvents\<C\>

#### Parameters

##### event

`T`

##### args

...`ArgumentMap`\<`ContainerEvents`\<`C`\> & `AnyEvent`\>\[`Extract`\<`T`, keyof AnyEvent \| keyof ContainerEvents\<C\>\>\]

#### Returns

`boolean`

#### Inherited from

`PixiContainer.emit`

***

### enableRenderGroup()

> **enableRenderGroup**(): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:901

Calling this enables a render group for this container.
This means it will be rendered as a separate set of instructions.
The transform of the container will also be handled on the GPU rather than the CPU.

#### Returns

`void`

#### Advanced

#### Inherited from

`PixiContainer.enableRenderGroup`

***

### eventNames()

> **eventNames**(): (keyof AnyEvent \| keyof ContainerEvents\<C\>)[]

Defined in: node\_modules/.bun/eventemitter3@5.0.4/node\_modules/eventemitter3/index.d.ts:15

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

(keyof AnyEvent \| keyof ContainerEvents\<C\>)[]

#### Inherited from

`PixiContainer.eventNames`

***

### getBounds()

> **getBounds**(`skipUpdate?`, `bounds?`): `Bounds`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/measureMixin.d.ts:88

Calculates and returns the (world) bounds of the display object as a Rectangle.
Takes into account transforms and child bounds.

#### Parameters

##### skipUpdate?

`boolean`

Setting to `true` will stop the transforms of the scene graph from
 being updated. This means the calculation returned MAY be out of date BUT will give you a
 nice performance boost.

##### bounds?

`Bounds`

Optional bounds to store the result of the bounds calculation

#### Returns

`Bounds`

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

 - [Container#getLocalBounds](VideoSprite.md#getlocalbounds) For untransformed bounds
 - Bounds For bounds properties

#### Inherited from

`PixiContainer.getBounds`

***

### getChildAt()

> **getChildAt**\<`U`\>(`index`): `U`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:85

Returns the child at the specified index.

#### Type Parameters

##### U

`U` *extends* [`ContainerChild`](../type-aliases/ContainerChild.md)

#### Parameters

##### index

`number`

The index to get the child from

#### Returns

`U`

The child at the given index

#### Example

```ts
// Get first child
const first = container.getChildAt(0);

// Type-safe access
const sprite = container.getChildAt<Sprite>(1);

// With error handling
try {
    const child = container.getChildAt(10);
} catch (e) {
    console.warn('Index out of bounds');
}
```

#### Throws

If index is out of bounds

#### See

 - [Container#children](#children) For direct array access
 - [Container#getChildByLabel](#getchildbylabel) For name-based lookup

#### Inherited from

`PixiContainer.getChildAt`

***

### getChildByLabel()

> **getChildByLabel**(`label`, `deep?`): `Container`\<`ContainerChild`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/findMixin.d.ts:53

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

`Container`\<`ContainerChild`\> \| `null`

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

 - [Container#getChildrenByLabel](#getchildrenbylabel) For finding all matches
 - [Container#label](VideoSprite.md#label) For setting labels

#### Inherited from

`PixiContainer.getChildByLabel`

***

### ~~getChildByName()~~

> **getChildByName**(`label`, `deep?`): `Container`\<`ContainerChild`\> \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/findMixin.d.ts:32

#### Parameters

##### label

`string` \| `RegExp`

Instance name.

##### deep?

`boolean`

Whether to search recursively

#### Returns

`Container`\<`ContainerChild`\> \| `null`

The child with the specified name.

#### Deprecated

since 8.0.0

#### See

Container#getChildByLabel

#### Inherited from

`PixiContainer.getChildByName`

***

### getChildIndex()

> **getChildIndex**(`child`): `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:130

Returns the index position of a child Container instance.

#### Parameters

##### child

`C`

The Container instance to identify

#### Returns

`number`

The index position of the child container

#### Example

```ts
// Basic index lookup
const index = container.getChildIndex(sprite);
console.log(`Sprite is at index ${index}`);

// With error handling
try {
    const index = container.getChildIndex(sprite);
} catch (e) {
    console.warn('Child not found in container');
}
```

#### Throws

If child is not in this container

#### See

 - [Container#setChildIndex](#setchildindex) For changing index
 - [Container#children](#children) For direct array access

#### Inherited from

`PixiContainer.getChildIndex`

***

### getChildrenByLabel()

> **getChildrenByLabel**(`label`, `deep?`, `out?`): `Container`\<`ContainerChild`\>[]

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/findMixin.d.ts:74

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

`Container`\<`ContainerChild`\>[]

Optional array to store matching children in

#### Returns

`Container`\<`ContainerChild`\>[]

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

 - [Container#getChildByLabel](#getchildbylabel) For finding first match
 - [Container#label](VideoSprite.md#label) For setting labels

#### Inherited from

`PixiContainer.getChildrenByLabel`

***

### getFastGlobalBounds()

> **getFastGlobalBounds**(`factorRenderLayers?`, `bounds?`): `Bounds`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/getFastGlobalBoundsMixin.d.ts:23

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

`Bounds`

The output bounds object to store the result. If not provided, a new one is created.

#### Returns

`Bounds`

The computed bounds.

#### Advanced

#### Inherited from

`PixiContainer.getFastGlobalBounds`

***

### getGlobalAlpha()

> **getGlobalAlpha**(`skipUpdate?`): `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/getGlobalMixin.d.ts:35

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

`PixiContainer.getGlobalAlpha`

***

### getGlobalPosition()

> **getGlobalPosition**(`point?`, `skipUpdate?`): `Point`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/toLocalGlobalMixin.d.ts:36

Returns the global position of the container, taking into account the container hierarchy.

#### Parameters

##### point?

`Point`

The optional point to write the global value to

##### skipUpdate?

`boolean`

Should we skip the update transform

#### Returns

`Point`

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

 - [Container#toGlobal](VideoSprite.md#toglobal) For converting specific points
 - [Container#toLocal](VideoSprite.md#tolocal) For converting to local space

#### Inherited from

`PixiContainer.getGlobalPosition`

***

### getGlobalTint()

> **getGlobalTint**(`skipUpdate?`): `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/getGlobalMixin.d.ts:72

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

`PixiContainer.getGlobalTint`

***

### getGlobalTransform()

> **getGlobalTransform**(`matrix?`, `skipUpdate?`): `Matrix`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/getGlobalMixin.d.ts:56

Returns the global transform matrix of the container within the scene.

#### Parameters

##### matrix?

`Matrix`

Optional matrix to store the result. If not provided, a new Matrix will be created.

##### skipUpdate?

`boolean`

Performance optimization flag:
  - If false (default): Recalculates the entire transform chain for accuracy
  - If true: Uses cached worldTransform from the last render pass for better performance

#### Returns

`Matrix`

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

`PixiContainer.getGlobalTransform`

***

### getLocalBounds()

> **getLocalBounds**(): `Bounds`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/measureMixin.d.ts:58

Retrieves the local bounds of the container as a Bounds object.
Uses cached values when possible for better performance.

#### Returns

`Bounds`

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

 - [Container#getBounds](VideoSprite.md#getbounds) For world space bounds
 - Bounds For bounds properties

#### Inherited from

`PixiContainer.getLocalBounds`

***

### getSize()

> **getSize**(`out?`): `Size`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:1136

Retrieves the size of the container as a [Size]Size object.

This is faster than get the width and height separately.

#### Parameters

##### out?

`Size`

Optional object to store the size in.

#### Returns

`Size`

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

`PixiContainer.getSize`

***

### importChildren()

> `protected` **importChildren**(`value`): `Promise`\<`void`\>

Defined in: [src/canvas/components/Container.ts:83](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L83)

#### Parameters

##### value

`Memory`

#### Returns

`Promise`\<`void`\>

***

### listenerCount()

> **listenerCount**(`event`): `number`

Defined in: node\_modules/.bun/eventemitter3@5.0.4/node\_modules/eventemitter3/index.d.ts:27

Return the number of listeners listening to a given event.

#### Parameters

##### event

keyof AnyEvent \| keyof ContainerEvents\<C\>

#### Returns

`number`

#### Inherited from

`PixiContainer.listenerCount`

***

### listeners()

> **listeners**\<`T`\>(`event`): ((...`args`) => `void`)[]

Defined in: node\_modules/.bun/eventemitter3@5.0.4/node\_modules/eventemitter3/index.d.ts:20

Return the listeners registered for a given event.

#### Type Parameters

##### T

`T` *extends* keyof AnyEvent \| keyof ContainerEvents\<C\>

#### Parameters

##### event

`T`

#### Returns

((...`args`) => `void`)[]

#### Inherited from

`PixiContainer.listeners`

***

### off()

> **off**\<`T`\>(`event`, `fn?`, `context?`, `once?`): `this`

Defined in: node\_modules/.bun/eventemitter3@5.0.4/node\_modules/eventemitter3/index.d.ts:69

#### Type Parameters

##### T

`T` *extends* keyof AnyEvent \| keyof ContainerEvents\<C\>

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

`PixiContainer.off`

***

### on()

> **on**\<`T`\>(`event`, `fn`, `context?`): `this`

Defined in: [src/canvas/components/Container.ts:96](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L96)

Add a listener for a given event.

#### Type Parameters

##### T

`T` *extends* `symbol` \| `object` & `string` \| keyof ContainerEvents\<C\>

#### Parameters

##### event

`T`

##### fn

(...`args`) => `void`

##### context?

`any`

#### Returns

`this`

#### Implementation of

[`ListenerExtension`](../interfaces/ListenerExtension.md).[`on`](../interfaces/ListenerExtension.md#on)

#### Overrides

`PixiContainer.on`

***

### once()

> **once**\<`T`\>(`event`, `fn`, `context?`): `this`

Defined in: node\_modules/.bun/eventemitter3@5.0.4/node\_modules/eventemitter3/index.d.ts:54

Add a one-time listener for a given event.

#### Type Parameters

##### T

`T` *extends* keyof AnyEvent \| keyof ContainerEvents\<C\>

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

`PixiContainer.once`

***

### reloadAnchor()

> `protected` **reloadAnchor**(): `void`

Defined in: [src/canvas/components/Container.ts:134](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L134)

#### Returns

`void`

***

### reloadPosition()

> `protected` **reloadPosition**(): `void`

Defined in: [src/canvas/components/Container.ts:288](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L288)

#### Returns

`void`

***

### removeAllListeners()

> **removeAllListeners**(`event?`): `this`

Defined in: node\_modules/.bun/eventemitter3@5.0.4/node\_modules/eventemitter3/index.d.ts:79

Remove all listeners, or those of the specified event.

#### Parameters

##### event?

keyof AnyEvent \| keyof ContainerEvents\<C\>

#### Returns

`this`

#### Inherited from

`PixiContainer.removeAllListeners`

***

### removeChild()

> **removeChild**\<`U`\>(...`children`): `U`\[`0`\]

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:885

Removes one or more children from the container.
When removing multiple children, events will be triggered for each child in sequence.

#### Type Parameters

##### U

`U` *extends* `C`[]

#### Parameters

##### children

...`U`

The Container(s) to remove

#### Returns

`U`\[`0`\]

The first child that was removed

#### Example

```ts
// Remove a single child
const removed = container.removeChild(sprite);

// Remove multiple children
const bg = container.removeChild(background, player, userInterface);

// Remove with type checking
const sprite = container.removeChild<Sprite>(childSprite);
sprite.texture = newTexture;
```

#### See

 - [Container#addChild](#addchild) For adding children
 - [Container#removeChildren](#removechildren) For removing multiple children

#### Inherited from

`PixiContainer.removeChild`

***

### removeChildAt()

> **removeChildAt**\<`U`\>(`index`): `U`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:61

Removes a child from the specified index position.

#### Type Parameters

##### U

`U` *extends* [`ContainerChild`](../type-aliases/ContainerChild.md)

#### Parameters

##### index

`number`

The index to remove the child from

#### Returns

`U`

The child that was removed

#### Example

```ts
// Remove first child
const removed = container.removeChildAt(0);

// type safe access
const sprite = container.removeChildAt<Sprite>(1);

// With error handling
try {
    const child = container.removeChildAt(10);
} catch (e) {
    console.warn('Index out of bounds');
}
```

#### Throws

If index is out of bounds

#### See

 - [Container#removeChild](#removechild) For removing specific children
 - [Container#removeChildren](#removechildren) For removing multiple children

#### Inherited from

`PixiContainer.removeChildAt`

***

### removeChildren()

> **removeChildren**(`beginIndex?`, `endIndex?`): `C`[]

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:37

Removes all children from this container that are within the begin and end indexes.

#### Parameters

##### beginIndex?

`number`

The beginning position

##### endIndex?

`number`

The exclusive ending position. Default is container size

#### Returns

`C`[]

List of removed children

#### Example

```ts
// Remove all children
container.removeChildren();

// Remove first 3 children
const removed = container.removeChildren(0, 3);
console.log('Removed:', removed.length); // 3

// Remove children from index 2 onwards
container.removeChildren(2);

// Remove specific range
const middle = container.removeChildren(1, 4);
```

#### Throws

If begin/end indexes are invalid

#### See

 - [Container#addChild](#addchild) For adding children
 - [Container#removeChild](#removechild) For removing specific children

#### Inherited from

`PixiContainer.removeChildren`

***

### removeEventListener()

#### Call Signature

> **removeEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:1104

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

`RemoveListenerOptions`

The original listener options.
This is required to deregister a capture phase listener.

##### Returns

`void`

##### Inherited from

`PixiContainer.removeEventListener`

#### Call Signature

> **removeEventListener**(`type`, `listener`, `options?`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:1105

##### Parameters

###### type

`string`

###### listener

`EventListenerOrEventListenerObject`

###### options?

`RemoveListenerOptions`

##### Returns

`void`

##### Inherited from

`PixiContainer.removeEventListener`

***

### removeFromParent()

> **removeFromParent**(): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:203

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

 - [Container#addChild](#addchild) For adding to a new parent
 - [Container#removeChild](#removechild) For parent removing children

#### Inherited from

`PixiContainer.removeFromParent`

***

### removeListener()

> **removeListener**\<`T`\>(`event`, `fn?`, `context?`, `once?`): `this`

Defined in: node\_modules/.bun/eventemitter3@5.0.4/node\_modules/eventemitter3/index.d.ts:63

Remove the listeners of a given event.

#### Type Parameters

##### T

`T` *extends* keyof AnyEvent \| keyof ContainerEvents\<C\>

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

`PixiContainer.removeListener`

***

### reparentChild()

> **reparentChild**\<`U`\>(...`child`): `U`\[`0`\]

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:224

Reparent a child or multiple children to this container while preserving their world transform.
This ensures that the visual position and rotation of the children remain the same even when changing parents.

#### Type Parameters

##### U

`U` *extends* `C`[]

#### Parameters

##### child

...`U`

The child or children to reparent

#### Returns

`U`\[`0`\]

The first child that was reparented

#### Example

```ts
// Basic reparenting
const sprite = new Sprite(texture);
oldContainer.addChild(sprite);
// Move to new parent, keeping visual position
newContainer.reparentChild(sprite);

// Reparent multiple children
const batch = [sprite1, sprite2, sprite3];
newContainer.reparentChild(...batch);
```

#### See

 - [Container#reparentChildAt](#reparentchildat) For index-specific reparenting
 - [Container#addChild](#addchild) For simple parenting

#### Inherited from

`PixiContainer.reparentChild`

***

### reparentChildAt()

> **reparentChildAt**\<`U`\>(`child`, `index`): `U`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:243

Reparent the child to this container at the specified index while preserving its world transform.
This ensures that the visual position and rotation of the child remain the same even when changing parents.

#### Type Parameters

##### U

`U` *extends* [`ContainerChild`](../type-aliases/ContainerChild.md)

#### Parameters

##### child

`U`

The child to reparent

##### index

`number`

The index to reparent the child to

#### Returns

`U`

The reparented child

#### Example

```ts
// Basic index-specific reparenting
const sprite = new Sprite(texture);
oldContainer.addChild(sprite);
// Move to new parent at index 0 (front)
newContainer.reparentChildAt(sprite, 0);
```

#### Throws

If index is out of bounds

#### See

 - [Container#reparentChild](#reparentchild) For appending reparented children
 - [Container#addChildAt](#addchildat) For simple indexed parenting

#### Inherited from

`PixiContainer.reparentChildAt`

***

### replaceChild()

> **replaceChild**\<`U`, `T`\>(`oldChild`, `newChild`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:249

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

`PixiContainer.replaceChild`

***

### setChildIndex()

> **setChildIndex**(`child`, `index`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:108

Changes the position of an existing child in the container.

#### Parameters

##### child

`C`

The child Container instance to reposition

##### index

`number`

The resulting index number for the child

#### Returns

`void`

#### Example

```ts
// Basic index change
container.setChildIndex(sprite, 0); // Move to front
container.setChildIndex(sprite, container.children.length - 1); // Move to back

// With error handling
try {
    container.setChildIndex(sprite, 5);
} catch (e) {
    console.warn('Invalid index or child not found');
}
```

#### Throws

If index is out of bounds

#### Throws

If child is not in container

#### See

 - [Container#getChildIndex](#getchildindex) For getting current index
 - [Container#swapChildren](#swapchildren) For swapping positions

#### Inherited from

`PixiContainer.setChildIndex`

***

### setFromMatrix()

> **setFromMatrix**(`matrix`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:1223

Updates the local transform properties by decomposing the given matrix.
Extracts position, scale, rotation, and skew from a transformation matrix.

#### Parameters

##### matrix

`Matrix`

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

 - [Container#updateTransform](#updatetransform) For property-based updates
 - Matrix#decompose For matrix decomposition details

#### Inherited from

`PixiContainer.setFromMatrix`

***

### setMask()

> **setMask**(`options`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/effectsMixin.d.ts:229

Used to set mask and control mask options on a display object.
Allows for more detailed control over masking behavior compared to the mask property.

#### Parameters

##### options

`Partial`\<`MaskOptionsAndMask`\>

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

 - [Container#mask](VideoSprite.md#mask) For simple masking
 - MaskOptionsAndMask For full options API
 - MaskOptions#channel For channel selection

#### Inherited from

`PixiContainer.setMask`

***

### setMemory()

> **setMemory**(`value`): `Promise`\<`void`\>

Defined in: [src/canvas/components/Container.ts:77](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/components/Container.ts#L77)

This method set the memory of the canvas element.

#### Parameters

##### value

`Memory`

#### Returns

`Promise`\<`void`\>

#### Throws

when the method is not overridden in the subclass.

#### Implementation of

[`CanvasBaseItem`](CanvasBaseItem.md).[`setMemory`](CanvasBaseItem.md#setmemory)

***

### setSize()

> **setSize**(`value`, `height?`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:1151

Sets the size of the container to the specified width and height.
This is more efficient than setting width and height separately as it only recalculates bounds once.

#### Parameters

##### value

`number` \| `Optional`\<`Size`, `"height"`\>

This can be either a number or a [Size]Size object.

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

`PixiContainer.setSize`

***

### swapChildren()

> **swapChildren**\<`U`\>(`child`, `child2`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:187

Swaps the position of 2 Containers within this container.

#### Type Parameters

##### U

`U` *extends* [`ContainerChild`](../type-aliases/ContainerChild.md)

#### Parameters

##### child

`U`

First container to swap

##### child2

`U`

Second container to swap

#### Returns

`void`

#### Example

```ts
// Basic swap
container.swapChildren(sprite1, sprite2);

// With error handling
try {
    container.swapChildren(sprite1, sprite2);
} catch (e) {
    console.warn('One or both children not found in container');
}
```

#### Remarks

- Updates render groups
- No effect if same child
- Triggers container changes
- Common in z-ordering

#### Throws

If either child is not in container

#### See

 - [Container#setChildIndex](#setchildindex) For direct index placement
 - [Container#getChildIndex](#getchildindex) For getting current positions

#### Inherited from

`PixiContainer.swapChildren`

***

### toGlobal()

> **toGlobal**\<`P`\>(`position`, `point?`, `skipUpdate?`): `P`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/toLocalGlobalMixin.d.ts:64

Calculates the global position of a point relative to this container.
Takes into account the container hierarchy and transforms.

#### Type Parameters

##### P

`P` *extends* `PointData` = `Point`

#### Parameters

##### position

`PointData`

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

 - [Container#toLocal](VideoSprite.md#tolocal) For reverse conversion
 - [Container#getGlobalPosition](VideoSprite.md#getglobalposition) For container position

#### Inherited from

`PixiContainer.toGlobal`

***

### toLocal()

> **toLocal**\<`P`\>(`position`, `from?`, `point?`, `skipUpdate?`): `P`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/toLocalGlobalMixin.d.ts:100

Calculates the local position of the container relative to another point.
Converts coordinates from any coordinate space to this container's local coordinate space.

#### Type Parameters

##### P

`P` *extends* `PointData` = `Point`

#### Parameters

##### position

`PointData`

The world origin to calculate from

##### from?

`Container`\<`ContainerChild`\>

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

 - [Container#toGlobal](VideoSprite.md#toglobal) For reverse conversion
 - [Container#getGlobalPosition](VideoSprite.md#getglobalposition) For container position

#### Inherited from

`PixiContainer.toLocal`

***

### updateLocalTransform()

> **updateLocalTransform**(): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:1225

Updates the local transform.

#### Returns

`void`

#### Inherited from

`PixiContainer.updateLocalTransform`

***

### updateTransform()

> **updateTransform**(`opts`): `this`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:1195

Updates the transform properties of the container.
Allows partial updates of transform properties for optimized manipulation.

#### Parameters

##### opts

`Partial`\<`UpdateTransformOptions`\>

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

 - [Container#setFromMatrix](#setfrommatrix) For matrix-based transforms
 - [Container#position](../interfaces/CanvasBaseInterface.md#position) For direct position access

#### Inherited from

`PixiContainer.updateTransform`

***

### ~~mixin()~~

> `static` **mixin**(`source`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:605

Mixes all enumerable properties and methods from a source object to Container.

#### Parameters

##### source

`Dict`\<`any`\>

The source of properties and methods to mix in.

#### Returns

`void`

#### Deprecated

since 8.8.0

#### Inherited from

`PixiContainer.mixin`
