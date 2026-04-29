[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [index](../README.md) / Text

# Class: Text

Defined in: [src/canvas/components/Text.ts:34](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/Text.ts#L34)

This class is a extension of the [PIXI.Text class](https://pixijs.com/8.x/examples/text/pixi-text), it has the same properties and methods,
but it has the ability to be saved and loaded by the Pixi’VN library.

## Example

```typescript
const text = new Text();
text.text = "Hello World"
canvas.add("text", text);
```

## Extends

- [`Text`](../../pixi-js/classes/Text.md)

## Implements

- [`CanvasBaseItem`](CanvasBaseItem.md)\<[`TextMemory`](../interfaces/TextMemory.md)\>
- [`AdditionalPositionsExtension`](../interfaces/AdditionalPositionsExtension.md)
- [`ListenerExtension`](../interfaces/ListenerExtension.md)

## Constructors

### Constructor

> **new Text**(`options?`): `Text`

Defined in: [src/canvas/components/Text.ts:38](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/Text.ts#L38)

#### Parameters

##### options?

[`TextOptions`](../interfaces/TextOptions.md)

#### Returns

`Text`

#### Overrides

[`Text`](../../pixi-js/classes/Text.md).[`constructor`](../../pixi-js/classes/Text.md#constructor)

## Properties

### \_\_devtoolIgnore?

> `optional` **\_\_devtoolIgnore?**: `boolean`

Defined in: node\_modules/@pixi/devtools/global.d.ts:35

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`__devtoolIgnore`](../../pixi-js/classes/Text.md#__devtoolignore)

***

### \_\_devtoolIgnoreChildren?

> `optional` **\_\_devtoolIgnoreChildren?**: `string`

Defined in: node\_modules/@pixi/devtools/global.d.ts:36

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`__devtoolIgnoreChildren`](../../pixi-js/classes/Text.md#__devtoolignorechildren)

***

### \_\_devtoolLocked?

> `optional` **\_\_devtoolLocked?**: `boolean`

Defined in: node\_modules/@pixi/devtools/global.d.ts:37

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`__devtoolLocked`](../../pixi-js/classes/Text.md#__devtoollocked)

***

### \_anchor

> **\_anchor**: [`ObservablePoint`](../../pixi-js/classes/ObservablePoint.md)

Defined in: node\_modules/pixi.js/lib/scene/text/AbstractText.d.ts:241

**`Internal`**

#### Inherited from

[`AbstractText`](../../pixi-js/classes/AbstractText.md).[`_anchor`](../../pixi-js/classes/AbstractText.md#_anchor)

***

### \_autoResolution

> **\_autoResolution**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/text/AbstractText.d.ts:245

**`Internal`**

#### Inherited from

[`AbstractText`](../../pixi-js/classes/AbstractText.md).[`_autoResolution`](../../pixi-js/classes/AbstractText.md#_autoresolution)

***

### \_bounds

> `protected` **\_bounds**: [`Bounds`](../../pixi-js/classes/Bounds.md)

Defined in: node\_modules/pixi.js/lib/scene/view/ViewContainer.d.ts:59

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`_bounds`](../../pixi-js/classes/Text.md#_bounds)

***

### \_boundsDirty

> `protected` **\_boundsDirty**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/view/ViewContainer.d.ts:60

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`_boundsDirty`](../../pixi-js/classes/Text.md#_boundsdirty)

***

### \_cx

> **\_cx**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:751

**`Internal`**

The X-coordinate value of the normalized local X axis,
the first column of the local transformation matrix without a scale.

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`_cx`](../../pixi-js/classes/Text.md#_cx)

***

### \_cy

> **\_cy**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:763

**`Internal`**

The X-coordinate value of the normalized local Y axis,
the second column of the local transformation matrix without a scale.

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`_cy`](../../pixi-js/classes/Text.md#_cy)

***

### \_didTextUpdate

> **\_didTextUpdate**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/text/AbstractText.d.ts:249

**`Internal`**

#### Inherited from

[`AbstractText`](../../pixi-js/classes/AbstractText.md).[`_didTextUpdate`](../../pixi-js/classes/AbstractText.md#_didtextupdate)

***

### \_gcData?

> `optional` **\_gcData?**: [`GCData`](../../pixi-js/interfaces/GCData.md)

Defined in: node\_modules/pixi.js/lib/scene/view/ViewContainer.d.ts:54

**`Internal`**

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`_gcData`](../../pixi-js/classes/Text.md#_gcdata)

***

### \_gcLastUsed

> **\_gcLastUsed**: `number`

Defined in: node\_modules/pixi.js/lib/scene/view/ViewContainer.d.ts:58

**`Internal`**

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`_gcLastUsed`](../../pixi-js/classes/Text.md#_gclastused)

***

### \_gpuData

> **\_gpuData**: `Record`\<`number`, `GPU_DATA`\>

Defined in: node\_modules/pixi.js/lib/scene/view/ViewContainer.d.ts:52

**`Internal`**

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`_gpuData`](../../pixi-js/classes/Text.md#_gpudata)

***

### \_lastUsed

> **\_lastUsed**: `number`

Defined in: node\_modules/pixi.js/lib/scene/view/ViewContainer.d.ts:50

**`Internal`**

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`_lastUsed`](../../pixi-js/classes/Text.md#_lastused)

***

### \_pivot

> **\_pivot**: [`ObservablePoint`](../../pixi-js/classes/ObservablePoint.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:734

**`Internal`**

The pivot point of the container that it rotates around.

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`_pivot`](../../pixi-js/classes/Text.md#_pivot)

***

### \_position

> **\_position**: [`ObservablePoint`](../../pixi-js/classes/ObservablePoint.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:724

**`Internal`**

The coordinate of the object relative to the local coordinates of the parent.

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`_position`](../../pixi-js/classes/Text.md#_position)

***

### \_resolution

> **\_resolution**: `number`

Defined in: node\_modules/pixi.js/lib/scene/text/AbstractText.d.ts:243

**`Internal`**

#### Inherited from

[`AbstractText`](../../pixi-js/classes/AbstractText.md).[`_resolution`](../../pixi-js/classes/AbstractText.md#_resolution)

***

### \_roundPixels

> **\_roundPixels**: `0` \| `1`

Defined in: node\_modules/pixi.js/lib/scene/view/ViewContainer.d.ts:48

**`Internal`**

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`_roundPixels`](../../pixi-js/classes/Text.md#_roundpixels)

***

### \_scale

> **\_scale**: [`ObservablePoint`](../../pixi-js/classes/ObservablePoint.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:729

**`Internal`**

The scale factor of the object.

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`_scale`](../../pixi-js/classes/Text.md#_scale)

***

### \_skew

> **\_skew**: [`ObservablePoint`](../../pixi-js/classes/ObservablePoint.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:745

**`Internal`**

The skew amount, on the x and y axis.

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`_skew`](../../pixi-js/classes/Text.md#_skew)

***

### \_style

> **\_style**: [`TextStyle`](../../pixi-js/classes/TextStyle.md)

Defined in: node\_modules/pixi.js/lib/scene/text/AbstractText.d.ts:247

**`Internal`**

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`_style`](../../pixi-js/classes/Text.md#_style)

***

### \_sx

> **\_sx**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:757

**`Internal`**

The Y-coordinate value of the normalized local X axis,
the first column of the local transformation matrix without a scale.

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`_sx`](../../pixi-js/classes/Text.md#_sx)

***

### \_sy

> **\_sy**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:769

**`Internal`**

The Y-coordinate value of the normalized local Y axis,
the second column of the local transformation matrix without a scale.

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`_sy`](../../pixi-js/classes/Text.md#_sy)

***

### \_text

> `protected` **\_text**: `string`

Defined in: node\_modules/pixi.js/lib/scene/text/AbstractText.d.ts:250

#### Inherited from

[`AbstractText`](../../pixi-js/classes/AbstractText.md).[`_text`](../../pixi-js/classes/AbstractText.md#_text)

***

### \_zIndex

> **\_zIndex**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/sortMixin.d.ts:60

**`Internal`**

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`_zIndex`](../../pixi-js/classes/Text.md#_zindex)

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

### allowChildren

> **allowChildren**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/view/ViewContainer.d.ts:46

**`Internal`**

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`allowChildren`](../../pixi-js/classes/Text.md#allowchildren)

***

### autoGarbageCollect

> **autoGarbageCollect**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/view/ViewContainer.d.ts:56

If set to true, the resource will be garbage collected automatically when it is not used.

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`autoGarbageCollect`](../../pixi-js/classes/Text.md#autogarbagecollect)

***

### autoGenerateMipmaps?

> `optional` **autoGenerateMipmaps?**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/text/Text.d.ts:166

Whether to generate mipmaps for the text texture.
Improves rendering quality when the text is scaled down.
> [!NOTE] Text is not updated when this property is updated,
> you must update the text manually by calling `text.onViewUpdate()`

#### Default

```ts
undefined - Falls back to TextureSource.defaultOptions.autoGenerateMipmaps
```

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`autoGenerateMipmaps`](../../pixi-js/classes/Text.md#autogeneratemipmaps)

***

### batched

> **batched**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/text/AbstractText.d.ts:239

**`Internal`**

#### Inherited from

[`AbstractText`](../../pixi-js/classes/AbstractText.md).[`batched`](../../pixi-js/classes/AbstractText.md#batched)

***

### boundsArea

> **boundsArea**: [`Rectangle`](../../pixi-js/classes/Rectangle.md)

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

[`Text`](../../pixi-js/classes/Text.md).[`boundsArea`](../../pixi-js/classes/Text.md#boundsarea)

***

### ~~cacheAsBitmap~~

> **cacheAsBitmap**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/cacheAsTextureMixin.d.ts:61

Legacy property for backwards compatibility with PixiJS v7 and below.
Use `cacheAsTexture` instead.

#### Deprecated

since 8.0.0

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`cacheAsBitmap`](../../pixi-js/classes/Text.md#cacheasbitmap)

***

### cacheAsTexture

> **cacheAsTexture**: (`val`) => `void`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/cacheAsTextureMixin.d.ts:45

Caches this container as a texture. This allows the container to be rendered as a single texture,
which can improve performance for complex static containers.

#### Parameters

##### val

`boolean` \| [`CacheAsTextureOptions`](../../pixi-js/interfaces/CacheAsTextureOptions.md)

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

 - [Container#updateCacheTexture](../../pixi-js/classes/Container.md#updatecachetexture) For updating cached content
 - [Container#isCachedAsTexture](../../pixi-js/interfaces/CacheAsTextureMixin.md#iscachedastexture) For checking cache state

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`cacheAsTexture`](../../pixi-js/classes/Text.md#cacheastexture)

***

### canBundle

> `readonly` **canBundle**: `true` = `true`

Defined in: node\_modules/pixi.js/lib/scene/view/ViewContainer.d.ts:44

**`Internal`**

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`canBundle`](../../pixi-js/classes/Text.md#canbundle)

***

### children

> `readonly` **children**: [`ContainerChild`](../../pixi-js/type-aliases/ContainerChild.md)[]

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

[`Text`](../../pixi-js/classes/Text.md).[`children`](../../pixi-js/classes/Text.md#children)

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

[`Text`](../../pixi-js/classes/Text.md).[`cursor`](../../pixi-js/classes/Text.md#cursor)

***

### depthOfChildModified

> **depthOfChildModified**: () => `void`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/sortMixin.d.ts:74

**`Internal`**

#### Returns

`void`

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`depthOfChildModified`](../../pixi-js/classes/Text.md#depthofchildmodified)

***

### destroyed

> **destroyed**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:719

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

[`Text`](../../pixi-js/classes/Text.md).[`destroyed`](../../pixi-js/classes/Text.md#destroyed)

***

### effects?

> `optional` **effects?**: [`Effect`](../../pixi-js/interfaces/Effect.md)[]

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/effectsMixin.d.ts:183

todo Needs docs

#### Advanced

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`effects`](../../pixi-js/classes/Text.md#effects)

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

[`Text`](../../pixi-js/classes/Text.md).[`eventMode`](../../pixi-js/classes/Text.md#eventmode)

***

### filterArea?

> `optional` **filterArea?**: [`Rectangle`](../../pixi-js/classes/Rectangle.md)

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

 - [Container#filters](../../pixi-js/classes/Container.md#filters) For applying filters
 - [Rectangle](../../pixi-js/classes/Rectangle.md) For area definition

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`filterArea`](../../pixi-js/classes/Text.md#filterarea)

***

### globalDisplayStatus

> **globalDisplayStatus**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:798

**`Internal`**

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`globalDisplayStatus`](../../pixi-js/classes/Text.md#globaldisplaystatus)

***

### groupAlpha

> **groupAlpha**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:780

**`Internal`**

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`groupAlpha`](../../pixi-js/classes/Text.md#groupalpha)

***

### groupBlendMode

> **groupBlendMode**: [`BLEND_MODES`](../../pixi-js/type-aliases/BLEND_MODES.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:788

**`Internal`**

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`groupBlendMode`](../../pixi-js/classes/Text.md#groupblendmode)

***

### groupColor

> **groupColor**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:782

**`Internal`**

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`groupColor`](../../pixi-js/classes/Text.md#groupcolor)

***

### groupColorAlpha

> **groupColorAlpha**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:784

**`Internal`**

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`groupColorAlpha`](../../pixi-js/classes/Text.md#groupcoloralpha)

***

### groupTransform

> `readonly` **groupTransform**: [`Matrix`](../../pixi-js/classes/Matrix.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:705

The group transform is a transform relative to the render group it belongs too.
If this container is render group then this will be an identity matrix. other wise it
will be the same as the relativeGroupTransform.
Use this value when actually rendering things to the screen

#### Advanced

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`groupTransform`](../../pixi-js/classes/Text.md#grouptransform)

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

[`Text`](../../pixi-js/classes/Text.md).[`hitArea`](../../pixi-js/classes/Text.md#hitarea)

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

[`Text`](../../pixi-js/classes/Text.md).[`interactive`](../../pixi-js/classes/Text.md#interactive)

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

[`Text`](../../pixi-js/classes/Text.md).[`interactiveChildren`](../../pixi-js/classes/Text.md#interactivechildren)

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

 - [Container#cacheAsTexture](../../pixi-js/classes/Container.md#cacheastexture) For enabling caching
 - [Container#updateCacheTexture](../../pixi-js/classes/Container.md#updatecachetexture) For updating cache

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`isCachedAsTexture`](../../pixi-js/classes/Text.md#iscachedastexture)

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

[`Text`](../../pixi-js/classes/Text.md).[`isInteractive`](../../pixi-js/classes/Text.md#isinteractive)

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

[`VideoSpriteMemory`](../interfaces/VideoSpriteMemory.md).[`label`](../interfaces/VideoSpriteMemory.md#label)

***

### layerParentId

> **layerParentId**: `string`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:829

**`Internal`**

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`layerParentId`](../../pixi-js/classes/Text.md#layerparentid)

***

### localAlpha

> **localAlpha**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:778

**`Internal`**

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`localAlpha`](../../pixi-js/classes/Text.md#localalpha)

***

### localBlendMode

> **localBlendMode**: [`BLEND_MODES`](../../pixi-js/type-aliases/BLEND_MODES.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:786

**`Internal`**

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`localBlendMode`](../../pixi-js/classes/Text.md#localblendmode)

***

### localColor

> **localColor**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:776

**`Internal`**

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`localColor`](../../pixi-js/classes/Text.md#localcolor)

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

[`Text`](../../pixi-js/classes/Text.md).[`localDisplayStatus`](../../pixi-js/classes/Text.md#localdisplaystatus)

***

### localTransform

> `readonly` **localTransform**: [`Matrix`](../../pixi-js/classes/Matrix.md)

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

 - [Container#worldTransform](../../pixi-js/classes/Container.md#worldtransform) For global transform
 - [Container#groupTransform](../../pixi-js/classes/Container.md#grouptransform) For render group transform

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`localTransform`](../../pixi-js/classes/Text.md#localtransform)

***

### mask

> **mask**: [`Mask`](../../pixi-js/type-aliases/Mask.md)

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/effectsMixin.d.ts:254

Sets a mask for the displayObject. A mask is an object that limits the visibility of an
object to the shape of the mask applied to it.

> [!IMPORTANT] In PixiJS a regular mask must be a Graphics or a [Sprite](Sprite.md) object.
> This allows for much faster masking in canvas as it uses shape clipping.
> A mask of an object must be in the subtree of its parent.
> Otherwise, `getLocalBounds` may calculate incorrect bounds, which makes the container's width and height wrong.

Sprite masks read the red channel by default. Use [Container#setMask](../../pixi-js/interfaces/EffectsMixin.md#setmask) with `channel: 'alpha'`
to read the alpha channel instead. See [MaskOptions#channel](../../pixi-js/interfaces/MaskOptions.md#channel) for details.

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
 - [Container#setMask](../../pixi-js/interfaces/EffectsMixin.md#setmask) For advanced mask options including channel selection

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`mask`](../../pixi-js/classes/Text.md#mask)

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

[`Text`](../../pixi-js/classes/Text.md).[`name`](../../pixi-js/classes/Text.md#name)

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

[`Text`](../../pixi-js/classes/Text.md).[`onclick`](../../pixi-js/classes/Text.md#onclick)

***

### onEventsHandlers

> `readonly` **onEventsHandlers**: [`OnEventsHandlers`](../interfaces/OnEventsHandlers.md) = `{}`

Defined in: [src/canvas/components/Text.ts:63](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/Text.ts#L63)

#### Implementation of

[`ListenerExtension`](../interfaces/ListenerExtension.md).[`onEventsHandlers`](../interfaces/ListenerExtension.md#oneventshandlers)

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

[`Text`](../../pixi-js/classes/Text.md).[`onglobalmousemove`](../../pixi-js/classes/Text.md#onglobalmousemove)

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

[`Text`](../../pixi-js/classes/Text.md).[`onglobalpointermove`](../../pixi-js/classes/Text.md#onglobalpointermove)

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

[`Text`](../../pixi-js/classes/Text.md).[`onglobaltouchmove`](../../pixi-js/classes/Text.md#onglobaltouchmove)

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

[`Text`](../../pixi-js/classes/Text.md).[`onmousedown`](../../pixi-js/classes/Text.md#onmousedown)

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

[`Text`](../../pixi-js/classes/Text.md).[`onmouseenter`](../../pixi-js/classes/Text.md#onmouseenter)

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

[`Text`](../../pixi-js/classes/Text.md).[`onmouseleave`](../../pixi-js/classes/Text.md#onmouseleave)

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

[`Text`](../../pixi-js/classes/Text.md).[`onmousemove`](../../pixi-js/classes/Text.md#onmousemove)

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

[`Text`](../../pixi-js/classes/Text.md).[`onmouseout`](../../pixi-js/classes/Text.md#onmouseout)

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

[`Text`](../../pixi-js/classes/Text.md).[`onmouseover`](../../pixi-js/classes/Text.md#onmouseover)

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

[`Text`](../../pixi-js/classes/Text.md).[`onmouseup`](../../pixi-js/classes/Text.md#onmouseup)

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

[`Text`](../../pixi-js/classes/Text.md).[`onmouseupoutside`](../../pixi-js/classes/Text.md#onmouseupoutside)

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

[`Text`](../../pixi-js/classes/Text.md).[`onpointercancel`](../../pixi-js/classes/Text.md#onpointercancel)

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

[`Text`](../../pixi-js/classes/Text.md).[`onpointerdown`](../../pixi-js/classes/Text.md#onpointerdown)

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

[`Text`](../../pixi-js/classes/Text.md).[`onpointerenter`](../../pixi-js/classes/Text.md#onpointerenter)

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

[`Text`](../../pixi-js/classes/Text.md).[`onpointerleave`](../../pixi-js/classes/Text.md#onpointerleave)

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

[`Text`](../../pixi-js/classes/Text.md).[`onpointermove`](../../pixi-js/classes/Text.md#onpointermove)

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

[`Text`](../../pixi-js/classes/Text.md).[`onpointerout`](../../pixi-js/classes/Text.md#onpointerout)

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

[`Text`](../../pixi-js/classes/Text.md).[`onpointerover`](../../pixi-js/classes/Text.md#onpointerover)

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

[`Text`](../../pixi-js/classes/Text.md).[`onpointertap`](../../pixi-js/classes/Text.md#onpointertap)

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

[`Text`](../../pixi-js/classes/Text.md).[`onpointerup`](../../pixi-js/classes/Text.md#onpointerup)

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

[`Text`](../../pixi-js/classes/Text.md).[`onpointerupoutside`](../../pixi-js/classes/Text.md#onpointerupoutside)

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

[Renderer](../../pixi-js/type-aliases/Renderer.md) For renderer capabilities

#### Inherited from

[`OnRenderMixinConstructor`](../../pixi-js/interfaces/OnRenderMixinConstructor.md).[`onRender`](../../pixi-js/interfaces/OnRenderMixinConstructor.md#onrender)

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

[`Text`](../../pixi-js/classes/Text.md).[`onrightclick`](../../pixi-js/classes/Text.md#onrightclick)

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

[`Text`](../../pixi-js/classes/Text.md).[`onrightdown`](../../pixi-js/classes/Text.md#onrightdown)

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

[`Text`](../../pixi-js/classes/Text.md).[`onrightup`](../../pixi-js/classes/Text.md#onrightup)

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

[`Text`](../../pixi-js/classes/Text.md).[`onrightupoutside`](../../pixi-js/classes/Text.md#onrightupoutside)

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

[`Text`](../../pixi-js/classes/Text.md).[`ontap`](../../pixi-js/classes/Text.md#ontap)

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

[`Text`](../../pixi-js/classes/Text.md).[`ontouchcancel`](../../pixi-js/classes/Text.md#ontouchcancel)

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

[`Text`](../../pixi-js/classes/Text.md).[`ontouchend`](../../pixi-js/classes/Text.md#ontouchend)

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

[`Text`](../../pixi-js/classes/Text.md).[`ontouchendoutside`](../../pixi-js/classes/Text.md#ontouchendoutside)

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

[`Text`](../../pixi-js/classes/Text.md).[`ontouchmove`](../../pixi-js/classes/Text.md#ontouchmove)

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

[`Text`](../../pixi-js/classes/Text.md).[`ontouchstart`](../../pixi-js/classes/Text.md#ontouchstart)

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

[`Text`](../../pixi-js/classes/Text.md).[`onwheel`](../../pixi-js/classes/Text.md#onwheel)

***

### parent

> `readonly` **parent**: [`Container`](../../pixi-js/classes/Container.md)\<[`ContainerChild`](../../pixi-js/type-aliases/ContainerChild.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:659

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

[`Text`](../../pixi-js/classes/Text.md).[`parent`](../../pixi-js/classes/Text.md#parent)

***

### parentRenderLayer

> `readonly` **parentRenderLayer**: [`RenderLayer`](../../pixi-js/classes/RenderLayer.md) \| `null`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:672

The RenderLayer this container belongs to, if any.
If it belongs to a RenderLayer, it will be rendered from the RenderLayer's position in the scene.

#### Advanced

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`parentRenderLayer`](../../pixi-js/classes/Text.md#parentrenderlayer)

***

### pixivnId

> `readonly` **pixivnId**: `string` = `CANVAS_TEXT_ID`

Defined in: [src/canvas/components/Text.ts:50](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/Text.ts#L50)

Get the id of the canvas element. This variable is used in the system to get the canvas element by id

#### Implementation of

[`CanvasBaseItem`](CanvasBaseItem.md).[`pixivnId`](CanvasBaseItem.md#pixivnid)

***

### relativeGroupTransform

> `readonly` **relativeGroupTransform**: [`Matrix`](../../pixi-js/classes/Matrix.md)

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:696

The relative group transform is a transform relative to the render group it belongs too. It will include all parent
transforms and up to the render group (think of it as kind of like a stage - but the stage can be nested).
If this container is is self a render group matrix will be relative to its parent render group

#### Advanced

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`relativeGroupTransform`](../../pixi-js/classes/Text.md#relativegrouptransform)

***

### renderPipeId

> `readonly` **renderPipeId**: `string`

Defined in: node\_modules/pixi.js/lib/scene/text/Text.d.ts:151

**`Internal`**

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`renderPipeId`](../../pixi-js/classes/Text.md#renderpipeid)

***

### sortableChildren

> **sortableChildren**: `boolean`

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

[`VideoSpriteMemory`](../interfaces/VideoSpriteMemory.md).[`sortableChildren`](../interfaces/VideoSpriteMemory.md#sortablechildren)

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

 - [Container#sortableChildren](../../pixi-js/classes/DOMContainer.md#sortablechildren) For enabling automatic sorting
 - [Container#zIndex](../../pixi-js/classes/DOMContainer.md#zindex) For setting child order

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`sortChildren`](../../pixi-js/classes/Text.md#sortchildren)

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

[`VideoSpriteMemory`](../interfaces/VideoSpriteMemory.md).[`sortDirty`](../interfaces/VideoSpriteMemory.md#sortdirty)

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

### textureStyle?

> `optional` **textureStyle?**: [`TextureStyle`](../../pixi-js/classes/TextureStyle.md)

Defined in: node\_modules/pixi.js/lib/scene/text/Text.d.ts:158

Optional texture style to use for the text.
> [!NOTE] Text is not updated when this property is updated,
> you must update the text manually by calling `text.onViewUpdate()`

#### Advanced

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`textureStyle`](../../pixi-js/classes/Text.md#texturestyle)

***

### uid

> `readonly` **uid**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:610

**`Internal`**

unique id for this container

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`uid`](../../pixi-js/classes/Text.md#uid)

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

[`Text`](../../pixi-js/classes/Text.md).[`updateCacheTexture`](../../pixi-js/classes/Text.md#updatecachetexture)

***

### updateTick

> **updateTick**: `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:674

**`Internal`**

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`updateTick`](../../pixi-js/classes/Text.md#updatetick)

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

 - [Container#sortableChildren](../../pixi-js/classes/DOMContainer.md#sortablechildren) For enabling sorting
 - [Container#sortChildren](../../pixi-js/classes/Container.md#sortchildren) For manual sorting

#### Default

```ts
0
```

#### Inherited from

[`VideoSpriteMemory`](../interfaces/VideoSpriteMemory.md).[`zIndex`](../interfaces/VideoSpriteMemory.md#zindex)

***

### prefixed

> `static` **prefixed**: `string` \| `boolean`

Defined in: node\_modules/eventemitter3/index.d.ts:9

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`prefixed`](../../pixi-js/classes/Text.md#prefixed)

## Accessors

### align

#### Get Signature

> **get** **align**(): `number` \| `Partial`\<[`PointData`](../../pixi-js/interfaces/PointData.md)\>

Defined in: [src/canvas/components/Text.ts:103](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/Text.ts#L103)

is a way to set the position of the element in the canvas. compared to position, align, it is a percentage used to determine the proximity from the edges of the canvas.
For example:
- if you set align to 0.5, the element will be in the center of the canvas.
- if you set align to 0, the left end and a top end of the element will be in the left end and top end of the canvas.
- if you set align to 1, the right end and a bottom end of the element will be in the right end and bottom end of the canvas.

**Important:** The [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) field does not affect the alignment.

##### Returns

`number` \| `Partial`\<[`PointData`](../../pixi-js/interfaces/PointData.md)\>

#### Set Signature

> **set** **align**(`value`): `void`

Defined in: [src/canvas/components/Text.ts:91](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/Text.ts#L91)

is a way to set the position of the element in the canvas. compared to position, align, it is a percentage used to determine the proximity from the edges of the canvas.
For example:
- if you set align to 0.5, the element will be in the center of the canvas.
- if you set align to 0, the left end and a top end of the element will be in the left end and top end of the canvas.
- if you set align to 1, the right end and a bottom end of the element will be in the right end and bottom end of the canvas.

**Important:** The [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) field does not affect the alignment.

##### Parameters

###### value

`number` \| `Partial`\<[`PointData`](../../pixi-js/interfaces/PointData.md)\>

##### Returns

`void`

is a way to set the position of the element in the canvas. compared to position, align, it is a percentage used to determine the proximity from the edges of the canvas.
For example:
- if you set align to 0.5, the element will be in the center of the canvas.
- if you set align to 0, the left end and a top end of the element will be in the left end and top end of the canvas.
- if you set align to 1, the right end and a bottom end of the element will be in the right end and bottom end of the canvas.

**Important:** The [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) field does not affect the alignment.

#### Implementation of

[`AdditionalPositionsExtension`](../interfaces/AdditionalPositionsExtension.md).[`align`](../interfaces/AdditionalPositionsExtension.md#align)

***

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

 - [Container#visible](../../pixi-js/classes/Container.md#visible) For toggling visibility
 - [Container#renderable](../../pixi-js/classes/Container.md#renderable) For render control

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

[`Text`](../../pixi-js/classes/Text.md).[`alpha`](../../pixi-js/classes/Text.md#alpha)

***

### anchor

#### Get Signature

> **get** **anchor**(): [`ObservablePoint`](../../pixi-js/classes/ObservablePoint.md)

Defined in: node\_modules/pixi.js/lib/scene/text/AbstractText.d.ts:278

The anchor point of the text that controls the origin point for positioning and rotation.
Can be a number (same value for x/y) or a PointData object.
- (0,0) is top-left
- (0.5,0.5) is center
- (1,1) is bottom-right
```ts
// Set anchor to center
const text = new Text({
    text: 'Hello Pixi!',
    anchor: 0.5 // Same as { x: 0.5, y: 0.5 }
});
// Set anchor to top-left
const text2 = new Text({
    text: 'Hello Pixi!',
    anchor: { x: 0, y: 0 } // Top-left corner
});
// Set anchor to bottom-right
const text3 = new Text({
    text: 'Hello Pixi!',
    anchor: { x: 1, y: 1 } // Bottom-right corner
});
```

##### Default

```ts
{ x: 0, y: 0 }
```

##### Returns

[`ObservablePoint`](../../pixi-js/classes/ObservablePoint.md)

#### Set Signature

> **set** **anchor**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/text/AbstractText.d.ts:279

##### Parameters

###### value

`number` \| [`PointData`](../../pixi-js/interfaces/PointData.md)

##### Returns

`void`

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`anchor`](../../pixi-js/classes/Text.md#anchor)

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

[`Text`](../../pixi-js/classes/Text.md).[`angle`](../../pixi-js/classes/Text.md#angle)

***

### blendMode

#### Get Signature

> **get** **blendMode**(): [`BLEND_MODES`](../../pixi-js/type-aliases/BLEND_MODES.md)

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

 - [Container#alpha](../../pixi-js/classes/Container.md#alpha) For transparency
 - [Container#tint](../../pixi-js/classes/Container.md#tint) For color adjustments

##### Returns

[`BLEND_MODES`](../../pixi-js/type-aliases/BLEND_MODES.md)

#### Set Signature

> **set** **blendMode**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1269

##### Parameters

###### value

[`BLEND_MODES`](../../pixi-js/type-aliases/BLEND_MODES.md)

##### Returns

`void`

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`blendMode`](../../pixi-js/classes/Text.md#blendmode)

***

### bounds

#### Get Signature

> **get** **bounds**(): [`Bounds`](../../pixi-js/classes/Bounds.md)

Defined in: node\_modules/pixi.js/lib/scene/view/ViewContainer.d.ts:74

The local bounds of the view in its own coordinate space.
Bounds are automatically updated when the view's content changes.

##### Example

```ts
// Get bounds dimensions
const bounds = view.bounds;
console.log(`Width: ${bounds.maxX - bounds.minX}`);
console.log(`Height: ${bounds.maxY - bounds.minY}`);
```

##### See

[Bounds](../../pixi-js/classes/Bounds.md) For bounds operations

##### Returns

[`Bounds`](../../pixi-js/classes/Bounds.md)

The rectangular bounds of the view

this is the AABB rectangle bounds of the view in local untransformed space.

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`bounds`](../../pixi-js/classes/Text.md#bounds)

***

### filters

#### Get Signature

> **get** **filters**(): readonly [`Filter`](../../pixi-js/classes/Filter.md)[]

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

[Filter](../../pixi-js/classes/Filter.md) For filter base class

##### Returns

readonly [`Filter`](../../pixi-js/classes/Filter.md)[]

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

[Filter](../../pixi-js/classes/Filter.md) For filter base class

##### Parameters

###### value

[`Filter`](../../pixi-js/classes/Filter.md) \| [`Filter`](../../pixi-js/classes/Filter.md)[] \| `null` \| `undefined`

##### Returns

`void`

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`filters`](../../pixi-js/classes/Text.md#filters)

***

### height

#### Get Signature

> **get** **height**(): `number`

Defined in: node\_modules/pixi.js/lib/scene/text/AbstractText.d.ts:401

The height of the sprite, setting this will actually modify the scale to achieve the value set.

##### Example

```ts
// Set height directly
texture.height = 200;
console.log(texture.scale.y); // Scale adjusted to match height

// For better performance when setting both width and height
texture.setSize(300, 400); // Avoids recalculating bounds twice
```

##### Returns

`number`

#### Set Signature

> **set** **height**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/text/AbstractText.d.ts:402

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

##### Parameters

###### value

`number`

##### Returns

`void`

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`height`](../../pixi-js/classes/Text.md#height)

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

[`Text`](../../pixi-js/classes/Text.md).[`isRenderable`](../../pixi-js/classes/Text.md#isrenderable)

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

[`Text`](../../pixi-js/classes/Text.md).[`isRenderGroup`](../../pixi-js/classes/Text.md#isrendergroup)

***

### memory

#### Get Signature

> **get** **memory**(): [`TextMemory`](../interfaces/TextMemory.md)

Defined in: [src/canvas/components/Text.ts:51](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/Text.ts#L51)

This method return the memory of the canvas element.

##### Throws

when the method is not overridden in the subclass.

##### Returns

[`TextMemory`](../interfaces/TextMemory.md)

#### Implementation of

[`CanvasBaseItem`](CanvasBaseItem.md).[`memory`](CanvasBaseItem.md#memory)

***

### origin

#### Get Signature

> **get** **origin**(): [`ObservablePoint`](../../pixi-js/classes/ObservablePoint.md)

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

[`ObservablePoint`](../../pixi-js/classes/ObservablePoint.md)

#### Set Signature

> **set** **origin**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1088

##### Parameters

###### value

`number` \| [`PointData`](../../pixi-js/interfaces/PointData.md)

##### Returns

`void`

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`origin`](../../pixi-js/classes/Text.md#origin)

***

### percentagePosition

#### Get Signature

> **get** **percentagePosition**(): `number` \| `Partial`\<[`PointData`](../../pixi-js/interfaces/PointData.md)\>

Defined in: [src/canvas/components/Text.ts:174](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/Text.ts#L174)

is a way to set the position of the element in the canvas calculated in percentage.
For example, if you set the [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) to 0.5, and:
- if you set percentagePosition to 0.5, the element will be in the center of the canvas.
- If you set percentagePosition to 0, the center of the element will be in the left end and top end of the canvas.
- If you set percentagePosition to 1, the center of the element will be in the right end and bottom end of the canvas.

**Important:** The [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) field does affect the percentagePosition.

##### Returns

`number` \| `Partial`\<[`PointData`](../../pixi-js/interfaces/PointData.md)\>

#### Set Signature

> **set** **percentagePosition**(`value`): `void`

Defined in: [src/canvas/components/Text.ts:162](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/Text.ts#L162)

is a way to set the position of the element in the canvas calculated in percentage.
For example, if you set the [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) to 0.5, and:
- if you set percentagePosition to 0.5, the element will be in the center of the canvas.
- If you set percentagePosition to 0, the center of the element will be in the left end and top end of the canvas.
- If you set percentagePosition to 1, the center of the element will be in the right end and bottom end of the canvas.

**Important:** The [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) field does affect the percentagePosition.

##### Parameters

###### value

`number` \| `Partial`\<[`PointData`](../../pixi-js/interfaces/PointData.md)\>

##### Returns

`void`

is a way to set the position of the element in the canvas calculated in percentage.
For example, if you set the [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) to 0.5, and:
- if you set percentagePosition to 0.5, the element will be in the center of the canvas.
- If you set percentagePosition to 0, the center of the element will be in the left end and top end of the canvas.
- If you set percentagePosition to 1, the center of the element will be in the right end and bottom end of the canvas.

**Important:** The [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) field does affect the percentagePosition.

#### Implementation of

[`AdditionalPositionsExtension`](../interfaces/AdditionalPositionsExtension.md).[`percentagePosition`](../interfaces/AdditionalPositionsExtension.md#percentageposition)

***

### percentageX

#### Get Signature

> **get** **percentageX**(): `number`

Defined in: [src/canvas/components/Text.ts:180](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/Text.ts#L180)

is a way to set the position of the element in the canvas calculated in percentage.
For example, if you set the [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) to 0.5, and:
- if you set percentagePosition to 0.5, the element will be in the center of the canvas.
- If you set percentagePosition to 0, the center of the element will be in the left end and top end of the canvas.
- If you set percentagePosition to 1, the center of the element will be in the right end and bottom end of the canvas.

**Important:** The [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) field does affect the percentagePosition.

##### Returns

`number`

#### Set Signature

> **set** **percentageX**(`_value`): `void`

Defined in: [src/canvas/components/Text.ts:183](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/Text.ts#L183)

is a way to set the position of the element in the canvas calculated in percentage.
For example, if you set the [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) to 0.5, and:
- if you set percentagePosition to 0.5, the element will be in the center of the canvas.
- If you set percentagePosition to 0, the center of the element will be in the left end and top end of the canvas.
- If you set percentagePosition to 1, the center of the element will be in the right end and bottom end of the canvas.

**Important:** The [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) field does affect the percentagePosition.

##### Parameters

###### \_value

`number`

##### Returns

`void`

is a way to set the position of the element in the canvas calculated in percentage.
For example, if you set the [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) to 0.5, and:
- if you set percentagePosition to 0.5, the element will be in the center of the canvas.
- If you set percentagePosition to 0, the center of the element will be in the left end and top end of the canvas.
- If you set percentagePosition to 1, the center of the element will be in the right end and bottom end of the canvas.

**Important:** The [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) field does affect the percentagePosition.

#### Implementation of

[`AdditionalPositionsExtension`](../interfaces/AdditionalPositionsExtension.md).[`percentageX`](../interfaces/AdditionalPositionsExtension.md#percentagex)

***

### percentageY

#### Get Signature

> **get** **percentageY**(): `number`

Defined in: [src/canvas/components/Text.ts:189](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/Text.ts#L189)

is a way to set the position of the element in the canvas calculated in percentage.
For example, if you set the [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) to 0.5, and:
- if you set percentagePosition to 0.5, the element will be in the center of the canvas.
- If you set percentagePosition to 0, the center of the element will be in the left end and top end of the canvas.
- If you set percentagePosition to 1, the center of the element will be in the right end and bottom end of the canvas.

**Important:** The [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) field does affect the percentagePosition.

##### Returns

`number`

#### Set Signature

> **set** **percentageY**(`_value`): `void`

Defined in: [src/canvas/components/Text.ts:192](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/Text.ts#L192)

is a way to set the position of the element in the canvas calculated in percentage.
For example, if you set the [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) to 0.5, and:
- if you set percentagePosition to 0.5, the element will be in the center of the canvas.
- If you set percentagePosition to 0, the center of the element will be in the left end and top end of the canvas.
- If you set percentagePosition to 1, the center of the element will be in the right end and bottom end of the canvas.

**Important:** The [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) field does affect the percentagePosition.

##### Parameters

###### \_value

`number`

##### Returns

`void`

is a way to set the position of the element in the canvas calculated in percentage.
For example, if you set the [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) to 0.5, and:
- if you set percentagePosition to 0.5, the element will be in the center of the canvas.
- If you set percentagePosition to 0, the center of the element will be in the left end and top end of the canvas.
- If you set percentagePosition to 1, the center of the element will be in the right end and bottom end of the canvas.

**Important:** The [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) field does affect the percentagePosition.

#### Implementation of

[`AdditionalPositionsExtension`](../interfaces/AdditionalPositionsExtension.md).[`percentageY`](../interfaces/AdditionalPositionsExtension.md#percentagey)

***

### pivot

#### Get Signature

> **get** **pivot**(): [`ObservablePoint`](../../pixi-js/classes/ObservablePoint.md)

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

[`ObservablePoint`](../../pixi-js/classes/ObservablePoint.md)

#### Set Signature

> **set** **pivot**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1024

##### Parameters

###### value

`number` \| [`PointData`](../../pixi-js/interfaces/PointData.md)

##### Returns

`void`

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`pivot`](../../pixi-js/classes/Text.md#pivot)

***

### position

#### Get Signature

> **get** **position**(): [`ObservablePoint`](../../pixi-js/classes/ObservablePoint.md)

Defined in: [src/canvas/components/Text.ts:264](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/Text.ts#L264)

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

[`ObservablePoint`](../../pixi-js/classes/ObservablePoint.md)

#### Set Signature

> **set** **position**(`value`): `void`

Defined in: [src/canvas/components/Text.ts:267](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/Text.ts#L267)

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

[`ObservablePoint`](../../pixi-js/classes/ObservablePoint.md)

##### Returns

`void`

#### Overrides

[`Text`](../../pixi-js/classes/Text.md).[`position`](../../pixi-js/classes/Text.md#position)

***

### positionInfo

#### Get Signature

> **get** **positionInfo**(): `object`

Defined in: [src/canvas/components/Text.ts:206](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/Text.ts#L206)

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

Defined in: [src/canvas/components/Text.ts:216](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/Text.ts#L216)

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

Defined in: [src/canvas/components/Text.ts:198](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/Text.ts#L198)

##### Returns

`"pixel"` \| `"percentage"` \| `"align"`

#### Implementation of

[`AdditionalPositionsExtension`](../interfaces/AdditionalPositionsExtension.md).[`positionType`](../interfaces/AdditionalPositionsExtension.md#positiontype)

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

 - [Container#visible](../../pixi-js/classes/Container.md#visible) For skipping transform updates
 - [Container#alpha](../../pixi-js/classes/Container.md#alpha) For transparency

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

[`Text`](../../pixi-js/classes/Text.md).[`renderable`](../../pixi-js/classes/Text.md#renderable)

***

### resolution

#### Get Signature

> **get** **resolution**(): `number`

Defined in: node\_modules/pixi.js/lib/scene/text/AbstractText.d.ts:327

##### Returns

`number`

#### Set Signature

> **set** **resolution**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/text/AbstractText.d.ts:326

The resolution/device pixel ratio for rendering.
Higher values result in sharper text at the cost of performance.
Set to null for auto-resolution based on device.

##### Example

```ts
const text = new Text({
    text: 'Hello Pixi!',
    resolution: 2 // High DPI for sharper text
});
const autoResText = new Text({
    text: 'Auto Resolution',
    resolution: null // Use device's pixel ratio
});
```

##### Default

```ts
null
```

##### Parameters

###### value

`number`

##### Returns

`void`

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`resolution`](../../pixi-js/classes/Text.md#resolution)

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

[`Text`](../../pixi-js/classes/Text.md).[`rotation`](../../pixi-js/classes/Text.md#rotation)

***

### roundPixels

#### Get Signature

> **get** **roundPixels**(): `boolean`

Defined in: node\_modules/pixi.js/lib/scene/view/ViewContainer.d.ts:86

Whether or not to round the x/y position of the sprite.

##### Example

```ts
// Enable pixel rounding for crisp rendering
view.roundPixels = true;
```

##### Default

```ts
false
```

##### Returns

`boolean`

#### Set Signature

> **set** **roundPixels**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/view/ViewContainer.d.ts:87

Whether or not to round the x/y position of the object.

##### Parameters

###### value

`boolean`

##### Returns

`void`

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`roundPixels`](../../pixi-js/classes/Text.md#roundpixels)

***

### scale

#### Get Signature

> **get** **scale**(): [`ObservablePoint`](../../pixi-js/classes/ObservablePoint.md)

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

[`ObservablePoint`](../../pixi-js/classes/ObservablePoint.md)

#### Set Signature

> **set** **scale**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1072

##### Parameters

###### value

`string` \| `number` \| [`PointData`](../../pixi-js/interfaces/PointData.md)

##### Returns

`void`

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`scale`](../../pixi-js/classes/Text.md#scale)

***

### skew

#### Get Signature

> **get** **skew**(): [`ObservablePoint`](../../pixi-js/classes/ObservablePoint.md)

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

[`ObservablePoint`](../../pixi-js/classes/ObservablePoint.md)

#### Set Signature

> **set** **skew**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1055

##### Parameters

###### value

[`PointData`](../../pixi-js/interfaces/PointData.md)

##### Returns

`void`

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`skew`](../../pixi-js/classes/Text.md#skew)

***

### style

#### Get Signature

> **get** **style**(): `TEXT_STYLE`

Defined in: node\_modules/pixi.js/lib/scene/text/AbstractText.d.ts:328

##### Returns

`TEXT_STYLE`

#### Set Signature

> **set** **style**(`style`): `void`

Defined in: node\_modules/pixi.js/lib/scene/text/AbstractText.d.ts:374

The style configuration for the text.
Can be a TextStyle instance or a configuration object.
Supports canvas text styles, HTML text styles, and bitmap text styles.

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
const htmlText = new HTMLText({
    text: 'HTML Styled Text',
    style: {
        fontSize: '20px',
        fill: 'blue',
        fontFamily: 'Verdana',
    }
});
const bitmapText = new BitmapText({
    text: 'Bitmap Styled Text',
    style: {
        fontName: 'Arial',
        fontSize: 32,
    }
})

// Update style dynamically
text.style = {
    fontSize: 30, // Change font size
    fill: 0x00ff00, // Change color to green
    align: 'right', // Change alignment to right
    stroke: { color: '#000000', width: 2 }, // Add black stroke
}

##### Parameters

###### style

`TEXT_STYLE` \| `TEXT_STYLE_OPTIONS` \| `Partial`\<`TEXT_STYLE`\>

##### Returns

`void`

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`style`](../../pixi-js/classes/Text.md#style)

***

### styleKey

#### Get Signature

> **get** **styleKey**(): `string`

Defined in: node\_modules/pixi.js/lib/scene/text/AbstractText.d.ts:487

Returns a unique key for this instance.
This key is used for caching.

##### Returns

`string`

Unique key for the instance

#### Inherited from

[`AbstractText`](../../pixi-js/classes/AbstractText.md).[`styleKey`](../../pixi-js/classes/AbstractText.md#stylekey)

***

### text

#### Get Signature

> **get** **text**(): `string`

Defined in: node\_modules/pixi.js/lib/scene/text/AbstractText.d.ts:308

##### Returns

`string`

#### Set Signature

> **set** **text**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/text/AbstractText.d.ts:307

The text content to display. Use '\n' for line breaks.
Accepts strings, numbers, or objects with toString() method.

##### Example

```ts
const text = new Text({
    text: 'Hello Pixi!',
});
const multilineText = new Text({
    text: 'Line 1\nLine 2\nLine 3',
});
const numberText = new Text({
    text: 12345, // Will be converted to '12345'
});
const objectText = new Text({
    text: { toString: () => 'Object Text' }, // Custom toString
});

// Update text dynamically
text.text = 'Updated Text'; // Re-renders with new text
text.text = 67890; // Updates to '67890'
text.text = { toString: () => 'Dynamic Text' }; // Uses custom toString method
// Clear text
text.text = ''; // Clears the text
```

##### Default

```ts
''
```

##### Parameters

###### value

[`TextString`](../../pixi-js/type-aliases/TextString.md)

##### Returns

`void`

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`text`](../../pixi-js/classes/Text.md#text)

***

### tint

#### Get Signature

> **get** **tint**(): `number`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1268

The tint applied to the sprite.

This can be any valid [ColorSource](../../pixi-js/type-aliases/ColorSource.md).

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

 - [Container#alpha](../../pixi-js/classes/Container.md#alpha) For transparency
 - [Container#visible](../../pixi-js/classes/Container.md#visible) For visibility control

##### Returns

`number`

#### Set Signature

> **set** **tint**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1247

##### Parameters

###### value

[`ColorSource`](../../pixi-js/type-aliases/ColorSource.md)

##### Returns

`void`

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`tint`](../../pixi-js/classes/Text.md#tint)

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

 - [Container#renderable](../../pixi-js/classes/Container.md#renderable) For render-only control
 - [Container#alpha](../../pixi-js/classes/Container.md#alpha) For transparency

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

[`Text`](../../pixi-js/classes/Text.md).[`visible`](../../pixi-js/classes/Text.md#visible)

***

### width

#### Get Signature

> **get** **width**(): `number`

Defined in: node\_modules/pixi.js/lib/scene/text/AbstractText.d.ts:387

The width of the sprite, setting this will actually modify the scale to achieve the value set.

##### Example

```ts
// Set width directly
texture.width = 200;
console.log(texture.scale.x); // Scale adjusted to match width

// For better performance when setting both width and height
texture.setSize(300, 400); // Avoids recalculating bounds twice
```

##### Returns

`number`

#### Set Signature

> **set** **width**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/scene/text/AbstractText.d.ts:388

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

##### Parameters

###### value

`number`

##### Returns

`void`

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`width`](../../pixi-js/classes/Text.md#width)

***

### worldTransform

#### Get Signature

> **get** **worldTransform**(): [`Matrix`](../../pixi-js/classes/Matrix.md)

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

[Container#localTransform](../../pixi-js/classes/Container.md#localtransform) For local space transform

##### Returns

[`Matrix`](../../pixi-js/classes/Matrix.md)

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`worldTransform`](../../pixi-js/classes/Text.md#worldtransform)

***

### x

#### Get Signature

> **get** **x**(): `number`

Defined in: [src/canvas/components/Text.ts:272](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/Text.ts#L272)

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

Defined in: [src/canvas/components/Text.ts:275](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/Text.ts#L275)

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

[`Text`](../../pixi-js/classes/Text.md).[`x`](../../pixi-js/classes/Text.md#x)

***

### xAlign

#### Get Signature

> **get** **xAlign**(): `number`

Defined in: [src/canvas/components/Text.ts:131](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/Text.ts#L131)

is a way to set the position of the element in the canvas. compared to position, align, it is a percentage used to determine the proximity from the edges of the canvas.
For example:
- if you set align to 0.5, the element will be in the center of the canvas.
- if you set align to 0, the left end and a top end of the element will be in the left end and top end of the canvas.
- if you set align to 1, the right end and a bottom end of the element will be in the right end and bottom end of the canvas.

**Important:** The [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) field does not affect the alignment.

##### Returns

`number`

#### Set Signature

> **set** **xAlign**(`value`): `void`

Defined in: [src/canvas/components/Text.ts:125](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/Text.ts#L125)

is a way to set the position of the element in the canvas. compared to position, align, it is a percentage used to determine the proximity from the edges of the canvas.
For example:
- if you set align to 0.5, the element will be in the center of the canvas.
- if you set align to 0, the left end and a top end of the element will be in the left end and top end of the canvas.
- if you set align to 1, the right end and a bottom end of the element will be in the right end and bottom end of the canvas.

**Important:** The [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) field does not affect the alignment.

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

**Important:** The [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) field does not affect the alignment.

#### Implementation of

[`AdditionalPositionsExtension`](../interfaces/AdditionalPositionsExtension.md).[`xAlign`](../interfaces/AdditionalPositionsExtension.md#xalign)

***

### y

#### Get Signature

> **get** **y**(): `number`

Defined in: [src/canvas/components/Text.ts:280](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/Text.ts#L280)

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

Defined in: [src/canvas/components/Text.ts:283](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/Text.ts#L283)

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

[`Text`](../../pixi-js/classes/Text.md).[`y`](../../pixi-js/classes/Text.md#y)

***

### yAlign

#### Get Signature

> **get** **yAlign**(): `number`

Defined in: [src/canvas/components/Text.ts:149](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/Text.ts#L149)

is a way to set the position of the element in the canvas. compared to position, align, it is a percentage used to determine the proximity from the edges of the canvas.
For example:
- if you set align to 0.5, the element will be in the center of the canvas.
- if you set align to 0, the left end and a top end of the element will be in the left end and top end of the canvas.
- if you set align to 1, the right end and a bottom end of the element will be in the right end and bottom end of the canvas.

**Important:** The [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) field does not affect the alignment.

##### Returns

`number`

#### Set Signature

> **set** **yAlign**(`value`): `void`

Defined in: [src/canvas/components/Text.ts:143](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/Text.ts#L143)

is a way to set the position of the element in the canvas. compared to position, align, it is a percentage used to determine the proximity from the edges of the canvas.
For example:
- if you set align to 0.5, the element will be in the center of the canvas.
- if you set align to 0, the left end and a top end of the element will be in the left end and top end of the canvas.
- if you set align to 1, the right end and a bottom end of the element will be in the right end and bottom end of the canvas.

**Important:** The [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) field does not affect the alignment.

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

**Important:** The [PixiContainer.pivot](../../pixi-js/classes/Container.md#pivot) field does not affect the alignment.

#### Implementation of

[`AdditionalPositionsExtension`](../interfaces/AdditionalPositionsExtension.md).[`yAlign`](../interfaces/AdditionalPositionsExtension.md#yalign)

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

[`Bounds`](../../pixi-js/classes/Bounds.md)

The bounds object to update with the calculated values.

##### currentLayer

[`RenderLayer`](../../pixi-js/classes/RenderLayer.md)

The current render layer being processed.

#### Returns

`void`

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`_getGlobalBoundsRecursive`](../../pixi-js/classes/Text.md#_getglobalboundsrecursive)

***

### \_onTouch()?

> `optional` **\_onTouch**(`now`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/GCSystem.d.ts:31

An optional callback for when an item is touched

#### Parameters

##### now

`number`

#### Returns

`void`

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`_onTouch`](../../pixi-js/classes/Text.md#_ontouch)

***

### addChild()

> **addChild**\<`U`\>(...`children`): `U`\[`0`\]

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:864

Adds one or more children to the container.
The children will be rendered as part of this container's display list.

#### Type Parameters

##### U

`U` *extends* [`ContainerChild`](../../pixi-js/type-aliases/ContainerChild.md)[]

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

[`Text`](../../pixi-js/classes/Text.md).[`addChild`](../../pixi-js/classes/Text.md#addchild)

***

### addChildAt()

> **addChildAt**\<`U`\>(`child`, `index`): `U`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:161

Adds a child to the container at a specified index. If the index is out of bounds an error will be thrown.
If the child is already in this container, it will be moved to the specified index.

When moving a child within the **same** container, `childAdded` and `added` events are
**not** emitted because the parent-child relationship hasn't changed. Events only fire when
a child is added from a different parent (or from no parent).

#### Type Parameters

##### U

`U` *extends* [`ContainerChild`](../../pixi-js/type-aliases/ContainerChild.md)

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

[`Text`](../../pixi-js/classes/Text.md).[`addChildAt`](../../pixi-js/classes/Text.md#addchildat)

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

[`AddListenerOptions`](../../pixi-js/type-aliases/AddListenerOptions.md)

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

[`Text`](../../pixi-js/classes/Text.md).[`addEventListener`](../../pixi-js/classes/Text.md#addeventlistener)

#### Call Signature

> **addEventListener**(`type`, `listener`, `options?`): `void`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:1073

##### Parameters

###### type

`string`

###### listener

`EventListenerOrEventListenerObject`

###### options?

[`AddListenerOptions`](../../pixi-js/type-aliases/AddListenerOptions.md)

##### Returns

`void`

##### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`addEventListener`](../../pixi-js/classes/Text.md#addeventlistener)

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

`PIXI.Text.addListener`

***

### collectRenderables()

> **collectRenderables**(`instructionSet`, `renderer`, `currentLayer`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/collectRenderablesMixin.d.ts:21

**`Internal`**

Collects all renderables from the container and its children, adding them to the instruction set.
This method decides whether to use a simple or advanced collection method based on the container's properties.

#### Parameters

##### instructionSet

[`InstructionSet`](../../pixi-js/classes/InstructionSet.md)

The set of instructions to which the renderables will be added.

##### renderer

[`Renderer`](../../pixi-js/type-aliases/Renderer.md)

The renderer responsible for rendering the scene.

##### currentLayer

[`RenderLayer`](../../pixi-js/classes/RenderLayer.md)

The current render layer being processed.

#### Returns

`void`

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`collectRenderables`](../../pixi-js/classes/Text.md#collectrenderables)

***

### collectRenderablesSimple()

> **collectRenderablesSimple**(`instructionSet`, `renderer`, `currentLayer`): `void`

Defined in: node\_modules/pixi.js/lib/scene/view/ViewContainer.d.ts:119

**`Internal`**

Collects renderables for the view container.

#### Parameters

##### instructionSet

[`InstructionSet`](../../pixi-js/classes/InstructionSet.md)

The instruction set to collect renderables for.

##### renderer

[`Renderer`](../../pixi-js/type-aliases/Renderer.md)

The renderer to collect renderables for.

##### currentLayer

[`RenderLayer`](../../pixi-js/classes/RenderLayer.md)

The current render layer.

#### Returns

`void`

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`collectRenderablesSimple`](../../pixi-js/classes/Text.md#collectrenderablessimple)

***

### collectRenderablesWithEffects()

> **collectRenderablesWithEffects**(`instructionSet`, `renderer`, `currentLayer`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/collectRenderablesMixin.d.ts:39

**`Internal`**

Collects renderables using an advanced method, suitable for containers with complex processing needs.
This method handles additional effects and transformations that may be applied to the renderables.

#### Parameters

##### instructionSet

[`InstructionSet`](../../pixi-js/classes/InstructionSet.md)

The set of instructions to which the renderables will be added.

##### renderer

[`Renderer`](../../pixi-js/type-aliases/Renderer.md)

The renderer responsible for rendering the scene.

##### currentLayer

[`RenderLayer`](../../pixi-js/classes/RenderLayer.md)

The current render layer being processed.

#### Returns

`void`

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`collectRenderablesWithEffects`](../../pixi-js/classes/Text.md#collectrenderableswitheffects)

***

### containsPoint()

> **containsPoint**(`point`): `boolean`

Defined in: node\_modules/pixi.js/lib/scene/text/AbstractText.d.ts:468

Checks if the object contains the given point in local coordinates.
Uses the text's bounds for hit testing.

#### Parameters

##### point

[`PointData`](../../pixi-js/interfaces/PointData.md)

The point to check in local coordinates

#### Returns

`boolean`

True if the point is within the text's bounds

#### Example

```ts
// Basic point check
const localPoint = { x: 50, y: 25 };
const contains = text.containsPoint(localPoint);
console.log('Point is inside:', contains);
```

#### See

[Container#toLocal](Container.md#tolocal) For converting global coordinates to local

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`containsPoint`](../../pixi-js/classes/Text.md#containspoint)

***

### destroy()

> **destroy**(`options?`): `void`

Defined in: node\_modules/pixi.js/lib/scene/text/AbstractText.d.ts:481

Destroys this text renderable and optionally its style texture.

#### Parameters

##### options?

[`DestroyOptions`](../../pixi-js/type-aliases/DestroyOptions.md)

Options parameter. A boolean will act as if all options
 have been set to that value

#### Returns

`void`

#### Example

```ts
// Destroys the text and its style
text.destroy({ style: true, texture: true, textureSource: true });
text.destroy(true);
text.destroy() // Destroys the text, but not its style
```

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`destroy`](../../pixi-js/classes/Text.md#destroy)

***

### disableRenderGroup()

> **disableRenderGroup**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:906

This will disable the render group for this container.

#### Returns

`void`

#### Advanced

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`disableRenderGroup`](../../pixi-js/classes/Text.md#disablerendergroup)

***

### dispatchEvent()

> **dispatchEvent**(`e`): `boolean`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:1094

Dispatch the event on this [Container](../../pixi-js/classes/Container.md) using the event's EventBoundary.

The target of the event is set to `this` and the `defaultPrevented` flag is cleared before dispatch.

#### Parameters

##### e

[`FederatedEvent`](../../pixi-js/classes/FederatedEvent.md)

The event to dispatch.

#### Returns

`boolean`

Whether the [preventDefault](../../pixi-js/classes/FederatedEvent.md#preventdefault)() method was not invoked.

#### Example

```ts
// Reuse a click event!
button.dispatchEvent(clickEvent);
```

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`dispatchEvent`](../../pixi-js/classes/Text.md#dispatchevent)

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

...[`ArgumentMap`](../../pixi-js/namespaces/EventEmitter/type-aliases/ArgumentMap.md)\<[`ContainerEvents`](../../pixi-js/interfaces/ContainerEvents.md)\<[`ContainerChild`](../../pixi-js/type-aliases/ContainerChild.md)\> & `AnyEvent`\>\[`Extract`\<`T`, keyof ContainerEvents\<ContainerChild\> \| keyof AnyEvent\>\]

#### Returns

`boolean`

#### Inherited from

`PIXI.Text.emit`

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

[`Text`](../../pixi-js/classes/Text.md).[`enableRenderGroup`](../../pixi-js/classes/Text.md#enablerendergroup)

***

### eventNames()

> **eventNames**(): (keyof ContainerEvents\<ContainerChild\> \| keyof AnyEvent)[]

Defined in: node\_modules/eventemitter3/index.d.ts:15

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

(keyof ContainerEvents\<ContainerChild\> \| keyof AnyEvent)[]

#### Inherited from

`PIXI.Text.eventNames`

***

### getBounds()

> **getBounds**(`skipUpdate?`, `bounds?`): [`Bounds`](../../pixi-js/classes/Bounds.md)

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

[`Bounds`](../../pixi-js/classes/Bounds.md)

Optional bounds to store the result of the bounds calculation

#### Returns

[`Bounds`](../../pixi-js/classes/Bounds.md)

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

 - [Container#getLocalBounds](../../pixi-js/interfaces/MeasureMixin.md#getlocalbounds) For untransformed bounds
 - [Bounds](../../pixi-js/classes/Bounds.md) For bounds properties

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`getBounds`](../../pixi-js/classes/Text.md#getbounds)

***

### getChildAt()

> **getChildAt**\<`U`\>(`index`): `U`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:85

Returns the child at the specified index.

#### Type Parameters

##### U

`U` *extends* [`ContainerChild`](../../pixi-js/type-aliases/ContainerChild.md)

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

[`Text`](../../pixi-js/classes/Text.md).[`getChildAt`](../../pixi-js/classes/Text.md#getchildat)

***

### getChildByLabel()

> **getChildByLabel**(`label`, `deep?`): [`Container`](../../pixi-js/classes/Container.md)\<[`ContainerChild`](../../pixi-js/type-aliases/ContainerChild.md)\> \| `null`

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

[`Container`](../../pixi-js/classes/Container.md)\<[`ContainerChild`](../../pixi-js/type-aliases/ContainerChild.md)\> \| `null`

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

 - [Container#getChildrenByLabel](../../pixi-js/classes/Container.md#getchildrenbylabel) For finding all matches
 - [Container#label](../../pixi-js/classes/DOMContainer.md#label) For setting labels

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`getChildByLabel`](../../pixi-js/classes/Text.md#getchildbylabel)

***

### ~~getChildByName()~~

> **getChildByName**(`label`, `deep?`): [`Container`](../../pixi-js/classes/Container.md)\<[`ContainerChild`](../../pixi-js/type-aliases/ContainerChild.md)\> \| `null`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/findMixin.d.ts:32

#### Parameters

##### label

`string` \| `RegExp`

Instance name.

##### deep?

`boolean`

Whether to search recursively

#### Returns

[`Container`](../../pixi-js/classes/Container.md)\<[`ContainerChild`](../../pixi-js/type-aliases/ContainerChild.md)\> \| `null`

The child with the specified name.

#### Deprecated

since 8.0.0

#### See

Container#getChildByLabel

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`getChildByName`](../../pixi-js/classes/Text.md#getchildbyname)

***

### getChildIndex()

> **getChildIndex**(`child`): `number`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:130

Returns the index position of a child Container instance.

#### Parameters

##### child

[`ContainerChild`](../../pixi-js/type-aliases/ContainerChild.md)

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

[`Text`](../../pixi-js/classes/Text.md).[`getChildIndex`](../../pixi-js/classes/Text.md#getchildindex)

***

### getChildrenByLabel()

> **getChildrenByLabel**(`label`, `deep?`, `out?`): [`Container`](../../pixi-js/classes/Container.md)\<[`ContainerChild`](../../pixi-js/type-aliases/ContainerChild.md)\>[]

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

[`Container`](../../pixi-js/classes/Container.md)\<[`ContainerChild`](../../pixi-js/type-aliases/ContainerChild.md)\>[]

Optional array to store matching children in

#### Returns

[`Container`](../../pixi-js/classes/Container.md)\<[`ContainerChild`](../../pixi-js/type-aliases/ContainerChild.md)\>[]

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

 - [Container#getChildByLabel](../../pixi-js/classes/Container.md#getchildbylabel) For finding first match
 - [Container#label](../../pixi-js/classes/DOMContainer.md#label) For setting labels

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`getChildrenByLabel`](../../pixi-js/classes/Text.md#getchildrenbylabel)

***

### getFastGlobalBounds()

> **getFastGlobalBounds**(`factorRenderLayers?`, `bounds?`): [`Bounds`](../../pixi-js/classes/Bounds.md)

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/getFastGlobalBoundsMixin.d.ts:23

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

[`Bounds`](../../pixi-js/classes/Bounds.md)

The output bounds object to store the result. If not provided, a new one is created.

#### Returns

[`Bounds`](../../pixi-js/classes/Bounds.md)

The computed bounds.

#### Advanced

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`getFastGlobalBounds`](../../pixi-js/classes/Text.md#getfastglobalbounds)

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

[`Text`](../../pixi-js/classes/Text.md).[`getGlobalAlpha`](../../pixi-js/classes/Text.md#getglobalalpha)

***

### getGlobalPosition()

> **getGlobalPosition**(`point?`, `skipUpdate?`): [`Point`](../../pixi-js/classes/Point.md)

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/toLocalGlobalMixin.d.ts:36

Returns the global position of the container, taking into account the container hierarchy.

#### Parameters

##### point?

[`Point`](../../pixi-js/classes/Point.md)

The optional point to write the global value to

##### skipUpdate?

`boolean`

Should we skip the update transform

#### Returns

[`Point`](../../pixi-js/classes/Point.md)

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

 - [Container#toGlobal](../../pixi-js/interfaces/ToLocalGlobalMixin.md#toglobal) For converting specific points
 - [Container#toLocal](../../pixi-js/interfaces/ToLocalGlobalMixin.md#tolocal) For converting to local space

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`getGlobalPosition`](../../pixi-js/classes/Text.md#getglobalposition)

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

[`Text`](../../pixi-js/classes/Text.md).[`getGlobalTint`](../../pixi-js/classes/Text.md#getglobaltint)

***

### getGlobalTransform()

> **getGlobalTransform**(`matrix?`, `skipUpdate?`): [`Matrix`](../../pixi-js/classes/Matrix.md)

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/getGlobalMixin.d.ts:56

Returns the global transform matrix of the container within the scene.

#### Parameters

##### matrix?

[`Matrix`](../../pixi-js/classes/Matrix.md)

Optional matrix to store the result. If not provided, a new Matrix will be created.

##### skipUpdate?

`boolean`

Performance optimization flag:
  - If false (default): Recalculates the entire transform chain for accuracy
  - If true: Uses cached worldTransform from the last render pass for better performance

#### Returns

[`Matrix`](../../pixi-js/classes/Matrix.md)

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

[`Text`](../../pixi-js/classes/Text.md).[`getGlobalTransform`](../../pixi-js/classes/Text.md#getglobaltransform)

***

### getLocalBounds()

> **getLocalBounds**(): [`Bounds`](../../pixi-js/classes/Bounds.md)

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/measureMixin.d.ts:58

Retrieves the local bounds of the container as a Bounds object.
Uses cached values when possible for better performance.

#### Returns

[`Bounds`](../../pixi-js/classes/Bounds.md)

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

 - [Container#getBounds](../../pixi-js/interfaces/MeasureMixin.md#getbounds) For world space bounds
 - [Bounds](../../pixi-js/classes/Bounds.md) For bounds properties

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`getLocalBounds`](../../pixi-js/classes/Text.md#getlocalbounds)

***

### getSize()

> **getSize**(`out?`): [`Size`](../../pixi-js/interfaces/Size.md)

Defined in: node\_modules/pixi.js/lib/scene/text/AbstractText.d.ts:426

Retrieves the size of the Text as a [Size][Size](../../pixi-js/interfaces/Size.md) object based on the texture dimensions and scale.
This is faster than getting width and height separately as it only calculates the bounds once.

#### Parameters

##### out?

[`Size`](../../pixi-js/interfaces/Size.md)

Optional object to store the size in, to avoid allocating a new object

#### Returns

[`Size`](../../pixi-js/interfaces/Size.md)

The size of the Sprite

#### Example

```ts
// Basic size retrieval
const text = new Text({
    text: 'Hello Pixi!',
    style: { fontSize: 24 }
});
const size = text.getSize();
console.log(`Size: ${size.width}x${size.height}`);

// Reuse existing size object
const reuseSize = { width: 0, height: 0 };
text.getSize(reuseSize);
```

#### See

 - [Text#width](#width) For getting just the width
 - [Text#height](#height) For getting just the height
 - [Text#setSize](#setsize) For setting both width and height

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`getSize`](../../pixi-js/classes/Text.md#getsize)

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

`PIXI.Text.listenerCount`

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

`PIXI.Text.listeners`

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

`PIXI.Text.off`

***

### on()

> **on**\<`T`\>(`event`, `fn`, `context?`): `this`

Defined in: [src/canvas/components/Text.ts:64](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/Text.ts#L64)

Add a listener for a given event.

#### Type Parameters

##### T

`T` *extends* `symbol` \| `object` & `string` \| keyof ContainerEvents\<ContainerChild\>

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

`PIXI.Text.on`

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

`PIXI.Text.once`

***

### onViewUpdate()

> **onViewUpdate**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/text/AbstractText.d.ts:470

**`Internal`**

#### Returns

`void`

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`onViewUpdate`](../../pixi-js/classes/Text.md#onviewupdate)

***

### reloadPosition()

> `protected` **reloadPosition**(): `void`

Defined in: [src/canvas/components/Text.ts:225](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/Text.ts#L225)

#### Returns

`void`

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

`PIXI.Text.removeAllListeners`

***

### removeChild()

> **removeChild**\<`U`\>(...`children`): `U`\[`0`\]

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:885

Removes one or more children from the container.
When removing multiple children, events will be triggered for each child in sequence.

#### Type Parameters

##### U

`U` *extends* [`ContainerChild`](../../pixi-js/type-aliases/ContainerChild.md)[]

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

[`Text`](../../pixi-js/classes/Text.md).[`removeChild`](../../pixi-js/classes/Text.md#removechild)

***

### removeChildAt()

> **removeChildAt**\<`U`\>(`index`): `U`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:61

Removes a child from the specified index position.

#### Type Parameters

##### U

`U` *extends* [`ContainerChild`](../../pixi-js/type-aliases/ContainerChild.md)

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

[`Text`](../../pixi-js/classes/Text.md).[`removeChildAt`](../../pixi-js/classes/Text.md#removechildat)

***

### removeChildren()

> **removeChildren**(`beginIndex?`, `endIndex?`): [`ContainerChild`](../../pixi-js/type-aliases/ContainerChild.md)[]

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:37

Removes all children from this container that are within the begin and end indexes.

#### Parameters

##### beginIndex?

`number`

The beginning position

##### endIndex?

`number`

The ending position. Default is container size

#### Returns

[`ContainerChild`](../../pixi-js/type-aliases/ContainerChild.md)[]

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

[`Text`](../../pixi-js/classes/Text.md).[`removeChildren`](../../pixi-js/classes/Text.md#removechildren)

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

[`RemoveListenerOptions`](../../pixi-js/type-aliases/RemoveListenerOptions.md)

The original listener options.
This is required to deregister a capture phase listener.

##### Returns

`void`

##### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`removeEventListener`](../../pixi-js/classes/Text.md#removeeventlistener)

#### Call Signature

> **removeEventListener**(`type`, `listener`, `options?`): `void`

Defined in: node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:1083

##### Parameters

###### type

`string`

###### listener

`EventListenerOrEventListenerObject`

###### options?

[`RemoveListenerOptions`](../../pixi-js/type-aliases/RemoveListenerOptions.md)

##### Returns

`void`

##### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`removeEventListener`](../../pixi-js/classes/Text.md#removeeventlistener)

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

[`Text`](../../pixi-js/classes/Text.md).[`removeFromParent`](../../pixi-js/classes/Text.md#removefromparent)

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

`PIXI.Text.removeListener`

***

### reparentChild()

> **reparentChild**\<`U`\>(...`child`): `U`\[`0`\]

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:224

Reparent a child or multiple children to this container while preserving their world transform.
This ensures that the visual position and rotation of the children remain the same even when changing parents.

#### Type Parameters

##### U

`U` *extends* [`ContainerChild`](../../pixi-js/type-aliases/ContainerChild.md)[]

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

[`Text`](../../pixi-js/classes/Text.md).[`reparentChild`](../../pixi-js/classes/Text.md#reparentchild)

***

### reparentChildAt()

> **reparentChildAt**\<`U`\>(`child`, `index`): `U`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:243

Reparent the child to this container at the specified index while preserving its world transform.
This ensures that the visual position and rotation of the child remain the same even when changing parents.

#### Type Parameters

##### U

`U` *extends* [`ContainerChild`](../../pixi-js/type-aliases/ContainerChild.md)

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

[`Text`](../../pixi-js/classes/Text.md).[`reparentChildAt`](../../pixi-js/classes/Text.md#reparentchildat)

***

### replaceChild()

> **replaceChild**\<`U`, `T`\>(`oldChild`, `newChild`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:249

Replace a child in the container with a new child. Copying the local transform from the old child to the new one.

#### Type Parameters

##### U

`U` *extends* [`ContainerChild`](../../pixi-js/type-aliases/ContainerChild.md)

##### T

`T` *extends* [`ContainerChild`](../../pixi-js/type-aliases/ContainerChild.md)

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

[`Text`](../../pixi-js/classes/Text.md).[`replaceChild`](../../pixi-js/classes/Text.md#replacechild)

***

### setChildIndex()

> **setChildIndex**(`child`, `index`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:108

Changes the position of an existing child in the container.

#### Parameters

##### child

[`ContainerChild`](../../pixi-js/type-aliases/ContainerChild.md)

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

[`Text`](../../pixi-js/classes/Text.md).[`setChildIndex`](../../pixi-js/classes/Text.md#setchildindex)

***

### setFromMatrix()

> **setFromMatrix**(`matrix`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1223

Updates the local transform properties by decomposing the given matrix.
Extracts position, scale, rotation, and skew from a transformation matrix.

#### Parameters

##### matrix

[`Matrix`](../../pixi-js/classes/Matrix.md)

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
 - [Matrix#decompose](../../pixi-js/classes/Matrix.md#decompose) For matrix decomposition details

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`setFromMatrix`](../../pixi-js/classes/Text.md#setfrommatrix)

***

### setMask()

> **setMask**(`options`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/effectsMixin.d.ts:229

Used to set mask and control mask options on a display object.
Allows for more detailed control over masking behavior compared to the mask property.

#### Parameters

##### options

`Partial`\<[`MaskOptionsAndMask`](../../pixi-js/interfaces/MaskOptionsAndMask.md)\>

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

 - [Container#mask](../../pixi-js/interfaces/EffectsMixin.md#mask) For simple masking
 - [MaskOptionsAndMask](../../pixi-js/interfaces/MaskOptionsAndMask.md) For full options API
 - [MaskOptions#channel](../../pixi-js/interfaces/MaskOptions.md#channel) For channel selection

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`setMask`](../../pixi-js/classes/Text.md#setmask)

***

### setMemory()

> **setMemory**(`value`): `Promise`\<`void`\>

Defined in: [src/canvas/components/Text.ts:59](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/components/Text.ts#L59)

This method set the memory of the canvas element.

#### Parameters

##### value

[`TextMemory`](../interfaces/TextMemory.md)

#### Returns

`Promise`\<`void`\>

#### Throws

when the method is not overridden in the subclass.

#### Implementation of

[`CanvasBaseItem`](CanvasBaseItem.md).[`setMemory`](CanvasBaseItem.md#setmemory)

***

### setSize()

> **setSize**(`value`, `height?`): `void`

Defined in: node\_modules/pixi.js/lib/scene/text/AbstractText.d.ts:453

Sets the size of the Text to the specified width and height.
This is faster than setting width and height separately as it only recalculates bounds once.

#### Parameters

##### value

`number` \| [`Optional`](../../pixi-js/type-aliases/Optional.md)\<[`Size`](../../pixi-js/interfaces/Size.md), `"height"`\>

This can be either a number or a [Size](../../pixi-js/interfaces/Size.md) object

##### height?

`number`

The height to set. Defaults to the value of `width` if not provided

#### Returns

`void`

#### Example

```ts
// Basic size setting
const text = new Text({
   text: 'Hello Pixi!',
   style: { fontSize: 24 }
});
text.setSize(100, 200); // Width: 100, Height: 200

// Set uniform size
text.setSize(100); // Sets both width and height to 100

// Set size with object
text.setSize({
    width: 200,
    height: 300
});
```

#### See

 - [Text#width](#width) For setting width only
 - [Text#height](#height) For setting height only

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`setSize`](../../pixi-js/classes/Text.md#setsize)

***

### swapChildren()

> **swapChildren**\<`U`\>(`child`, `child2`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:187

Swaps the position of 2 Containers within this container.

#### Type Parameters

##### U

`U` *extends* [`ContainerChild`](../../pixi-js/type-aliases/ContainerChild.md)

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

[`Text`](../../pixi-js/classes/Text.md).[`swapChildren`](../../pixi-js/classes/Text.md#swapchildren)

***

### toGlobal()

> **toGlobal**\<`P`\>(`position`, `point?`, `skipUpdate?`): `P`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/toLocalGlobalMixin.d.ts:64

Calculates the global position of a point relative to this container.
Takes into account the container hierarchy and transforms.

#### Type Parameters

##### P

`P` *extends* [`PointData`](../../pixi-js/interfaces/PointData.md) = [`Point`](../../pixi-js/classes/Point.md)

#### Parameters

##### position

[`PointData`](../../pixi-js/interfaces/PointData.md)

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

 - [Container#toLocal](../../pixi-js/interfaces/ToLocalGlobalMixin.md#tolocal) For reverse conversion
 - [Container#getGlobalPosition](../../pixi-js/interfaces/ToLocalGlobalMixin.md#getglobalposition) For container position

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`toGlobal`](../../pixi-js/classes/Text.md#toglobal)

***

### toLocal()

> **toLocal**\<`P`\>(`position`, `from?`, `point?`, `skipUpdate?`): `P`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/toLocalGlobalMixin.d.ts:100

Calculates the local position of the container relative to another point.
Converts coordinates from any coordinate space to this container's local coordinate space.

#### Type Parameters

##### P

`P` *extends* [`PointData`](../../pixi-js/interfaces/PointData.md) = [`Point`](../../pixi-js/classes/Point.md)

#### Parameters

##### position

[`PointData`](../../pixi-js/interfaces/PointData.md)

The world origin to calculate from

##### from?

[`Container`](../../pixi-js/classes/Container.md)\<[`ContainerChild`](../../pixi-js/type-aliases/ContainerChild.md)\>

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

 - [Container#toGlobal](../../pixi-js/interfaces/ToLocalGlobalMixin.md#toglobal) For reverse conversion
 - [Container#getGlobalPosition](../../pixi-js/interfaces/ToLocalGlobalMixin.md#getglobalposition) For container position

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`toLocal`](../../pixi-js/classes/Text.md#tolocal)

***

### unload()

> **unload**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/view/ViewContainer.d.ts:110

Unloads the GPU data from the view.

#### Returns

`void`

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`unload`](../../pixi-js/classes/Text.md#unload)

***

### updateLocalTransform()

> **updateLocalTransform**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1225

Updates the local transform.

#### Returns

`void`

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`updateLocalTransform`](../../pixi-js/classes/Text.md#updatelocaltransform)

***

### updateTransform()

> **updateTransform**(`opts`): `this`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:1195

Updates the transform properties of the container.
Allows partial updates of transform properties for optimized manipulation.

#### Parameters

##### opts

`Partial`\<[`UpdateTransformOptions`](../../pixi-js/interfaces/UpdateTransformOptions.md)\>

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
 - [Container#position](../../pixi-js/classes/Container.md#position) For direct position access

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`updateTransform`](../../pixi-js/classes/Text.md#updatetransform)

***

### ~~mixin()~~

> `static` **mixin**(`source`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:605

Mixes all enumerable properties and methods from a source object to Container.

#### Parameters

##### source

[`Dict`](../../pixi-js/type-aliases/Dict.md)\<`any`\>

The source of properties and methods to mix in.

#### Returns

`void`

#### Deprecated

since 8.8.0

#### Inherited from

[`Text`](../../pixi-js/classes/Text.md).[`mixin`](../../pixi-js/classes/Text.md#mixin)
