[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / SplitBitmapText

# Class: SplitBitmapText

Defined in: node\_modules/pixi.js/lib/scene/text-split/SplitBitmapText.d.ts:134

**`Experimental`**

A container that splits text into individually manipulatable segments (lines, words, and characters)
for advanced text effects and animations.
Converts each segment into a separate BitmapText object.

## Examples

```ts
const text = new SplitBitmapText({
  text: "Hello World",
  style: { fontSize: 24 },
  // Origin points for transformations (0-1 range)
  lineAnchor: 0.5,  // Center of each line
  wordAnchor: { x: 0, y: 0.5 },  // Left-center of each word
  charAnchor: { x: 0.5, y: 1 },  // Bottom-center of each character
  autoSplit: true  // Auto-update segments on text/style changes
});
```

Features:
- Hierarchical text segmentation (lines → words → characters)
- Independent transformation origins for each segment level
- Automatic or manual segment updates

```ts
// Character fade-in sequence
text.chars.forEach((char, i) => {
  gsap.from(char, {
    alpha: 0,
    delay: i * 0.1
  });
});

// Word scale animation
text.words.forEach((word, i) => {
  gsap.to(word.scale, {
    x: 1.2, y: 1.2,
    yoyo: true,
    repeat: -1,
    delay: i * 0.2
  });
});

// Line slide-in effect
text.lines.forEach((line, i) => {
  gsap.from(line, {
    x: -200,
    delay: i * 0.3
  });
});
```

Configuration Options:
- `text`: The string to render and segment
- `style`: TextStyle instance or configuration object
- `autoSplit`: Automatically update segments on changes (default: true)
- `lineAnchor`: Transform origin for lines (default: 0)
- `wordAnchor`: Transform origin for words (default: 0)
- `charAnchor`: Transform origin for characters (default: 0)

> [!NOTE] Anchor points are normalized (0-1):
> - 0,0: Top-left
> - 0.5,0.5: Center
> - 1,1: Bottom-right

> [!WARNING] Limitations
> - Character spacing may differ slightly from standard text due to browser
>   kerning being lost when characters are separated

## Standard

## Extends

- [`AbstractSplitText`](AbstractSplitText.md)\<[`BitmapText`](BitmapText.md)\>

## Constructors

### Constructor

> **new SplitBitmapText**(`config`): `SplitBitmapText`

Defined in: node\_modules/pixi.js/lib/scene/text-split/SplitBitmapText.d.ts:149

**`Experimental`**

#### Parameters

##### config

[`SplitBitmapTextOptions`](../interfaces/SplitBitmapTextOptions.md)

#### Returns

`SplitBitmapText`

#### Overrides

[`AbstractSplitText`](AbstractSplitText.md).[`constructor`](AbstractSplitText.md#constructor)

## Properties

### \_\_devtoolIgnore?

> `optional` **\_\_devtoolIgnore?**: `boolean`

Defined in: node\_modules/@pixi/devtools/global.d.ts:35

**`Experimental`**

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`__devtoolIgnore`](AbstractSplitText.md#__devtoolignore)

***

### \_\_devtoolIgnoreChildren?

> `optional` **\_\_devtoolIgnoreChildren?**: `string`

Defined in: node\_modules/@pixi/devtools/global.d.ts:36

**`Experimental`**

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`__devtoolIgnoreChildren`](AbstractSplitText.md#__devtoolignorechildren)

***

### \_\_devtoolLocked?

> `optional` **\_\_devtoolLocked?**: `boolean`

Defined in: node\_modules/@pixi/devtools/global.d.ts:37

**`Experimental`**

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`__devtoolLocked`](AbstractSplitText.md#__devtoollocked)

***

### \_autoSplit

> `protected` **\_autoSplit**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/text-split/AbstractSplitText.d.ts:227

**`Experimental`**

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`_autoSplit`](AbstractSplitText.md#_autosplit)

***

### \_canReuseChars

> `protected` **\_canReuseChars**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/text-split/AbstractSplitText.d.ts:230

**`Experimental`**

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`_canReuseChars`](AbstractSplitText.md#_canreusechars)

***

### \_charAnchor

> `protected` **\_charAnchor**: `number` \| [`PointData`](../interfaces/PointData.md)

Defined in: node\_modules/pixi.js/lib/scene/text-split/AbstractSplitText.d.ts:226

**`Experimental`**

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`_charAnchor`](AbstractSplitText.md#_charanchor)

***

### \_cx

> **\_cx**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:751

**`Internal`**

The X-coordinate value of the normalized local X axis,
the first column of the local transformation matrix without a scale.

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`_cx`](AbstractSplitText.md#_cx)

***

### \_cy

> **\_cy**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:763

**`Internal`**

The X-coordinate value of the normalized local Y axis,
the second column of the local transformation matrix without a scale.

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`_cy`](AbstractSplitText.md#_cy)

***

### \_dirty

> `protected` **\_dirty**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/text-split/AbstractSplitText.d.ts:229

**`Experimental`**

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`_dirty`](AbstractSplitText.md#_dirty)

***

### \_lineAnchor

> `protected` **\_lineAnchor**: `number` \| [`PointData`](../interfaces/PointData.md)

Defined in: node\_modules/pixi.js/lib/scene/text-split/AbstractSplitText.d.ts:224

**`Experimental`**

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`_lineAnchor`](AbstractSplitText.md#_lineanchor)

***

### \_originalText

> `protected` **\_originalText**: `string`

Defined in: node\_modules/pixi.js/lib/scene/text-split/AbstractSplitText.d.ts:223

**`Experimental`**

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`_originalText`](AbstractSplitText.md#_originaltext)

***

### \_pivot

> **\_pivot**: [`ObservablePoint`](ObservablePoint.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:734

**`Internal`**

The pivot point of the container that it rotates around.

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`_pivot`](AbstractSplitText.md#_pivot)

***

### \_position

> **\_position**: [`ObservablePoint`](ObservablePoint.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:724

**`Internal`**

The coordinate of the object relative to the local coordinates of the parent.

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`_position`](AbstractSplitText.md#_position)

***

### \_scale

> **\_scale**: [`ObservablePoint`](ObservablePoint.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:729

**`Internal`**

The scale factor of the object.

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`_scale`](AbstractSplitText.md#_scale)

***

### \_skew

> **\_skew**: [`ObservablePoint`](ObservablePoint.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:745

**`Internal`**

The skew amount, on the x and y axis.

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`_skew`](AbstractSplitText.md#_skew)

***

### \_style

> `protected` **\_style**: [`TextStyle`](TextStyle.md)

Defined in: node\_modules/pixi.js/lib/scene/text-split/AbstractSplitText.d.ts:228

**`Experimental`**

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`_style`](AbstractSplitText.md#_style)

***

### \_sx

> **\_sx**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:757

**`Internal`**

The Y-coordinate value of the normalized local X axis,
the first column of the local transformation matrix without a scale.

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`_sx`](AbstractSplitText.md#_sx)

***

### \_sy

> **\_sy**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:769

**`Internal`**

The Y-coordinate value of the normalized local Y axis,
the second column of the local transformation matrix without a scale.

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`_sy`](AbstractSplitText.md#_sy)

***

### \_wordAnchor

> `protected` **\_wordAnchor**: `number` \| [`PointData`](../interfaces/PointData.md)

Defined in: node\_modules/pixi.js/lib/scene/text-split/AbstractSplitText.d.ts:225

**`Experimental`**

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`_wordAnchor`](AbstractSplitText.md#_wordanchor)

***

### \_zIndex

> **\_zIndex**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/sortMixin.d.ts:60

**`Internal`**

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`_zIndex`](AbstractSplitText.md#_zindex)

***

### accessible?

> `optional` **accessible?**: `boolean`

Defined in: node\_modules/pixi.js/lib/accessibility/accessibilityTarget.d.ts:31

**`Experimental`**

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

**`Experimental`**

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

**`Experimental`**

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

**`Experimental`**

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

**`Experimental`**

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

**`Experimental`**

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

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`allowChildren`](AbstractSplitText.md#allowchildren)

***

### boundsArea

> **boundsArea**: [`Rectangle`](Rectangle.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:815

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`boundsArea`](AbstractSplitText.md#boundsarea)

***

### ~~cacheAsBitmap~~

> **cacheAsBitmap**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/cacheAsTextureMixin.d.ts:61

**`Experimental`**

Legacy property for backwards compatibility with PixiJS v7 and below.
Use `cacheAsTexture` instead.

#### Deprecated

since 8.0.0

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`cacheAsBitmap`](AbstractSplitText.md#cacheasbitmap)

***

### cacheAsTexture

> **cacheAsTexture**: (`val`) => `void`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/cacheAsTextureMixin.d.ts:45

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`cacheAsTexture`](AbstractSplitText.md#cacheastexture)

***

### chars

> **chars**: [`BitmapText`](BitmapText.md)[]

Defined in: node\_modules/pixi.js/lib/scene/text-split/AbstractSplitText.d.ts:188

**`Experimental`**

Individual character segments of the text.

#### Example

```ts
// Fade in characters sequentially
text.chars.forEach((char, i) => {
  char.alpha = 0;
  gsap.to(char, {
    alpha: 1,
    delay: i * 0.1
  });
});
```

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`chars`](AbstractSplitText.md#chars)

***

### children

> `readonly` **children**: [`ContainerChild`](../type-aliases/ContainerChild.md)[]

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:639

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`children`](AbstractSplitText.md#children)

***

### cullable?

> `optional` **cullable?**: `boolean`

Defined in: node\_modules/pixi.js/lib/culling/cullingMixin.d.ts:69

**`Experimental`**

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

**`Experimental`**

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

**`Experimental`**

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

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`cursor`](AbstractSplitText.md#cursor)

***

### depthOfChildModified

> **depthOfChildModified**: () => `void`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/sortMixin.d.ts:74

**`Internal`**

#### Returns

`void`

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`depthOfChildModified`](AbstractSplitText.md#depthofchildmodified)

***

### destroyed

> **destroyed**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:719

**`Experimental`**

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

[Container#destroy](Container.md#destroy) For destroying objects

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`destroyed`](AbstractSplitText.md#destroyed)

***

### effects?

> `optional` **effects?**: [`Effect`](../interfaces/Effect.md)[]

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/effectsMixin.d.ts:183

**`Experimental`**

todo Needs docs

#### Advanced

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`effects`](AbstractSplitText.md#effects)

***

### eventMode?

> `optional` **eventMode?**: [`EventMode`](../type-aliases/EventMode.md)

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:225

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`eventMode`](AbstractSplitText.md#eventmode)

***

### filterArea?

> `optional` **filterArea?**: [`Rectangle`](Rectangle.md)

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/effectsMixin.d.ts:178

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`filterArea`](AbstractSplitText.md#filterarea)

***

### globalDisplayStatus

> **globalDisplayStatus**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:798

**`Internal`**

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`globalDisplayStatus`](AbstractSplitText.md#globaldisplaystatus)

***

### groupAlpha

> **groupAlpha**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:780

**`Internal`**

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`groupAlpha`](AbstractSplitText.md#groupalpha)

***

### groupBlendMode

> **groupBlendMode**: [`BLEND_MODES`](../type-aliases/BLEND_MODES.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:788

**`Internal`**

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`groupBlendMode`](AbstractSplitText.md#groupblendmode)

***

### groupColor

> **groupColor**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:782

**`Internal`**

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`groupColor`](AbstractSplitText.md#groupcolor)

***

### groupColorAlpha

> **groupColorAlpha**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:784

**`Internal`**

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`groupColorAlpha`](AbstractSplitText.md#groupcoloralpha)

***

### groupTransform

> `readonly` **groupTransform**: [`Matrix`](Matrix.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:705

**`Experimental`**

The group transform is a transform relative to the render group it belongs too.
If this container is render group then this will be an identity matrix. other wise it
will be the same as the relativeGroupTransform.
Use this value when actually rendering things to the screen

#### Advanced

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`groupTransform`](AbstractSplitText.md#grouptransform)

***

### hitArea?

> `optional` **hitArea?**: [`IHitArea`](../interfaces/IHitArea.md) \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:297

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`hitArea`](AbstractSplitText.md#hitarea)

***

### interactive?

> `optional` **interactive?**: `boolean`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:238

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`interactive`](AbstractSplitText.md#interactive)

***

### interactiveChildren?

> `optional` **interactiveChildren?**: `boolean`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:261

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`interactiveChildren`](AbstractSplitText.md#interactivechildren)

***

### isCachedAsTexture

> `readonly` **isCachedAsTexture**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/cacheAsTextureMixin.d.ts:75

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`isCachedAsTexture`](AbstractSplitText.md#iscachedastexture)

***

### isInteractive

> **isInteractive**: () => `boolean`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:1040

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`isInteractive`](AbstractSplitText.md#isinteractive)

***

### label

> **label**: `string`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/findMixin.d.ts:8

**`Experimental`**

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

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:829

**`Internal`**

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`layerParentId`](AbstractSplitText.md#layerparentid)

***

### lines

> **lines**: [`Container`](Container.md)\<[`ContainerChild`](../type-aliases/ContainerChild.md)\>[]

Defined in: node\_modules/pixi.js/lib/scene/text-split/AbstractSplitText.d.ts:222

**`Experimental`**

Line segments of the text, each containing one or more words.

#### Example

```ts
// Stagger line entrance animations
text.lines.forEach((line, i) => {
  line.x = -200;
  gsap.to(line, {
    x: 0,
    duration: 0.5,
    delay: i * 0.2,
    ease: 'back.out'
  });
});
```

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`lines`](AbstractSplitText.md#lines)

***

### localAlpha

> **localAlpha**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:778

**`Internal`**

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`localAlpha`](AbstractSplitText.md#localalpha)

***

### localBlendMode

> **localBlendMode**: [`BLEND_MODES`](../type-aliases/BLEND_MODES.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:786

**`Internal`**

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`localBlendMode`](AbstractSplitText.md#localblendmode)

***

### localColor

> **localColor**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:776

**`Internal`**

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`localColor`](AbstractSplitText.md#localcolor)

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

[`AbstractSplitText`](AbstractSplitText.md).[`localDisplayStatus`](AbstractSplitText.md#localdisplaystatus)

***

### localTransform

> `readonly` **localTransform**: [`Matrix`](Matrix.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:688

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`localTransform`](AbstractSplitText.md#localtransform)

***

### mask

> **mask**: [`Mask`](../type-aliases/Mask.md)

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/effectsMixin.d.ts:254

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`mask`](AbstractSplitText.md#mask)

***

### ~~name~~

> **name**: `string`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/findMixin.d.ts:24

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`name`](AbstractSplitText.md#name)

***

### onclick?

> `optional` **onclick?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:317

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`onclick`](AbstractSplitText.md#onclick)

***

### onglobalmousemove?

> `optional` **onglobalmousemove?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:430

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`onglobalmousemove`](AbstractSplitText.md#onglobalmousemove)

***

### onglobalpointermove?

> `optional` **onglobalpointermove?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:637

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`onglobalpointermove`](AbstractSplitText.md#onglobalpointermove)

***

### onglobaltouchmove?

> `optional` **onglobaltouchmove?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:947

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`onglobaltouchmove`](AbstractSplitText.md#onglobaltouchmove)

***

### onmousedown?

> `optional` **onmousedown?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:339

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`onmousedown`](AbstractSplitText.md#onmousedown)

***

### onmouseenter?

> `optional` **onmouseenter?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:359

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`onmouseenter`](AbstractSplitText.md#onmouseenter)

***

### onmouseleave?

> `optional` **onmouseleave?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:379

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`onmouseleave`](AbstractSplitText.md#onmouseleave)

***

### onmousemove?

> `optional` **onmousemove?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:401

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`onmousemove`](AbstractSplitText.md#onmousemove)

***

### onmouseout?

> `optional` **onmouseout?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:450

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`onmouseout`](AbstractSplitText.md#onmouseout)

***

### onmouseover?

> `optional` **onmouseover?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:470

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`onmouseover`](AbstractSplitText.md#onmouseover)

***

### onmouseup?

> `optional` **onmouseup?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:490

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`onmouseup`](AbstractSplitText.md#onmouseup)

***

### onmouseupoutside?

> `optional` **onmouseupoutside?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:511

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`onmouseupoutside`](AbstractSplitText.md#onmouseupoutside)

***

### onpointercancel?

> `optional` **onpointercancel?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:531

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`onpointercancel`](AbstractSplitText.md#onpointercancel)

***

### onpointerdown?

> `optional` **onpointerdown?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:551

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`onpointerdown`](AbstractSplitText.md#onpointerdown)

***

### onpointerenter?

> `optional` **onpointerenter?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:571

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`onpointerenter`](AbstractSplitText.md#onpointerenter)

***

### onpointerleave?

> `optional` **onpointerleave?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:590

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`onpointerleave`](AbstractSplitText.md#onpointerleave)

***

### onpointermove?

> `optional` **onpointermove?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:610

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`onpointermove`](AbstractSplitText.md#onpointermove)

***

### onpointerout?

> `optional` **onpointerout?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:657

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`onpointerout`](AbstractSplitText.md#onpointerout)

***

### onpointerover?

> `optional` **onpointerover?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:677

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`onpointerover`](AbstractSplitText.md#onpointerover)

***

### onpointertap?

> `optional` **onpointertap?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:697

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`onpointertap`](AbstractSplitText.md#onpointertap)

***

### onpointerup?

> `optional` **onpointerup?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:717

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`onpointerup`](AbstractSplitText.md#onpointerup)

***

### onpointerupoutside?

> `optional` **onpointerupoutside?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:738

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`onpointerupoutside`](AbstractSplitText.md#onpointerupoutside)

***

### onRender

> **onRender**: ((`renderer`) => `void`) \| `null`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/onRenderMixin.d.ts:25

**`Experimental`**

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

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`onrightclick`](AbstractSplitText.md#onrightclick)

***

### onrightdown?

> `optional` **onrightdown?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:778

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`onrightdown`](AbstractSplitText.md#onrightdown)

***

### onrightup?

> `optional` **onrightup?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:798

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`onrightup`](AbstractSplitText.md#onrightup)

***

### onrightupoutside?

> `optional` **onrightupoutside?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:819

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`onrightupoutside`](AbstractSplitText.md#onrightupoutside)

***

### ontap?

> `optional` **ontap?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:839

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`ontap`](AbstractSplitText.md#ontap)

***

### ontouchcancel?

> `optional` **ontouchcancel?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:859

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`ontouchcancel`](AbstractSplitText.md#ontouchcancel)

***

### ontouchend?

> `optional` **ontouchend?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:879

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`ontouchend`](AbstractSplitText.md#ontouchend)

***

### ontouchendoutside?

> `optional` **ontouchendoutside?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:900

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`ontouchendoutside`](AbstractSplitText.md#ontouchendoutside)

***

### ontouchmove?

> `optional` **ontouchmove?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:920

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`ontouchmove`](AbstractSplitText.md#ontouchmove)

***

### ontouchstart?

> `optional` **ontouchstart?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedPointerEvent`](FederatedPointerEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:967

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`ontouchstart`](AbstractSplitText.md#ontouchstart)

***

### onwheel?

> `optional` **onwheel?**: [`FederatedEventHandler`](../type-aliases/FederatedEventHandler.md)\<[`FederatedWheelEvent`](FederatedWheelEvent.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:989

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`onwheel`](AbstractSplitText.md#onwheel)

***

### parent

> `readonly` **parent**: [`Container`](Container.md)\<[`ContainerChild`](../type-aliases/ContainerChild.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:659

**`Experimental`**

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

 - [Container#addChild](Container.md#addchild) For adding to a parent
 - [Container#removeChild](Container.md#removechild) For removing from parent

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`parent`](AbstractSplitText.md#parent)

***

### parentRenderLayer

> `readonly` **parentRenderLayer**: [`RenderLayer`](RenderLayer.md) \| `null`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:672

**`Experimental`**

The RenderLayer this container belongs to, if any.
If it belongs to a RenderLayer, it will be rendered from the RenderLayer's position in the scene.

#### Advanced

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`parentRenderLayer`](AbstractSplitText.md#parentrenderlayer)

***

### relativeGroupTransform

> `readonly` **relativeGroupTransform**: [`Matrix`](Matrix.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:696

**`Experimental`**

The relative group transform is a transform relative to the render group it belongs too. It will include all parent
transforms and up to the render group (think of it as kind of like a stage - but the stage can be nested).
If this container is is self a render group matrix will be relative to its parent render group

#### Advanced

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`relativeGroupTransform`](AbstractSplitText.md#relativegrouptransform)

***

### renderPipeId

> `readonly` **renderPipeId**: `string`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:800

**`Internal`**

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`renderPipeId`](AbstractSplitText.md#renderpipeid)

***

### sortableChildren

> **sortableChildren**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/sortMixin.d.ts:48

**`Experimental`**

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

[`VideoSpriteMemory`](../../index/interfaces/VideoSpriteMemory.md).[`sortableChildren`](../../index/interfaces/VideoSpriteMemory.md#sortablechildren)

***

### sortChildren

> **sortChildren**: () => `void`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/sortMixin.d.ts:72

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`sortChildren`](AbstractSplitText.md#sortchildren)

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

### tabIndex?

> `optional` **tabIndex?**: `number`

Defined in: node\_modules/pixi.js/lib/accessibility/accessibilityTarget.d.ts:72

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`uid`](AbstractSplitText.md#uid)

***

### updateCacheTexture

> **updateCacheTexture**: () => `void`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/cacheAsTextureMixin.d.ts:55

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`updateCacheTexture`](AbstractSplitText.md#updatecachetexture)

***

### updateTick

> **updateTick**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:674

**`Internal`**

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`updateTick`](AbstractSplitText.md#updatetick)

***

### words

> **words**: [`Container`](Container.md)\<[`ContainerChild`](../type-aliases/ContainerChild.md)\>[]

Defined in: node\_modules/pixi.js/lib/scene/text-split/AbstractSplitText.d.ts:205

**`Experimental`**

Word segments of the text, each containing one or more characters.

#### Example

```ts
// Scale words on hover
text.words.forEach(word => {
  word.interactive = true;
  word.on('pointerover', () => {
    gsap.to(word.scale, { x: 1.2, y: 1.2 });
  });
  word.on('pointerout', () => {
    gsap.to(word.scale, { x: 1, y: 1 });
  });
});
```

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`words`](AbstractSplitText.md#words)

***

### zIndex

> **zIndex**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/sortMixin.d.ts:24

**`Experimental`**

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

> `static` **defaultOptions**: `Partial`\<[`SplitBitmapTextOptions`](../interfaces/SplitBitmapTextOptions.md)\>

Defined in: node\_modules/pixi.js/lib/scene/text-split/SplitBitmapText.d.ts:148

**`Experimental`**

Default configuration options for SplitBitmapText instances.

#### Example

```ts
// Override defaults globally
SplitBitmapText.defaultOptions = {
  autoSplit: false,
  lineAnchor: 0.5,  // Center alignment
  wordAnchor: { x: 0, y: 0.5 },  // Left-center
  charAnchor: { x: 0.5, y: 1 }   // Bottom-center
};
```

***

### prefixed

> `static` **prefixed**: `string` \| `boolean`

Defined in: node\_modules/eventemitter3/index.d.ts:9

**`Experimental`**

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`prefixed`](AbstractSplitText.md#prefixed)

## Accessors

### alpha

#### Get Signature

> **get** **alpha**(): `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1246

**`Experimental`**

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

**`Experimental`**

##### Parameters

###### value

`number`

##### Returns

`void`

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`alpha`](AbstractSplitText.md#alpha)

***

### angle

#### Get Signature

> **get** **angle**(): `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1008

**`Experimental`**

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

**`Experimental`**

##### Parameters

###### value

`number`

##### Returns

`void`

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`angle`](AbstractSplitText.md#angle)

***

### blendMode

#### Get Signature

> **get** **blendMode**(): [`BLEND_MODES`](../type-aliases/BLEND_MODES.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1289

**`Experimental`**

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

**`Experimental`**

##### Parameters

###### value

[`BLEND_MODES`](../type-aliases/BLEND_MODES.md)

##### Returns

`void`

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`blendMode`](AbstractSplitText.md#blendmode)

***

### charAnchor

#### Get Signature

> **get** **charAnchor**(): `number` \| [`PointData`](../interfaces/PointData.md)

Defined in: node\_modules/pixi.js/lib/scene/text-split/AbstractSplitText.d.ts:340

**`Experimental`**

Gets or sets the transform anchor for character segments.
The anchor point determines the center of rotation and scaling for each character.

##### Examples

```ts
// Center each character
text.charAnchor = 0.5;

// Rotate from top-center
text.charAnchor = { x: 0.5, y: 0 };

// Scale from bottom-right
text.charAnchor = { x: 1, y: 1 };
```

```ts
// Rotate characters around their centers
text.charAnchor = 0.5;
text.chars.forEach((char, i) => {
  gsap.to(char, {
    rotation: Math.PI * 2,
    duration: 1,
    delay: i * 0.1,
    repeat: -1
  });
});
```

##### Returns

`number` \| [`PointData`](../interfaces/PointData.md)

#### Set Signature

> **set** **charAnchor**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/text-split/AbstractSplitText.d.ts:341

**`Experimental`**

##### Parameters

###### value

`number` \| [`PointData`](../interfaces/PointData.md)

##### Returns

`void`

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`charAnchor`](AbstractSplitText.md#charanchor)

***

### filters

#### Get Signature

> **get** **filters**(): readonly [`Filter`](Filter.md)[]

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/effectsMixin.d.ts:277

**`Experimental`**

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

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`filters`](AbstractSplitText.md#filters)

***

### height

#### Get Signature

> **get** **height**(): `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1117

**`Experimental`**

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

**`Experimental`**

##### Parameters

###### value

`number`

##### Returns

`void`

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`height`](AbstractSplitText.md#height)

***

### isRenderable

#### Get Signature

> **get** **isRenderable**(): `boolean`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1329

**`Experimental`**

Whether or not the object should be rendered.

##### Advanced

##### Returns

`boolean`

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`isRenderable`](AbstractSplitText.md#isrenderable)

***

### isRenderGroup

#### Get Signature

> **get** **isRenderGroup**(): `boolean`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:894

**`Experimental`**

Returns true if this container is a render group.
This means that it will be rendered as a separate pass, with its own set of instructions

##### Advanced

##### Returns

`boolean`

#### Set Signature

> **set** **isRenderGroup**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:888

**`Experimental`**

##### Parameters

###### value

`boolean`

##### Returns

`void`

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`isRenderGroup`](AbstractSplitText.md#isrendergroup)

***

### lineAnchor

#### Get Signature

> **get** **lineAnchor**(): `number` \| [`PointData`](../interfaces/PointData.md)

Defined in: node\_modules/pixi.js/lib/scene/text-split/AbstractSplitText.d.ts:290

**`Experimental`**

Gets or sets the transform anchor for line segments.
The anchor point determines the center of rotation and scaling for each line.

##### Example

```ts
// Center rotation/scaling
text.lineAnchor = 0.5;

// Rotate/scale from top-right corner
text.lineAnchor = { x: 1, y: 0 };

// Custom anchor point
text.lineAnchor = {
  x: 0.2, // 20% from left
  y: 0.8  // 80% from top
};
```

##### Returns

`number` \| [`PointData`](../interfaces/PointData.md)

#### Set Signature

> **set** **lineAnchor**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/text-split/AbstractSplitText.d.ts:291

**`Experimental`**

##### Parameters

###### value

`number` \| [`PointData`](../interfaces/PointData.md)

##### Returns

`void`

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`lineAnchor`](AbstractSplitText.md#lineanchor)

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

**`Experimental`**

##### Parameters

###### value

`number` \| [`PointData`](../interfaces/PointData.md)

##### Returns

`void`

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`origin`](AbstractSplitText.md#origin)

***

### pivot

#### Get Signature

> **get** **pivot**(): [`ObservablePoint`](ObservablePoint.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1023

**`Experimental`**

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

**`Experimental`**

##### Parameters

###### value

`number` \| [`PointData`](../interfaces/PointData.md)

##### Returns

`void`

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`pivot`](AbstractSplitText.md#pivot)

***

### position

#### Get Signature

> **get** **position**(): [`ObservablePoint`](ObservablePoint.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:959

**`Experimental`**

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

**`Experimental`**

##### Parameters

###### value

[`PointData`](../interfaces/PointData.md)

##### Returns

`void`

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`position`](AbstractSplitText.md#position)

***

### renderable

#### Get Signature

> **get** **renderable**(): `boolean`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1323

**`Experimental`**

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

**`Experimental`**

##### Parameters

###### value

`boolean`

##### Returns

`void`

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`renderable`](AbstractSplitText.md#renderable)

***

### rotation

#### Get Signature

> **get** **rotation**(): `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:984

**`Experimental`**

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

**`Experimental`**

##### Parameters

###### value

`number`

##### Returns

`void`

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`rotation`](AbstractSplitText.md#rotation)

***

### scale

#### Get Signature

> **get** **scale**(): [`ObservablePoint`](ObservablePoint.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1071

**`Experimental`**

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

**`Experimental`**

##### Parameters

###### value

`string` \| `number` \| [`PointData`](../interfaces/PointData.md)

##### Returns

`void`

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`scale`](AbstractSplitText.md#scale)

***

### skew

#### Get Signature

> **get** **skew**(): [`ObservablePoint`](ObservablePoint.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1054

**`Experimental`**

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

**`Experimental`**

##### Parameters

###### value

[`PointData`](../interfaces/PointData.md)

##### Returns

`void`

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`skew`](AbstractSplitText.md#skew)

***

### style

#### Get Signature

> **get** **style**(): [`TextStyle`](TextStyle.md)

Defined in: node\_modules/pixi.js/lib/scene/text-split/AbstractSplitText.d.ts:342

**`Experimental`**

##### Returns

[`TextStyle`](TextStyle.md)

#### Set Signature

> **set** **style**(`style`): `void`

Defined in: node\_modules/pixi.js/lib/scene/text-split/AbstractSplitText.d.ts:371

**`Experimental`**

The style configuration for the text.
Can be a TextStyle instance or a configuration object.

##### Example

```ts
const text = new Text({
    text: 'Styled Text',
    style: {
        fontSize: 24,
        fill: 0xff1010, // Red color
        fontFamily: 'Arial',
        align: 'center', // Center alignment
        stroke: { color: '#4a1850', width: 5 }, // Purple stroke
        dropShadow: {
            color: '#000000', // Black shadow
            blur: 4, // Shadow blur
            distance: 6 // Shadow distance
        }
    }
});
// Update style dynamically
text.style = {
    fontSize: 30, // Change font size
    fill: 0x00ff00, // Change color to green
    align: 'right', // Change alignment to right
    stroke: { color: '#000000', width: 2 }, // Add black stroke
}

##### Parameters

###### style

[`TextStyle`](TextStyle.md) \| [`TextStyleOptions`](../interfaces/TextStyleOptions.md) \| `Partial`\<[`TextStyle`](TextStyle.md)\>

##### Returns

`void`

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`style`](AbstractSplitText.md#style)

***

### text

#### Get Signature

> **get** **text**(): `string`

Defined in: node\_modules/pixi.js/lib/scene/text-split/AbstractSplitText.d.ts:249

**`Experimental`**

##### Returns

`string`

#### Set Signature

> **set** **text**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/text-split/AbstractSplitText.d.ts:270

**`Experimental`**

Gets or sets the text content.
Setting new text triggers splitting if autoSplit is true.
> [!NOTE] Setting this frequently can have a performance impact, especially with large texts and canvas text.

##### Example

```ts
const text = new SplitText({
  text: 'Original',
  autoSplit: true
});

// Auto-splits on change
text.text = 'Updated Content';

// Manual update
text.autoSplit = false;
text.text = 'Manual Update';
text.split();
```

##### Parameters

###### value

`string`

##### Returns

`void`

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`text`](AbstractSplitText.md#text)

***

### tint

#### Get Signature

> **get** **tint**(): `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1268

**`Experimental`**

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

**`Experimental`**

##### Parameters

###### value

[`ColorSource`](../type-aliases/ColorSource.md)

##### Returns

`void`

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`tint`](AbstractSplitText.md#tint)

***

### visible

#### Get Signature

> **get** **visible**(): `boolean`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1303

**`Experimental`**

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

**`Experimental`**

##### Parameters

###### value

`boolean`

##### Returns

`void`

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`visible`](AbstractSplitText.md#visible)

***

### width

#### Get Signature

> **get** **width**(): `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1102

**`Experimental`**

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

**`Experimental`**

##### Parameters

###### value

`number`

##### Returns

`void`

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`width`](AbstractSplitText.md#width)

***

### wordAnchor

#### Get Signature

> **get** **wordAnchor**(): `number` \| [`PointData`](../interfaces/PointData.md)

Defined in: node\_modules/pixi.js/lib/scene/text-split/AbstractSplitText.d.ts:310

**`Experimental`**

Gets or sets the transform anchor for word segments.
The anchor point determines the center of rotation and scaling for each word.

##### Example

```ts
// Center each word
text.wordAnchor = 0.5;

// Scale from bottom-left
text.wordAnchor = { x: 0, y: 1 };

// Rotate around custom point
text.wordAnchor = {
  x: 0.75,  // 75% from left
  y: 0.5    // Middle vertically
};
```

##### Returns

`number` \| [`PointData`](../interfaces/PointData.md)

#### Set Signature

> **set** **wordAnchor**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/text-split/AbstractSplitText.d.ts:311

**`Experimental`**

##### Parameters

###### value

`number` \| [`PointData`](../interfaces/PointData.md)

##### Returns

`void`

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`wordAnchor`](AbstractSplitText.md#wordanchor)

***

### worldTransform

#### Get Signature

> **get** **worldTransform**(): [`Matrix`](Matrix.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:922

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`worldTransform`](AbstractSplitText.md#worldtransform)

***

### x

#### Get Signature

> **get** **x**(): `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:933

**`Experimental`**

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

**`Experimental`**

##### Parameters

###### value

`number`

##### Returns

`void`

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`x`](AbstractSplitText.md#x)

***

### y

#### Get Signature

> **get** **y**(): `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:945

**`Experimental`**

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

**`Experimental`**

##### Parameters

###### value

`number`

##### Returns

`void`

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`y`](AbstractSplitText.md#y)

## Methods

### \_getGlobalBoundsRecursive()

> **\_getGlobalBoundsRecursive**(`factorRenderLayers`, `bounds`, `currentLayer`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/getFastGlobalBoundsMixin.d.ts:32

**`Internal`**

Recursively calculates the global bounds for the container and its children.
This method is used internally by getFastGlobalBounds to traverse the scene graph.

#### Parameters

##### factorRenderLayers

`boolean`

A flag indicating whether to consider render layers in the calculation.

##### bounds

[`Bounds`](Bounds.md)

The bounds object to update with the calculated values.

##### currentLayer

[`RenderLayer`](RenderLayer.md)

The current render layer being processed.

#### Returns

`void`

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`_getGlobalBoundsRecursive`](AbstractSplitText.md#_getglobalboundsrecursive)

***

### addChild()

> **addChild**\<`U`\>(...`children`): `U`\[`0`\]

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:864

**`Experimental`**

Adds one or more children to the container.
The children will be rendered as part of this container's display list.

#### Type Parameters

##### U

`U` *extends* [`ContainerChild`](../type-aliases/ContainerChild.md)[]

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

 - [Container#removeChild](Container.md#removechild) For removing children
 - [Container#addChildAt](Container.md#addchildat) For adding at specific index

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`addChild`](AbstractSplitText.md#addchild)

***

### addChildAt()

> **addChildAt**\<`U`\>(`child`, `index`): `U`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:161

**`Experimental`**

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

 - [Container#addChild](Container.md#addchild) For adding to the end
 - [Container#setChildIndex](Container.md#setchildindex) For moving existing children

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`addChildAt`](AbstractSplitText.md#addchildat)

***

### addEventListener()

#### Call Signature

> **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:1072

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`addEventListener`](AbstractSplitText.md#addeventlistener)

#### Call Signature

> **addEventListener**(`type`, `listener`, `options?`): `void`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:1073

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`addEventListener`](AbstractSplitText.md#addeventlistener)

***

### addListener()

> **addListener**\<`T`\>(`event`, `fn`, `context?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:45

**`Experimental`**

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

`AbstractSplitText.addListener`

***

### collectRenderables()

> **collectRenderables**(`instructionSet`, `renderer`, `currentLayer`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/collectRenderablesMixin.d.ts:21

**`Internal`**

Collects all renderables from the container and its children, adding them to the instruction set.
This method decides whether to use a simple or advanced collection method based on the container's properties.

#### Parameters

##### instructionSet

[`InstructionSet`](InstructionSet.md)

The set of instructions to which the renderables will be added.

##### renderer

[`Renderer`](../type-aliases/Renderer.md)

The renderer responsible for rendering the scene.

##### currentLayer

[`RenderLayer`](RenderLayer.md)

The current render layer being processed.

#### Returns

`void`

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`collectRenderables`](AbstractSplitText.md#collectrenderables)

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

[`RenderLayer`](RenderLayer.md)

The current render layer being processed.

#### Returns

`void`

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`collectRenderablesSimple`](AbstractSplitText.md#collectrenderablessimple)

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

[`RenderLayer`](RenderLayer.md)

The current render layer being processed.

#### Returns

`void`

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`collectRenderablesWithEffects`](AbstractSplitText.md#collectrenderableswitheffects)

***

### destroy()

> **destroy**(`options?`): `void`

Defined in: node\_modules/pixi.js/lib/scene/text-split/AbstractSplitText.d.ts:396

**`Experimental`**

Destroys the SplitText instance and all its resources.
Cleans up all segment arrays, event listeners, and optionally the text style.

#### Parameters

##### options?

[`DestroyOptions`](../type-aliases/DestroyOptions.md)

Destroy configuration options

#### Returns

`void`

#### Example

```ts
// Clean up everything
text.destroy({ children: true, texture: true, style: true });

// Remove from parent but keep style
text.destroy({ children: true, style: false });
```

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`destroy`](AbstractSplitText.md#destroy)

***

### disableRenderGroup()

> **disableRenderGroup**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:906

**`Experimental`**

This will disable the render group for this container.

#### Returns

`void`

#### Advanced

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`disableRenderGroup`](AbstractSplitText.md#disablerendergroup)

***

### dispatchEvent()

> **dispatchEvent**(`e`): `boolean`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:1094

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`dispatchEvent`](AbstractSplitText.md#dispatchevent)

***

### emit()

> **emit**\<`T`\>(`event`, ...`args`): `boolean`

Defined in: node\_modules/eventemitter3/index.d.ts:32

**`Experimental`**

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

`AbstractSplitText.emit`

***

### enableRenderGroup()

> **enableRenderGroup**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:901

**`Experimental`**

Calling this enables a render group for this container.
This means it will be rendered as a separate set of instructions.
The transform of the container will also be handled on the GPU rather than the CPU.

#### Returns

`void`

#### Advanced

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`enableRenderGroup`](AbstractSplitText.md#enablerendergroup)

***

### eventNames()

> **eventNames**(): (keyof ContainerEvents\<ContainerChild\> \| keyof AnyEvent)[]

Defined in: node\_modules/eventemitter3/index.d.ts:15

**`Experimental`**

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

(keyof ContainerEvents\<ContainerChild\> \| keyof AnyEvent)[]

#### Inherited from

`AbstractSplitText.eventNames`

***

### getBounds()

> **getBounds**(`skipUpdate?`, `bounds?`): [`Bounds`](Bounds.md)

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/measureMixin.d.ts:88

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`getBounds`](AbstractSplitText.md#getbounds)

***

### getChildAt()

> **getChildAt**\<`U`\>(`index`): `U`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:85

**`Experimental`**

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

 - [Container#children](Container.md#children) For direct array access
 - [Container#getChildByLabel](Container.md#getchildbylabel) For name-based lookup

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`getChildAt`](AbstractSplitText.md#getchildat)

***

### getChildByLabel()

> **getChildByLabel**(`label`, `deep?`): [`Container`](Container.md)\<[`ContainerChild`](../type-aliases/ContainerChild.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/findMixin.d.ts:53

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`getChildByLabel`](AbstractSplitText.md#getchildbylabel)

***

### ~~getChildByName()~~

> **getChildByName**(`label`, `deep?`): [`Container`](Container.md)\<[`ContainerChild`](../type-aliases/ContainerChild.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/findMixin.d.ts:32

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`getChildByName`](AbstractSplitText.md#getchildbyname)

***

### getChildIndex()

> **getChildIndex**(`child`): `number`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:130

**`Experimental`**

Returns the index position of a child Container instance.

#### Parameters

##### child

[`ContainerChild`](../type-aliases/ContainerChild.md)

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

 - [Container#setChildIndex](Container.md#setchildindex) For changing index
 - [Container#children](Container.md#children) For direct array access

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`getChildIndex`](AbstractSplitText.md#getchildindex)

***

### getChildrenByLabel()

> **getChildrenByLabel**(`label`, `deep?`, `out?`): [`Container`](Container.md)\<[`ContainerChild`](../type-aliases/ContainerChild.md)\>[]

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/findMixin.d.ts:74

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`getChildrenByLabel`](AbstractSplitText.md#getchildrenbylabel)

***

### getFastGlobalBounds()

> **getFastGlobalBounds**(`factorRenderLayers?`, `bounds?`): [`Bounds`](Bounds.md)

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/getFastGlobalBoundsMixin.d.ts:23

**`Experimental`**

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

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`getFastGlobalBounds`](AbstractSplitText.md#getfastglobalbounds)

***

### getGlobalAlpha()

> **getGlobalAlpha**(`skipUpdate?`): `number`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/getGlobalMixin.d.ts:35

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`getGlobalAlpha`](AbstractSplitText.md#getglobalalpha)

***

### getGlobalPosition()

> **getGlobalPosition**(`point?`, `skipUpdate?`): [`Point`](Point.md)

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/toLocalGlobalMixin.d.ts:36

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`getGlobalPosition`](AbstractSplitText.md#getglobalposition)

***

### getGlobalTint()

> **getGlobalTint**(`skipUpdate?`): `number`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/getGlobalMixin.d.ts:72

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`getGlobalTint`](AbstractSplitText.md#getglobaltint)

***

### getGlobalTransform()

> **getGlobalTransform**(`matrix?`, `skipUpdate?`): [`Matrix`](Matrix.md)

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/getGlobalMixin.d.ts:56

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`getGlobalTransform`](AbstractSplitText.md#getglobaltransform)

***

### getLocalBounds()

> **getLocalBounds**(): [`Bounds`](Bounds.md)

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/measureMixin.d.ts:58

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`getLocalBounds`](AbstractSplitText.md#getlocalbounds)

***

### getSize()

> **getSize**(`out?`): [`Size`](../interfaces/Size.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1136

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`getSize`](AbstractSplitText.md#getsize)

***

### listenerCount()

> **listenerCount**(`event`): `number`

Defined in: node\_modules/eventemitter3/index.d.ts:27

**`Experimental`**

Return the number of listeners listening to a given event.

#### Parameters

##### event

keyof ContainerEvents\<ContainerChild\> \| keyof AnyEvent

#### Returns

`number`

#### Inherited from

`AbstractSplitText.listenerCount`

***

### listeners()

> **listeners**\<`T`\>(`event`): (...`args`) => `void`[]

Defined in: node\_modules/eventemitter3/index.d.ts:20

**`Experimental`**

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

`AbstractSplitText.listeners`

***

### off()

> **off**\<`T`\>(`event`, `fn?`, `context?`, `once?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:69

**`Experimental`**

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

`AbstractSplitText.off`

***

### on()

> **on**\<`T`\>(`event`, `fn`, `context?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:40

**`Experimental`**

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

`AbstractSplitText.on`

***

### once()

> **once**\<`T`\>(`event`, `fn`, `context?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:54

**`Experimental`**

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

`AbstractSplitText.once`

***

### onTextUpdate()

> `protected` **onTextUpdate**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/text-split/AbstractSplitText.d.ts:382

**`Experimental`**

#### Returns

`void`

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`onTextUpdate`](AbstractSplitText.md#ontextupdate)

***

### removeAllListeners()

> **removeAllListeners**(`event?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:79

**`Experimental`**

Remove all listeners, or those of the specified event.

#### Parameters

##### event?

keyof ContainerEvents\<ContainerChild\> \| keyof AnyEvent

#### Returns

`this`

#### Inherited from

`AbstractSplitText.removeAllListeners`

***

### removeChild()

> **removeChild**\<`U`\>(...`children`): `U`\[`0`\]

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:885

**`Experimental`**

Removes one or more children from the container.
When removing multiple children, events will be triggered for each child in sequence.

#### Type Parameters

##### U

`U` *extends* [`ContainerChild`](../type-aliases/ContainerChild.md)[]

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

 - [Container#addChild](Container.md#addchild) For adding children
 - [Container#removeChildren](Container.md#removechildren) For removing multiple children

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`removeChild`](AbstractSplitText.md#removechild)

***

### removeChildAt()

> **removeChildAt**\<`U`\>(`index`): `U`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:61

**`Experimental`**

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

 - [Container#removeChild](Container.md#removechild) For removing specific children
 - [Container#removeChildren](Container.md#removechildren) For removing multiple children

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`removeChildAt`](AbstractSplitText.md#removechildat)

***

### removeChildren()

> **removeChildren**(`beginIndex?`, `endIndex?`): [`ContainerChild`](../type-aliases/ContainerChild.md)[]

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:37

**`Experimental`**

Removes all children from this container that are within the begin and end indexes.

#### Parameters

##### beginIndex?

`number`

The beginning position

##### endIndex?

`number`

The ending position. Default is container size

#### Returns

[`ContainerChild`](../type-aliases/ContainerChild.md)[]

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

 - [Container#addChild](Container.md#addchild) For adding children
 - [Container#removeChild](Container.md#removechild) For removing specific children

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`removeChildren`](AbstractSplitText.md#removechildren)

***

### removeEventListener()

#### Call Signature

> **removeEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:1082

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`removeEventListener`](AbstractSplitText.md#removeeventlistener)

#### Call Signature

> **removeEventListener**(`type`, `listener`, `options?`): `void`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:1083

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`removeEventListener`](AbstractSplitText.md#removeeventlistener)

***

### removeFromParent()

> **removeFromParent**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:203

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`removeFromParent`](AbstractSplitText.md#removefromparent)

***

### removeListener()

> **removeListener**\<`T`\>(`event`, `fn?`, `context?`, `once?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:63

**`Experimental`**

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

`AbstractSplitText.removeListener`

***

### reparentChild()

> **reparentChild**\<`U`\>(...`child`): `U`\[`0`\]

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:224

**`Experimental`**

Reparent a child or multiple children to this container while preserving their world transform.
This ensures that the visual position and rotation of the children remain the same even when changing parents.

#### Type Parameters

##### U

`U` *extends* [`ContainerChild`](../type-aliases/ContainerChild.md)[]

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

 - [Container#reparentChildAt](Container.md#reparentchildat) For index-specific reparenting
 - [Container#addChild](Container.md#addchild) For simple parenting

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`reparentChild`](AbstractSplitText.md#reparentchild)

***

### reparentChildAt()

> **reparentChildAt**\<`U`\>(`child`, `index`): `U`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:243

**`Experimental`**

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

 - [Container#reparentChild](Container.md#reparentchild) For appending reparented children
 - [Container#addChildAt](Container.md#addchildat) For simple indexed parenting

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`reparentChildAt`](AbstractSplitText.md#reparentchildat)

***

### replaceChild()

> **replaceChild**\<`U`, `T`\>(`oldChild`, `newChild`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:249

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`replaceChild`](AbstractSplitText.md#replacechild)

***

### setChildIndex()

> **setChildIndex**(`child`, `index`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:108

**`Experimental`**

Changes the position of an existing child in the container.

#### Parameters

##### child

[`ContainerChild`](../type-aliases/ContainerChild.md)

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

 - [Container#getChildIndex](Container.md#getchildindex) For getting current index
 - [Container#swapChildren](Container.md#swapchildren) For swapping positions

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`setChildIndex`](AbstractSplitText.md#setchildindex)

***

### setFromMatrix()

> **setFromMatrix**(`matrix`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1223

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`setFromMatrix`](AbstractSplitText.md#setfrommatrix)

***

### setMask()

> **setMask**(`options`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/effectsMixin.d.ts:229

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`setMask`](AbstractSplitText.md#setmask)

***

### setSize()

> **setSize**(`value`, `height?`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1151

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`setSize`](AbstractSplitText.md#setsize)

***

### split()

> **split**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/text-split/AbstractSplitText.d.ts:248

**`Experimental`**

Splits the text into lines, words, and characters.
Call this manually when autoSplit is false.

#### Returns

`void`

#### Example

```ts
const text = new SplitText({
  text: 'Manual Update',
  autoSplit: false
});

text.text = 'New Content';
text.style = { fontSize: 32 };
text.split(); // Apply changes
```

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`split`](AbstractSplitText.md#split)

***

### splitFn()

> `protected` **splitFn**(): [`TextSplitOutput`](../interfaces/TextSplitOutput.md)\<[`BitmapText`](BitmapText.md)\>

Defined in: node\_modules/pixi.js/lib/scene/text-split/SplitBitmapText.d.ts:174

**`Experimental`**

#### Returns

[`TextSplitOutput`](../interfaces/TextSplitOutput.md)\<[`BitmapText`](BitmapText.md)\>

#### Overrides

[`AbstractSplitText`](AbstractSplitText.md).[`splitFn`](AbstractSplitText.md#splitfn)

***

### styleChanged()

> **styleChanged**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/text-split/AbstractSplitText.d.ts:381

**`Experimental`**

Used to notify the text that the style has changed.
This will re-split the text and re-apply the style.

#### Returns

`void`

#### Example

```ts
text.style.fontSize = 32;
text.styleChanged();
```

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`styleChanged`](AbstractSplitText.md#stylechanged)

***

### swapChildren()

> **swapChildren**\<`U`\>(`child`, `child2`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:187

**`Experimental`**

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

 - [Container#setChildIndex](Container.md#setchildindex) For direct index placement
 - [Container#getChildIndex](Container.md#getchildindex) For getting current positions

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`swapChildren`](AbstractSplitText.md#swapchildren)

***

### toGlobal()

> **toGlobal**\<`P`\>(`position`, `point?`, `skipUpdate?`): `P`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/toLocalGlobalMixin.d.ts:64

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`toGlobal`](AbstractSplitText.md#toglobal)

***

### toLocal()

> **toLocal**\<`P`\>(`position`, `from?`, `point?`, `skipUpdate?`): `P`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/toLocalGlobalMixin.d.ts:100

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`toLocal`](AbstractSplitText.md#tolocal)

***

### updateLocalTransform()

> **updateLocalTransform**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1225

**`Experimental`**

Updates the local transform.

#### Returns

`void`

#### Inherited from

[`AbstractSplitText`](AbstractSplitText.md).[`updateLocalTransform`](AbstractSplitText.md#updatelocaltransform)

***

### updateTransform()

> **updateTransform**(`opts`): `this`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1195

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`updateTransform`](AbstractSplitText.md#updatetransform)

***

### from()

> `static` **from**(`text`, `options?`): `SplitBitmapText`

Defined in: node\_modules/pixi.js/lib/scene/text-split/SplitBitmapText.d.ts:173

**`Experimental`**

Creates a SplitBitmapText instance from an existing text object.
Useful for converting standard Text or BitmapText objects into segmented versions.

#### Parameters

##### text

[`BitmapText`](BitmapText.md)

The source text object to convert

##### options?

`Omit`\<[`SplitBitmapTextOptions`](../interfaces/SplitBitmapTextOptions.md), `"text"` \| `"style"`\>

Additional splitting options

#### Returns

`SplitBitmapText`

A new SplitBitmapText instance

#### Example

```ts
const bitmapText = new BitmapText({
  text: 'Bitmap Text',
  style: { fontFamily: 'Arial' }
});

const segmented = SplitBitmapText.from(bitmapText);

// with additional options
const segmentedWithOptions = SplitBitmapText.from(bitmapText, {
  autoSplit: false,
  lineAnchor: 0.5,
  wordAnchor: { x: 0, y: 0.5 },
})
```

***

### ~~mixin()~~

> `static` **mixin**(`source`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:605

**`Experimental`**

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

[`AbstractSplitText`](AbstractSplitText.md).[`mixin`](AbstractSplitText.md#mixin)
