[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / AnimatedSprite

# Class: AnimatedSprite

Defined in: [src/canvas/components/AnimatedSprite.ts:87](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L87)

This class is a extension of the [PIXI.AnimatedSprite class](https://pixijs.com/8.x/examples/sprite/animated-sprite-jet),
it has the same properties and methods, but it has the ability to be saved and loaded by the Pixi’VN library.

The frames are described by an [AnimatedSpriteSource](../interfaces/AnimatedSpriteSource.md) (spritesheet alias, animation name, frame names), so they
can be saved and rebuilt on restore. You need to use [load](#load) to load the frames.
This class is used for functions like [addAnimatedSprite](../functions/addAnimatedSprite.md) and [showAnimatedSprite](../functions/showAnimatedSprite.md).

The `onComplete`, `onFrameChange` and `onLoop` callbacks can't be passed in the options, because they can't be saved. Listen to the
`"complete"`, `"frameChange"` and `"loop"` events (see [AnimatedSpriteEventType](../type-aliases/AnimatedSpriteEventType.md)) with `.on(...)` and a handler
registered with `eventDecorator`:
```ts
class Events {
    \@eventDecorator()
    static removeExplosion(component: AnimatedSprite) {
        canvas.remove(component.label);
    }
}
explosion.on("complete", Events.removeExplosion);
```

## Examples

```ts
Assets.add({ alias: "explosion", src: "https://pixijs.com/assets/spritesheet/mc.json" });

const explosion = new AnimatedSprite(
    { anchor: 0.5, align: 0.5, animationSpeed: 0.5, autoPlay: true },
    { spritesheet: "explosion" },
);
await explosion.load();
canvas.add("explosion", explosion);
```

```ts
Assets.add({ alias: "fighter", src: "https://pixijs.com/assets/spritesheet/fighter.json" });

// the alias of the component is also the alias of the spritesheet
const fighter = addAnimatedSprite("fighter", { loop: true });
await fighter.load();
fighter.play();
// a different alias for the component
const myFighter = await showAnimatedSprite("myFighter", "fighter", { xAlign: 1 });
```

## Extends

- `AnimatedSprite`

## Implements

- [`CanvasBaseItem`](CanvasBaseItem.md)\<[`AnimatedSpriteMemory`](../interfaces/AnimatedSpriteMemory.md)\>
- [`ListenerExtension`](../interfaces/ListenerExtension.md)
- [`AdditionalPositionsExtension`](../interfaces/AdditionalPositionsExtension.md)
- `SystemPausable`

## Constructors

### Constructor

> **new AnimatedSprite**(`options?`, `source?`): `AnimatedSprite`

Defined in: [src/canvas/components/AnimatedSprite.ts:99](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L99)

#### Parameters

##### options?

[`AnimatedSpriteOptions`](../interfaces/AnimatedSpriteOptions.md)

The options for the component.

##### source?

[`AnimatedSpriteSource`](../interfaces/AnimatedSpriteSource.md)

The description of the frames, used by [load](#load). If you have initialized the "asset matrix", you can use the aliases of the assets.

#### Returns

`AnimatedSprite`

#### Overrides

`PIXI.AnimatedSprite.constructor`

## Properties

### \_\_devtoolIgnore?

> `optional` **\_\_devtoolIgnore?**: `boolean`

Defined in: node\_modules/.bun/@pixi+devtools@2.0.1+b331c2047d30fd47/node\_modules/@pixi/devtools/global.d.ts:35

#### Inherited from

`PIXI.AnimatedSprite.__devtoolIgnore`

***

### \_\_devtoolIgnoreChildren?

> `optional` **\_\_devtoolIgnoreChildren?**: `string`

Defined in: node\_modules/.bun/@pixi+devtools@2.0.1+b331c2047d30fd47/node\_modules/@pixi/devtools/global.d.ts:36

#### Inherited from

`PIXI.AnimatedSprite.__devtoolIgnoreChildren`

***

### \_\_devtoolLocked?

> `optional` **\_\_devtoolLocked?**: `boolean`

Defined in: node\_modules/.bun/@pixi+devtools@2.0.1+b331c2047d30fd47/node\_modules/@pixi/devtools/global.d.ts:37

#### Inherited from

`PIXI.AnimatedSprite.__devtoolLocked`

***

### \_anchor

> `readonly` **\_anchor**: `ObservablePoint`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite/Sprite.d.ts:155

**`Internal`**

#### Inherited from

`PIXI.AnimatedSprite._anchor`

***

### \_bounds

> `protected` **\_bounds**: `Bounds`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/view/ViewContainer.d.ts:59

#### Inherited from

`PIXI.AnimatedSprite._bounds`

***

### \_boundsDirty

> `protected` **\_boundsDirty**: `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/view/ViewContainer.d.ts:60

#### Inherited from

`PIXI.AnimatedSprite._boundsDirty`

***

### \_cx

> **\_cx**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:751

**`Internal`**

The X-coordinate value of the normalized local X axis,
the first column of the local transformation matrix without a scale.

#### Inherited from

`PIXI.AnimatedSprite._cx`

***

### \_cy

> **\_cy**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:763

**`Internal`**

The X-coordinate value of the normalized local Y axis,
the second column of the local transformation matrix without a scale.

#### Inherited from

`PIXI.AnimatedSprite._cy`

***

### \_gcData?

> `optional` **\_gcData?**: `GCData`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/view/ViewContainer.d.ts:54

**`Internal`**

#### Inherited from

`PIXI.AnimatedSprite._gcData`

***

### \_gcLastUsed

> **\_gcLastUsed**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/view/ViewContainer.d.ts:58

**`Internal`**

#### Inherited from

`PIXI.AnimatedSprite._gcLastUsed`

***

### \_gpuData

> **\_gpuData**: `Record`\<`number`, `GPU_DATA`\>

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/view/ViewContainer.d.ts:52

**`Internal`**

#### Inherited from

`PIXI.AnimatedSprite._gpuData`

***

### \_lastUsed

> **\_lastUsed**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/view/ViewContainer.d.ts:50

**`Internal`**

#### Inherited from

`PIXI.AnimatedSprite._lastUsed`

***

### \_pivot

> **\_pivot**: `ObservablePoint`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:734

**`Internal`**

The pivot point of the container that it rotates around.

#### Inherited from

`PIXI.AnimatedSprite._pivot`

***

### \_position

> **\_position**: `ObservablePoint`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:724

**`Internal`**

The coordinate of the object relative to the local coordinates of the parent.

#### Inherited from

`PIXI.AnimatedSprite._position`

***

### \_roundPixels

> **\_roundPixels**: `0` \| `1`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/view/ViewContainer.d.ts:48

**`Internal`**

#### Inherited from

`PIXI.AnimatedSprite._roundPixels`

***

### \_scale

> **\_scale**: `ObservablePoint`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:729

**`Internal`**

The scale factor of the object.

#### Inherited from

`PIXI.AnimatedSprite._scale`

***

### \_skew

> **\_skew**: `ObservablePoint`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:745

**`Internal`**

The skew amount, on the x and y axis.

#### Inherited from

`PIXI.AnimatedSprite._skew`

***

### \_sx

> **\_sx**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:757

**`Internal`**

The Y-coordinate value of the normalized local X axis,
the first column of the local transformation matrix without a scale.

#### Inherited from

`PIXI.AnimatedSprite._sx`

***

### \_sy

> **\_sy**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:769

**`Internal`**

The Y-coordinate value of the normalized local Y axis,
the second column of the local transformation matrix without a scale.

#### Inherited from

`PIXI.AnimatedSprite._sy`

***

### \_texture

> **\_texture**: `Texture`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite/Sprite.d.ts:157

**`Internal`**

#### Inherited from

`PIXI.AnimatedSprite._texture`

***

### \_zIndex

> **\_zIndex**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/sortMixin.d.ts:60

**`Internal`**

#### Inherited from

`PIXI.AnimatedSprite._zIndex`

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

`PIXI.AnimatedSprite.accessible`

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

`PIXI.AnimatedSprite.accessibleChildren`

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

`PIXI.AnimatedSprite.accessibleHint`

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

`PIXI.AnimatedSprite.accessiblePointerEvents`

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

`PIXI.AnimatedSprite.accessibleText`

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

`PIXI.AnimatedSprite.accessibleTitle`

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

`PIXI.AnimatedSprite.accessibleType`

***

### allowChildren

> **allowChildren**: `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/view/ViewContainer.d.ts:46

**`Internal`**

#### Inherited from

`PIXI.AnimatedSprite.allowChildren`

***

### animationSpeed

> **animationSpeed**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite-animated/AnimatedSprite.d.ts:278

The speed that the AnimatedSprite will play at. Higher is faster, lower is slower.

#### Example

```ts
// Create a sprite with normal speed animation
const sprite = new AnimatedSprite({
    textures: [
        Texture.from('walk1.png'),
        Texture.from('walk2.png'),
        Texture.from('walk3.png')
    ],
    animationSpeed: 1 // Default speed
});

// Slow down the animation
sprite.animationSpeed = 0.5;

// Speed up the animation
sprite.animationSpeed = 2;

// Reverse the animation
sprite.animationSpeed = -1;

// Stop the animation
sprite.animationSpeed = 0;
```

#### Default

```ts
1
```

#### See

 - [AnimatedSprite#currentFrame](#currentframe) For the current frame index
 - [AnimatedSprite#totalFrames](#totalframes) For total number of frames

#### Inherited from

`PIXI.AnimatedSprite.animationSpeed`

***

### autoGarbageCollect

> **autoGarbageCollect**: `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/view/ViewContainer.d.ts:56

If set to true, the resource will be garbage collected automatically when it is not used.

#### Inherited from

`PIXI.AnimatedSprite.autoGarbageCollect`

***

### batched

> **batched**: `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite/Sprite.d.ts:153

**`Internal`**

#### Inherited from

`PIXI.AnimatedSprite.batched`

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

`PIXI.AnimatedSprite.boundsArea`

***

### ~~cacheAsBitmap~~

> **cacheAsBitmap**: `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/cacheAsTextureMixin.d.ts:61

Legacy property for backwards compatibility with PixiJS v7 and below.
Use `cacheAsTexture` instead.

#### Deprecated

since 8.0.0

#### Inherited from

`PIXI.AnimatedSprite.cacheAsBitmap`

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

 - [Container#updateCacheTexture](Container.md#updatecachetexture) For updating cached content
 - [Container#isCachedAsTexture](VideoSprite.md#iscachedastexture) For checking cache state

#### Inherited from

`PIXI.AnimatedSprite.cacheAsTexture`

***

### canBundle

> `readonly` **canBundle**: `true` = `true`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/view/ViewContainer.d.ts:44

**`Internal`**

#### Inherited from

`PIXI.AnimatedSprite.canBundle`

***

### children

> `readonly` **children**: `ContainerChild`[]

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

 - [Container#addChild](Container.md#addchild) For adding children
 - [Container#removeChild](Container.md#removechild) For removing children

#### Inherited from

`PIXI.AnimatedSprite.children`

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

`PIXI.AnimatedSprite.cullable`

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

`PIXI.AnimatedSprite.cullableChildren`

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

`PIXI.AnimatedSprite.cullArea`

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

`PIXI.AnimatedSprite.cursor`

***

### depthOfChildModified

> **depthOfChildModified**: () => `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/sortMixin.d.ts:74

**`Internal`**

#### Returns

`void`

#### Inherited from

`PIXI.AnimatedSprite.depthOfChildModified`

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

[Container#destroy](Container.md#destroy) For destroying objects

#### Inherited from

`PIXI.AnimatedSprite.destroyed`

***

### effects?

> `optional` **effects?**: `Effect`[]

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/effectsMixin.d.ts:183

todo Needs docs

#### Advanced

#### Inherited from

`PIXI.AnimatedSprite.effects`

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

`PIXI.AnimatedSprite.eventMode`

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

 - [Container#filters](Container.md#filters) For applying filters
 - [Rectangle](../variables/Rectangle.md) For area definition

#### Inherited from

`PIXI.AnimatedSprite.filterArea`

***

### globalDisplayStatus

> **globalDisplayStatus**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:798

**`Internal`**

#### Inherited from

`PIXI.AnimatedSprite.globalDisplayStatus`

***

### groupAlpha

> **groupAlpha**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:780

**`Internal`**

#### Inherited from

`PIXI.AnimatedSprite.groupAlpha`

***

### groupBlendMode

> **groupBlendMode**: `BLEND_MODES`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:788

**`Internal`**

#### Inherited from

`PIXI.AnimatedSprite.groupBlendMode`

***

### groupColor

> **groupColor**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:782

**`Internal`**

#### Inherited from

`PIXI.AnimatedSprite.groupColor`

***

### groupColorAlpha

> **groupColorAlpha**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:784

**`Internal`**

#### Inherited from

`PIXI.AnimatedSprite.groupColorAlpha`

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

`PIXI.AnimatedSprite.groupTransform`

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

`PIXI.AnimatedSprite.hitArea`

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

`PIXI.AnimatedSprite.interactive`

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

`PIXI.AnimatedSprite.interactiveChildren`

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

 - [Container#cacheAsTexture](Container.md#cacheastexture) For enabling caching
 - [Container#updateCacheTexture](Container.md#updatecachetexture) For updating cache

#### Inherited from

`PIXI.AnimatedSprite.isCachedAsTexture`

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

`PIXI.AnimatedSprite.isInteractive`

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

`PIXI.AnimatedSprite.layerParentId`

***

### localAlpha

> **localAlpha**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:778

**`Internal`**

#### Inherited from

`PIXI.AnimatedSprite.localAlpha`

***

### localBlendMode

> **localBlendMode**: `BLEND_MODES`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:786

**`Internal`**

#### Inherited from

`PIXI.AnimatedSprite.localBlendMode`

***

### localColor

> **localColor**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:776

**`Internal`**

#### Inherited from

`PIXI.AnimatedSprite.localColor`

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

`PIXI.AnimatedSprite.localDisplayStatus`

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

`PIXI.AnimatedSprite.localTransform`

***

### loop

> **loop**: `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite-animated/AnimatedSprite.d.ts:307

Whether or not the animation repeats after playing.
When true, the animation will restart from the beginning after reaching the last frame.
When false, the animation will stop on the last frame.

#### Example

```ts
// Create a looping animation
const sprite = new AnimatedSprite({
    textures: [
        Texture.from('walk1.png'),
        Texture.from('walk2.png'),
        Texture.from('walk3.png')
    ],
    loop: true // Will repeat
});

// Play animation once
sprite.loop = false;
sprite.onComplete = () => console.log('Animation finished!');
sprite.play();

// Toggle looping at runtime
sprite.loop = !sprite.loop;
```

#### Default

```ts
true
```

#### See

 - [AnimatedSprite#onComplete](#oncomplete) Callback when non-looping animation completes
 - [AnimatedSprite#onLoop](#onloop) Callback when animation loops

#### Inherited from

`PIXI.AnimatedSprite.loop`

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

`PIXI.AnimatedSprite.mask`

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

`PIXI.AnimatedSprite.name`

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

`PIXI.AnimatedSprite.onclick`

***

### onComplete?

> `optional` **onComplete?**: () => `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite-animated/AnimatedSprite.d.ts:331

User-assigned function to call when an AnimatedSprite finishes playing.

This function is called when the animation reaches the end and stops playing.
If the animation is set to loop, this function will not be called.

#### Returns

`void`

#### Example

```ts
animation.onComplete = () => {
    // Finished!
};
```

#### Inherited from

`PIXI.AnimatedSprite.onComplete`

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

`PIXI.AnimatedSprite.oncontextmenu`

***

### onEventsHandlers

> `readonly` **onEventsHandlers**: [`OnEventsHandlers`](../interfaces/OnEventsHandlers.md) = `{}`

Defined in: [src/canvas/components/AnimatedSprite.ts:292](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L292)

ListenerExtension

#### Implementation of

[`ListenerExtension`](../interfaces/ListenerExtension.md).[`onEventsHandlers`](../interfaces/ListenerExtension.md#oneventshandlers)

***

### onFrameChange?

> `optional` **onFrameChange?**: (`currentFrame`) => `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite-animated/AnimatedSprite.d.ts:342

User-assigned function to call when an AnimatedSprite changes which texture is being rendered.

This function is called every time the current frame changes during playback.
It receives the current frame index as an argument.

#### Parameters

##### currentFrame

`number`

#### Returns

`void`

#### Example

```ts
animation.onFrameChange = () => {
    // Updated!
};
```

#### Inherited from

`PIXI.AnimatedSprite.onFrameChange`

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

`PIXI.AnimatedSprite.onglobalmousemove`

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

`PIXI.AnimatedSprite.onglobalpointermove`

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

`PIXI.AnimatedSprite.onglobaltouchmove`

***

### onLoop?

> `optional` **onLoop?**: () => `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite-animated/AnimatedSprite.d.ts:351

User-assigned function to call when `loop` is true, and an AnimatedSprite is played and
loops around to start again.

#### Returns

`void`

#### Example

```ts
animation.onLoop = () => {
    // Looped!
};
```

#### Inherited from

`PIXI.AnimatedSprite.onLoop`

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

`PIXI.AnimatedSprite.onmousedown`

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

`PIXI.AnimatedSprite.onmouseenter`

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

`PIXI.AnimatedSprite.onmouseleave`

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

`PIXI.AnimatedSprite.onmousemove`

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

`PIXI.AnimatedSprite.onmouseout`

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

`PIXI.AnimatedSprite.onmouseover`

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

`PIXI.AnimatedSprite.onmouseup`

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

`PIXI.AnimatedSprite.onmouseupoutside`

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

`PIXI.AnimatedSprite.onpointercancel`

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

`PIXI.AnimatedSprite.onpointerdown`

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

`PIXI.AnimatedSprite.onpointerenter`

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

`PIXI.AnimatedSprite.onpointerleave`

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

`PIXI.AnimatedSprite.onpointermove`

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

`PIXI.AnimatedSprite.onpointerout`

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

`PIXI.AnimatedSprite.onpointerover`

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

`PIXI.AnimatedSprite.onpointertap`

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

`PIXI.AnimatedSprite.onpointerup`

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

`PIXI.AnimatedSprite.onpointerupoutside`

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

`PIXI.AnimatedSprite.onrightclick`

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

`PIXI.AnimatedSprite.onrightdown`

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

`PIXI.AnimatedSprite.onrightup`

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

`PIXI.AnimatedSprite.onrightupoutside`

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

`PIXI.AnimatedSprite.ontap`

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

`PIXI.AnimatedSprite.ontouchcancel`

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

`PIXI.AnimatedSprite.ontouchend`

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

`PIXI.AnimatedSprite.ontouchendoutside`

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

`PIXI.AnimatedSprite.ontouchmove`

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

`PIXI.AnimatedSprite.ontouchstart`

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

`PIXI.AnimatedSprite.onwheel`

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

 - [Container#addChild](Container.md#addchild) For adding to a parent
 - [Container#removeChild](Container.md#removechild) For removing from parent

#### Inherited from

`PIXI.AnimatedSprite.parent`

***

### parentRenderLayer

> `readonly` **parentRenderLayer**: `RenderLayer` \| `null`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:672

The RenderLayer this container belongs to, if any.
If it belongs to a RenderLayer, it will be rendered from the RenderLayer's position in the scene.

#### Advanced

#### Inherited from

`PIXI.AnimatedSprite.parentRenderLayer`

***

### pixivnId

> `readonly` **pixivnId**: `string` = `CANVAS_ANIMATED_SPRITE_ID`

Defined in: [src/canvas/components/AnimatedSprite.ts:123](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L123)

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

`PIXI.AnimatedSprite.relativeGroupTransform`

***

### renderPipeId

> `readonly` **renderPipeId**: `string`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite/Sprite.d.ts:151

**`Internal`**

#### Inherited from

`PIXI.AnimatedSprite.renderPipeId`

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

`PIXI.AnimatedSprite.sortChildren`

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

### systemPaused

> **systemPaused**: `boolean` = `false`

Defined in: [src/canvas/components/AnimatedSprite.ts:274](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L274)

**`Internal`**

`true` while `canvas.pause()` suspends this component: its frame doesn't change, but [playing](#playing)
keeps the requested playback state, so `play()`, `stop()`, `gotoAndStop()`, ... called meanwhile
apply when `canvas.resume()` ends the suspension (if the component was removed from the game
layer meanwhile, it is stopped instead).

#### Implementation of

`SystemPausable.systemPaused`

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

`PIXI.AnimatedSprite.tabIndex`

***

### uid

> `readonly` **uid**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:610

**`Internal`**

unique id for this container

#### Inherited from

`PIXI.AnimatedSprite.uid`

***

### updateAnchor

> **updateAnchor**: `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite-animated/AnimatedSprite.d.ts:318

Update anchor to [Texture's defaultAnchor]Texture#defaultAnchor when frame changes.

Useful with [sprite sheet animations]Spritesheet#animations created with tools.
Changing anchor for each frame allows to pin sprite origin to certain moving feature
of the frame (e.g. left foot).

> [!NOTE] Enabling this will override any previously set `anchor` on each frame change.

#### Default

```ts
false
```

#### Inherited from

`PIXI.AnimatedSprite.updateAnchor`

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

`PIXI.AnimatedSprite.updateCacheTexture`

***

### updateTick

> **updateTick**: `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:674

**`Internal`**

#### Inherited from

`PIXI.AnimatedSprite.updateTick`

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
 - [Container#sortChildren](Container.md#sortchildren) For manual sorting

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

`PIXI.AnimatedSprite.prefixed`

## Accessors

### align

#### Get Signature

> **get** **align**(): `number` \| `Partial`\<`PointData`\>

Defined in: [src/canvas/components/AnimatedSprite.ts:331](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L331)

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

Defined in: [src/canvas/components/AnimatedSprite.ts:319](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L319)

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

`PIXI.AnimatedSprite.alpha`

***

### anchor

#### Get Signature

> **get** **anchor**(): `ObservablePoint`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite/Sprite.d.ts:256

The anchor sets the origin point of the sprite. The default value is taken from the [Texture](../variables/Texture.md)
and passed to the constructor.

- The default is `(0,0)`, this means the sprite's origin is the top left.
- Setting the anchor to `(0.5,0.5)` means the sprite's origin is centered.
- Setting the anchor to `(1,1)` would mean the sprite's origin point will be the bottom right corner.

If you pass only single parameter, it will set both x and y to the same value as shown in the example below.

##### Example

```ts
// Center the anchor point
sprite.anchor = 0.5; // Sets both x and y to 0.5
sprite.position.set(400, 300); // Sprite will be centered at this position

// Set specific x/y anchor points
sprite.anchor = {
    x: 1, // Right edge
    y: 0  // Top edge
};

// Using individual coordinates
sprite.anchor.set(0.5, 1); // Center-bottom

// For rotation around center
sprite.anchor.set(0.5);
sprite.rotation = Math.PI / 4; // 45 degrees around center

// For scaling from center
sprite.anchor.set(0.5);
sprite.scale.set(2); // Scales from center point
```

##### Returns

`ObservablePoint`

#### Set Signature

> **set** **anchor**(`value`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite/Sprite.d.ts:257

##### Parameters

###### value

`number` \| `PointData`

##### Returns

`void`

#### Inherited from

`PIXI.AnimatedSprite.anchor`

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

`PIXI.AnimatedSprite.angle`

***

### autoUpdate

#### Get Signature

> **get** **autoUpdate**(): `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite-animated/AnimatedSprite.d.ts:703

Controls whether the animation automatically updates using the shared ticker.
When enabled, the animation will update on each frame. When disabled, you must
manually call update() to advance the animation.

##### Example

```ts
// Create sprite with auto-update disabled
const sprite = new AnimatedSprite({
    textures: [],
    autoUpdate: false
});

// Manual update with app ticker
app.ticker.add((ticker) => {
    sprite.update(ticker);
});

// Enable auto-update later
sprite.autoUpdate = true;
```

##### Default

```ts
true
```

##### See

 - [AnimatedSprite#update](#update) For manual animation updates
 - [Ticker](../interfaces/TickerValue.md) For the timing system

##### Returns

`boolean`

#### Set Signature

> **set** **autoUpdate**(`value`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite-animated/AnimatedSprite.d.ts:704

##### Parameters

###### value

`boolean`

##### Returns

`void`

#### Inherited from

`PIXI.AnimatedSprite.autoUpdate`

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

`PIXI.AnimatedSprite.blendMode`

***

### bounds

#### Get Signature

> **get** **bounds**(): `Bounds`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/view/ViewContainer.d.ts:74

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

Bounds For bounds operations

##### Returns

`Bounds`

The rectangular bounds of the view

#### Inherited from

`PIXI.AnimatedSprite.bounds`

***

### currentFrame

#### Get Signature

> **get** **currentFrame**(): `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite-animated/AnimatedSprite.d.ts:657

Gets or sets the current frame index of the animation.
When setting, the value will be clamped between 0 and totalFrames - 1.

##### Example

```ts
// Create an animated sprite
const sprite = new AnimatedSprite({
    textures: [
        Texture.from('walk1.png'),
        Texture.from('walk2.png'),
        Texture.from('walk3.png')
    ]
});

// Get current frame
console.log(sprite.currentFrame); // 0

// Set specific frame
sprite.currentFrame = 1; // Show second frame

// Use with frame callbacks
sprite.onFrameChange = (frame) => {
    console.log(`Now showing frame: ${frame}`);
};
sprite.currentFrame = 2;
```

##### Throws

If attempting to set a frame index out of bounds

##### See

 - [AnimatedSprite#totalFrames](#totalframes) For the total number of frames
 - [AnimatedSprite#gotoAndPlay](#gotoandplay) For playing from a specific frame
 - [AnimatedSprite#gotoAndStop](#gotoandstop) For stopping at a specific frame

##### Returns

`number`

#### Set Signature

> **set** **currentFrame**(`value`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite-animated/AnimatedSprite.d.ts:658

##### Parameters

###### value

`number`

##### Returns

`void`

#### Inherited from

`PIXI.AnimatedSprite.currentFrame`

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

`PIXI.AnimatedSprite.filters`

***

### haveEmptyTexture

#### Get Signature

> **get** **haveEmptyTexture**(): `boolean`

Defined in: [src/canvas/components/AnimatedSprite.ts:263](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L263)

Check if the frames are not loaded yet.

##### Returns

`boolean`

A boolean that is true if the component only has the empty placeholder frame.

***

### height

#### Get Signature

> **get** **height**(): `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite/Sprite.d.ts:300

The height of the sprite, setting this will actually modify the scale to achieve the value set.

##### Example

```ts
// Set height directly
sprite.height = 150;
console.log(sprite.scale.y); // Scale adjusted to match height

// Set height while preserving aspect ratio
const ratio = sprite.width / sprite.height;
sprite.height = 200;
sprite.width = 200 * ratio;

// For better performance when setting both width and height
sprite.setSize(300, 400); // Avoids recalculating bounds twice

// Reset to original texture size
sprite.height = sprite.texture.orig.height;
```

##### Returns

`number`

#### Set Signature

> **set** **height**(`value`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite/Sprite.d.ts:301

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

`PIXI.AnimatedSprite.height`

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

`PIXI.AnimatedSprite.isRenderable`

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

`PIXI.AnimatedSprite.isRenderGroup`

***

### loadIsStarted

#### Get Signature

> **get** **loadIsStarted**(): `boolean`

Defined in: [src/canvas/components/AnimatedSprite.ts:190](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L190)

##### Returns

`boolean`

***

### memory

#### Get Signature

> **get** **memory**(): [`AnimatedSpriteMemory`](../interfaces/AnimatedSpriteMemory.md)

Defined in: [src/canvas/components/AnimatedSprite.ts:145](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L145)

This method return the memory of the canvas element.

##### Throws

when the method is not overridden in the subclass.

##### Returns

[`AnimatedSpriteMemory`](../interfaces/AnimatedSpriteMemory.md)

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

`PIXI.AnimatedSprite.origin`

***

### percentagePosition

#### Get Signature

> **get** **percentagePosition**(): `number` \| `Partial`\<`PointData`\>

Defined in: [src/canvas/components/AnimatedSprite.ts:402](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L402)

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

Defined in: [src/canvas/components/AnimatedSprite.ts:390](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L390)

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

Defined in: [src/canvas/components/AnimatedSprite.ts:408](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L408)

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

Defined in: [src/canvas/components/AnimatedSprite.ts:411](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L411)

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

Defined in: [src/canvas/components/AnimatedSprite.ts:417](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L417)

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

Defined in: [src/canvas/components/AnimatedSprite.ts:420](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L420)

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

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:1023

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

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:1024

##### Parameters

###### value

`number` \| `PointData`

##### Returns

`void`

#### Inherited from

`PIXI.AnimatedSprite.pivot`

***

### playing

#### Get Signature

> **get** **playing**(): `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite-animated/AnimatedSprite.d.ts:678

Indicates if the AnimatedSprite is currently playing.
This is a read-only property that reflects the current playback state.

##### Example

```ts
// Check if animation is playing
console.log('Playing:', sprite.playing); // true

// Use with play control
if (!sprite.playing) {
    sprite.play();
}
```

##### See

 - [AnimatedSprite#play](#play) For starting playback
 - [AnimatedSprite#stop](#stop) For stopping playback
 - [AnimatedSprite#loop](#loop) For controlling looping behavior

##### Returns

`boolean`

True if the animation is currently playing

#### Inherited from

`PIXI.AnimatedSprite.playing`

***

### position

#### Get Signature

> **get** **position**(): `ObservablePoint`

Defined in: [src/canvas/components/AnimatedSprite.ts:492](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L492)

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

Defined in: [src/canvas/components/AnimatedSprite.ts:495](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L495)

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

`PIXI.AnimatedSprite.position`

***

### positionInfo

#### Get Signature

> **get** **positionInfo**(): `object`

Defined in: [src/canvas/components/AnimatedSprite.ts:434](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L434)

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

Defined in: [src/canvas/components/AnimatedSprite.ts:444](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L444)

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

Defined in: [src/canvas/components/AnimatedSprite.ts:426](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L426)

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

`PIXI.AnimatedSprite.renderable`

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

`PIXI.AnimatedSprite.rotation`

***

### roundPixels

#### Get Signature

> **get** **roundPixels**(): `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/view/ViewContainer.d.ts:86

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

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/view/ViewContainer.d.ts:87

Whether or not to round the x/y position of the object.

##### Parameters

###### value

`boolean`

##### Returns

`void`

#### Inherited from

`PIXI.AnimatedSprite.roundPixels`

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

`PIXI.AnimatedSprite.scale`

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

`PIXI.AnimatedSprite.skew`

***

### source

#### Get Signature

> **get** **source**(): [`AnimatedSpriteSource`](../interfaces/AnimatedSpriteSource.md) \| `undefined`

Defined in: [src/canvas/components/AnimatedSprite.ts:139](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L139)

The description of the frames, used by [load](#load) and saved in the memory.

##### Returns

[`AnimatedSpriteSource`](../interfaces/AnimatedSpriteSource.md) \| `undefined`

#### Set Signature

> **set** **source**(`value`): `void`

Defined in: [src/canvas/components/AnimatedSprite.ts:142](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L142)

##### Parameters

###### value

[`AnimatedSpriteSource`](../interfaces/AnimatedSpriteSource.md) \| `undefined`

##### Returns

`void`

***

### texture

#### Get Signature

> **get** **texture**(): `Texture`\<`TextureSource`\<`any`\>\>

Defined in: [src/canvas/components/AnimatedSprite.ts:286](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L286)

The texture that is displayed by the sprite. When changed, automatically updates
the sprite dimensions and manages texture event listeners.

##### Example

```ts
// Create sprite with texture
const sprite = new Sprite({
    texture: Texture.from('sprite.png')
});

// Update texture
sprite.texture = Texture.from('newSprite.png');

// Use texture from spritesheet
const sheet = await Assets.load('spritesheet.json');
sprite.texture = sheet.textures['frame1.png'];

// Reset to empty texture
sprite.texture = Texture.EMPTY;
```

##### See

 - [Texture](../variables/Texture.md) For texture creation and management
 - [Assets](../variables/Assets.md) For asset loading

##### Returns

`Texture`\<`TextureSource`\<`any`\>\>

#### Set Signature

> **set** **texture**(`value`): `void`

Defined in: [src/canvas/components/AnimatedSprite.ts:282](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L282)

The texture that is displayed by the sprite. When changed, automatically updates
the sprite dimensions and manages texture event listeners.

##### Example

```ts
// Create sprite with texture
const sprite = new Sprite({
    texture: Texture.from('sprite.png')
});

// Update texture
sprite.texture = Texture.from('newSprite.png');

// Use texture from spritesheet
const sheet = await Assets.load('spritesheet.json');
sprite.texture = sheet.textures['frame1.png'];

// Reset to empty texture
sprite.texture = Texture.EMPTY;
```

##### See

 - [Texture](../variables/Texture.md) For texture creation and management
 - [Assets](../variables/Assets.md) For asset loading

##### Parameters

###### value

`Texture`\<`TextureSource`\<`any`\>\>

##### Returns

`void`

#### Overrides

`PIXI.AnimatedSprite.texture`

***

### textures

#### Get Signature

> **get** **textures**(): `AnimatedSpriteFrames`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite-animated/AnimatedSprite.d.ts:624

The array of textures or frame objects used for the animation sequence.
Can be set to either an array of Textures or an array of FrameObjects with custom timing.

##### Example

```ts
// Update textures at runtime
sprite.textures = [
    Texture.from('run1.png'),
    Texture.from('run2.png')
];

// Use custom frame timing
sprite.textures = [
    { texture: Texture.from('explosion1.png'), time: 100 },
    { texture: Texture.from('explosion2.png'), time: 200 },
    { texture: Texture.from('explosion3.png'), time: 300 }
];

// Use with spritesheet
const sheet = await Assets.load('animations.json');
sprite.textures = sheet.animations['walk'];
```

##### See

 - FrameObject For frame timing options
 - Spritesheet For loading from spritesheets

##### Returns

`AnimatedSpriteFrames`

#### Set Signature

> **set** **textures**(`value`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite-animated/AnimatedSprite.d.ts:625

##### Parameters

###### value

`AnimatedSpriteFrames`

##### Returns

`void`

#### Inherited from

`PIXI.AnimatedSprite.textures`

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

`PIXI.AnimatedSprite.tint`

***

### totalFrames

#### Get Signature

> **get** **totalFrames**(): `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite-animated/AnimatedSprite.d.ts:597

The total number of frames in the AnimatedSprite. This is the same as number of textures
assigned to the AnimatedSprite.

##### Example

```ts
// Create an animated sprite
const sprite = new AnimatedSprite({
    textures: [
        Texture.from('frame1.png'),
        Texture.from('frame2.png'),
        Texture.from('frame3.png')
    ]
});

// Get total frames
console.log(sprite.totalFrames); // Outputs: 3

// Use with frame navigation
sprite.gotoAndStop(sprite.totalFrames - 1); // Go to last frame
```

##### See

 - [AnimatedSprite#currentFrame](#currentframe) For the current frame index
 - [AnimatedSprite#textures](#textures) For the array of textures

##### Returns

`number`

The total number of frames

#### Inherited from

`PIXI.AnimatedSprite.totalFrames`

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

`PIXI.AnimatedSprite.visible`

***

### visualBounds

#### Get Signature

> **get** **visualBounds**(): `BoundsData`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite/Sprite.d.ts:205

The bounds of the sprite, taking into account the texture's trim area.

##### Example

```ts
const texture = new Texture({
    source: new TextureSource({ width: 300, height: 300 }),
    frame: new Rectangle(196, 66, 58, 56),
    trim: new Rectangle(4, 4, 58, 56),
    orig: new Rectangle(0, 0, 64, 64),
    rotate: 2,
});
const sprite = new Sprite(texture);
const visualBounds = sprite.visualBounds;
// console.log(visualBounds); // { minX: -4, maxX: 62, minY: -4, maxY: 60 }

##### Returns

`BoundsData`

#### Inherited from

`PIXI.AnimatedSprite.visualBounds`

***

### width

#### Get Signature

> **get** **width**(): `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite/Sprite.d.ts:278

The width of the sprite, setting this will actually modify the scale to achieve the value set.

##### Example

```ts
// Set width directly
sprite.width = 200;
console.log(sprite.scale.x); // Scale adjusted to match width

// Set width while preserving aspect ratio
const ratio = sprite.height / sprite.width;
sprite.width = 300;
sprite.height = 300 * ratio;

// For better performance when setting both width and height
sprite.setSize(300, 400); // Avoids recalculating bounds twice

// Reset to original texture size
sprite.width = sprite.texture.orig.width;
```

##### Returns

`number`

#### Set Signature

> **set** **width**(`value`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite/Sprite.d.ts:279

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

`PIXI.AnimatedSprite.width`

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

`PIXI.AnimatedSprite.worldTransform`

***

### x

#### Get Signature

> **get** **x**(): `number`

Defined in: [src/canvas/components/AnimatedSprite.ts:500](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L500)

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

Defined in: [src/canvas/components/AnimatedSprite.ts:503](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L503)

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

`PIXI.AnimatedSprite.x`

***

### xAlign

#### Get Signature

> **get** **xAlign**(): `number`

Defined in: [src/canvas/components/AnimatedSprite.ts:359](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L359)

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

Defined in: [src/canvas/components/AnimatedSprite.ts:353](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L353)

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

Defined in: [src/canvas/components/AnimatedSprite.ts:508](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L508)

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

Defined in: [src/canvas/components/AnimatedSprite.ts:511](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L511)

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

`PIXI.AnimatedSprite.y`

***

### yAlign

#### Get Signature

> **get** **yAlign**(): `number`

Defined in: [src/canvas/components/AnimatedSprite.ts:377](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L377)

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

Defined in: [src/canvas/components/AnimatedSprite.ts:371](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L371)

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

`PIXI.AnimatedSprite._getGlobalBoundsRecursive`

***

### \_onTouch()?

> `optional` **\_onTouch**(`now`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/rendering/renderers/shared/GCSystem.d.ts:31

An optional callback for when an item is touched

#### Parameters

##### now

`number`

#### Returns

`void`

#### Inherited from

`PIXI.AnimatedSprite._onTouch`

***

### addChild()

> **addChild**\<`U`\>(...`children`): `U`\[`0`\]

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:864

Adds one or more children to the container.
The children will be rendered as part of this container's display list.

#### Type Parameters

##### U

`U` *extends* `ContainerChild`[]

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

`PIXI.AnimatedSprite.addChild`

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

`U` *extends* `ContainerChild`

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

`PIXI.AnimatedSprite.addChildAt`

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

`PIXI.AnimatedSprite.addEventListener`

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

`PIXI.AnimatedSprite.addEventListener`

***

### addListener()

> **addListener**\<`T`\>(`event`, `fn`, `context?`): `this`

Defined in: node\_modules/.bun/eventemitter3@5.0.4/node\_modules/eventemitter3/index.d.ts:45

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

`PIXI.AnimatedSprite.addListener`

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

`PIXI.AnimatedSprite.collectRenderables`

***

### collectRenderablesSimple()

> **collectRenderablesSimple**(`instructionSet`, `renderer`, `currentLayer`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/view/ViewContainer.d.ts:119

**`Internal`**

Collects renderables for the view container.

#### Parameters

##### instructionSet

`InstructionSet`

The instruction set to collect renderables for.

##### renderer

`Renderer`

The renderer to collect renderables for.

##### currentLayer

`RenderLayer`

The current render layer.

#### Returns

`void`

#### Inherited from

`PIXI.AnimatedSprite.collectRenderablesSimple`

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

`PIXI.AnimatedSprite.collectRenderablesWithEffects`

***

### containsPoint()

> **containsPoint**(`point`): `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/view/ViewContainer.d.ts:104

Checks if the object contains the given point in local coordinates.
Uses the view's bounds for hit testing.

#### Parameters

##### point

`PointData`

The point to check in local coordinates

#### Returns

`boolean`

True if the point is within the view's bounds

#### Example

```ts
// Basic point check
const localPoint = { x: 50, y: 25 };
const contains = view.containsPoint(localPoint);
console.log('Point is inside:', contains);
```

#### See

 - [ViewContainer#bounds](VideoSprite.md#bounds) For the bounds used in hit testing
 - [Container#toLocal](VideoSprite.md#tolocal) For converting global coordinates to local

#### Inherited from

`PIXI.AnimatedSprite.containsPoint`

***

### destroy()

> **destroy**(`options?`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite-animated/AnimatedSprite.d.ts:529

Stops the AnimatedSprite and destroys it.
This method stops the animation playback, removes it from the ticker,
and cleans up any resources associated with the sprite.

#### Parameters

##### options?

`DestroyOptions`

Options for destroying the sprite, such as whether to remove from parent

#### Returns

`void`

#### Example

```ts
// Destroy the sprite when done
sprite.destroy();
// Or with options
sprite.destroy({ children: true, texture: true, textureSource: true });
```

#### Inherited from

`PIXI.AnimatedSprite.destroy`

***

### disableRenderGroup()

> **disableRenderGroup**(): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:906

This will disable the render group for this container.

#### Returns

`void`

#### Advanced

#### Inherited from

`PIXI.AnimatedSprite.disableRenderGroup`

***

### dispatchEvent()

> **dispatchEvent**(`e`): `boolean`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/events/FederatedEventTarget.d.ts:1116

Dispatch the event on this [Container](Container.md) using the event's EventBoundary.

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

`PIXI.AnimatedSprite.dispatchEvent`

***

### emit()

> **emit**\<`T`\>(`event`, ...`args`): `boolean`

Defined in: node\_modules/.bun/eventemitter3@5.0.4/node\_modules/eventemitter3/index.d.ts:32

Calls each of the listeners registered for a given event.

#### Type Parameters

##### T

`T` *extends* keyof ContainerEvents\<ContainerChild\> \| keyof AnyEvent

#### Parameters

##### event

`T`

##### args

...`ArgumentMap`\<`ContainerEvents`\<`ContainerChild`\> & `AnyEvent`\>\[`Extract`\<`T`, keyof ContainerEvents\<ContainerChild\> \| keyof AnyEvent\>\]

#### Returns

`boolean`

#### Inherited from

`PIXI.AnimatedSprite.emit`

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

`PIXI.AnimatedSprite.enableRenderGroup`

***

### eventNames()

> **eventNames**(): (keyof ContainerEvents\<ContainerChild\> \| keyof AnyEvent)[]

Defined in: node\_modules/.bun/eventemitter3@5.0.4/node\_modules/eventemitter3/index.d.ts:15

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

(keyof ContainerEvents\<ContainerChild\> \| keyof AnyEvent)[]

#### Inherited from

`PIXI.AnimatedSprite.eventNames`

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

`PIXI.AnimatedSprite.getBounds`

***

### getChildAt()

> **getChildAt**\<`U`\>(`index`): `U`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:85

Returns the child at the specified index.

#### Type Parameters

##### U

`U` *extends* `ContainerChild`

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

`PIXI.AnimatedSprite.getChildAt`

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

 - [Container#getChildrenByLabel](Container.md#getchildrenbylabel) For finding all matches
 - [Container#label](VideoSprite.md#label) For setting labels

#### Inherited from

`PIXI.AnimatedSprite.getChildByLabel`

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

`PIXI.AnimatedSprite.getChildByName`

***

### getChildIndex()

> **getChildIndex**(`child`): `number`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:130

Returns the index position of a child Container instance.

#### Parameters

##### child

`ContainerChild`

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

`PIXI.AnimatedSprite.getChildIndex`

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

 - [Container#getChildByLabel](Container.md#getchildbylabel) For finding first match
 - [Container#label](VideoSprite.md#label) For setting labels

#### Inherited from

`PIXI.AnimatedSprite.getChildrenByLabel`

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

`PIXI.AnimatedSprite.getFastGlobalBounds`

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

`PIXI.AnimatedSprite.getGlobalAlpha`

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

`PIXI.AnimatedSprite.getGlobalPosition`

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

`PIXI.AnimatedSprite.getGlobalTint`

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

`PIXI.AnimatedSprite.getGlobalTransform`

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

`PIXI.AnimatedSprite.getLocalBounds`

***

### getSize()

> **getSize**(`out?`): `Size`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite/Sprite.d.ts:322

Retrieves the size of the Sprite as a [Size]Size object based on the texture dimensions and scale.
This is faster than getting width and height separately as it only calculates the bounds once.

#### Parameters

##### out?

`Size`

Optional object to store the size in, to avoid allocating a new object

#### Returns

`Size`

The size of the Sprite

#### Example

```ts
// Basic size retrieval
const sprite = new Sprite(Texture.from('sprite.png'));
const size = sprite.getSize();
console.log(`Size: ${size.width}x${size.height}`);

// Reuse existing size object
const reuseSize = { width: 0, height: 0 };
sprite.getSize(reuseSize);
```

#### See

 - [Sprite#width](Sprite.md#width) For getting just the width
 - [Sprite#height](Sprite.md#height) For getting just the height
 - [Sprite#setSize](Sprite.md#setsize) For setting both width and height

#### Inherited from

`PIXI.AnimatedSprite.getSize`

***

### gotoAndPlay()

> **gotoAndPlay**(`frameNumber`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite-animated/AnimatedSprite.d.ts:487

Goes to a specific frame and begins playing the AnimatedSprite from that point.
Combines frame navigation and playback start in one operation.

#### Parameters

##### frameNumber

`number`

Frame index to start playing from (0-based)

#### Returns

`void`

#### Example

```ts
// Start from specific frame
sprite.gotoAndPlay(1); // Starts playing from second frame
```

#### Throws

If frameNumber is out of bounds

#### See

 - [AnimatedSprite#gotoAndStop](#gotoandstop) For going to a frame without playing
 - [AnimatedSprite#play](#play) For playing from current frame
 - [AnimatedSprite#currentFrame](#currentframe) For getting/setting current frame

#### Inherited from

`PIXI.AnimatedSprite.gotoAndPlay`

***

### gotoAndStop()

> **gotoAndStop**(`frameNumber`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite-animated/AnimatedSprite.d.ts:472

Stops the AnimatedSprite and sets it to a specific frame.

#### Parameters

##### frameNumber

`number`

Frame index to stop at (0-based)

#### Returns

`void`

#### Example

```ts
// Create an animated sprite
const sprite = new AnimatedSprite({
    textures: [
        Texture.from('walk1.png'),
        Texture.from('walk2.png'),
        Texture.from('walk3.png'),
    ]
});

// Go to specific frames
sprite.gotoAndStop(0);  // First frame
sprite.gotoAndStop(2);  // Third frame

// Jump to last frame
sprite.gotoAndStop(sprite.totalFrames - 1);
```

#### Throws

If frameNumber is out of bounds

#### See

 - [AnimatedSprite#gotoAndPlay](#gotoandplay) For going to a frame and playing
 - [AnimatedSprite#currentFrame](#currentframe) For getting/setting current frame
 - [AnimatedSprite#totalFrames](#totalframes) For total number of frames

#### Inherited from

`PIXI.AnimatedSprite.gotoAndStop`

***

### listenerCount()

> **listenerCount**(`event`): `number`

Defined in: node\_modules/.bun/eventemitter3@5.0.4/node\_modules/eventemitter3/index.d.ts:27

Return the number of listeners listening to a given event.

#### Parameters

##### event

keyof ContainerEvents\<ContainerChild\> \| keyof AnyEvent

#### Returns

`number`

#### Inherited from

`PIXI.AnimatedSprite.listenerCount`

***

### listeners()

> **listeners**\<`T`\>(`event`): ((...`args`) => `void`)[]

Defined in: node\_modules/.bun/eventemitter3@5.0.4/node\_modules/eventemitter3/index.d.ts:20

Return the listeners registered for a given event.

#### Type Parameters

##### T

`T` *extends* keyof ContainerEvents\<ContainerChild\> \| keyof AnyEvent

#### Parameters

##### event

`T`

#### Returns

((...`args`) => `void`)[]

#### Inherited from

`PIXI.AnimatedSprite.listeners`

***

### load()

> **load**(): `Promise`\<`void`\>

Defined in: [src/canvas/components/AnimatedSprite.ts:202](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L202)

Load the frames described by [source](#source) and set them as the textures of the component.
The current frame and the playing state set before the loading are kept.

#### Returns

`Promise`\<`void`\>

A promise that resolves when the frames are loaded.

***

### off()

> **off**\<`T`\>(`event`, `fn?`, `context?`, `once?`): `this`

Defined in: node\_modules/.bun/eventemitter3@5.0.4/node\_modules/eventemitter3/index.d.ts:69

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

`PIXI.AnimatedSprite.off`

***

### on()

Add a listener for a given event.

#### Example

```ts
export class Events {
    \@eventDecorator()
    static eventExample(event: FederatedEvent, component: Sprite) {
        // event code here
    }
}

sprite.on("pointerdown", Events.eventExample);
```

#### Call Signature

> **on**(`event`, `fn`, `context?`): `this`

Defined in: [src/canvas/components/AnimatedSprite.ts:296](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L296)

Add a listener for the `"complete"` or `"loop"` animation event. Register the listener with `eventDecorator` to save it.

##### Parameters

###### event

`"loop"` \| `"complete"`

###### fn

(`component`) => `void`

###### context?

`any`

##### Returns

`this`

##### Implementation of

[`ListenerExtension`](../interfaces/ListenerExtension.md).[`on`](../interfaces/ListenerExtension.md#on)

##### Overrides

`PIXI.AnimatedSprite.on`

#### Call Signature

> **on**(`event`, `fn`, `context?`): `this`

Defined in: [src/canvas/components/AnimatedSprite.ts:300](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L300)

Add a listener for the `"frameChange"` animation event. Register the listener with `eventDecorator` to save it.

##### Parameters

###### event

`"frameChange"`

###### fn

(`currentFrame`, `component`) => `void`

###### context?

`any`

##### Returns

`this`

##### Implementation of

`ListenerExtension.on`

##### Overrides

`PIXI.AnimatedSprite.on`

#### Call Signature

> **on**\<`T`\>(`event`, `fn`, `context?`): `this`

Defined in: [src/canvas/components/AnimatedSprite.ts:305](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L305)

Add a listener for the `"complete"` or `"loop"` animation event. Register the listener with `eventDecorator` to save it.

##### Type Parameters

###### T

`T` *extends* [`ListenerEventName`](../type-aliases/ListenerEventName.md)

##### Parameters

###### event

`T`

###### fn

(...`args`) => `void`

###### context?

`any`

##### Returns

`this`

##### Implementation of

`ListenerExtension.on`

##### Overrides

`PIXI.AnimatedSprite.on`

***

### once()

> **once**\<`T`\>(`event`, `fn`, `context?`): `this`

Defined in: node\_modules/.bun/eventemitter3@5.0.4/node\_modules/eventemitter3/index.d.ts:54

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

`PIXI.AnimatedSprite.once`

***

### play()

> **play**(): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite-animated/AnimatedSprite.d.ts:445

Starts or resumes the animation playback.
If the animation was previously stopped, it will continue from where it left off.

#### Returns

`void`

#### Example

```ts
// Basic playback
const sprite = new AnimatedSprite({
    textures: [
        Texture.from('walk1.png'),
        Texture.from('walk2.png'),
    ],
    autoPlay: false
});
sprite.play();

// Play after stopping
sprite.stop();
sprite.currentFrame = 0; // Reset to start
sprite.play(); // Play from beginning

// Play with auto-update disabled
sprite.autoUpdate = false;
sprite.play();
app.ticker.add(() => {
    sprite.update(app.ticker); // Manual updates
});
```

#### See

 - [AnimatedSprite#stop](#stop) For stopping playback
 - [AnimatedSprite#gotoAndPlay](#gotoandplay) For playing from a specific frame
 - [AnimatedSprite#playing](#playing) For checking play state

#### Inherited from

`PIXI.AnimatedSprite.play`

***

### reloadPosition()

> `protected` **reloadPosition**(): `void`

Defined in: [src/canvas/components/AnimatedSprite.ts:453](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L453)

#### Returns

`void`

***

### removeAllListeners()

> **removeAllListeners**(`event?`): `this`

Defined in: node\_modules/.bun/eventemitter3@5.0.4/node\_modules/eventemitter3/index.d.ts:79

Remove all listeners, or those of the specified event.

#### Parameters

##### event?

keyof ContainerEvents\<ContainerChild\> \| keyof AnyEvent

#### Returns

`this`

#### Inherited from

`PIXI.AnimatedSprite.removeAllListeners`

***

### removeChild()

> **removeChild**\<`U`\>(...`children`): `U`\[`0`\]

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:885

Removes one or more children from the container.
When removing multiple children, events will be triggered for each child in sequence.

#### Type Parameters

##### U

`U` *extends* `ContainerChild`[]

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

`PIXI.AnimatedSprite.removeChild`

***

### removeChildAt()

> **removeChildAt**\<`U`\>(`index`): `U`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:61

Removes a child from the specified index position.

#### Type Parameters

##### U

`U` *extends* `ContainerChild`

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

`PIXI.AnimatedSprite.removeChildAt`

***

### removeChildren()

> **removeChildren**(`beginIndex?`, `endIndex?`): `ContainerChild`[]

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

`ContainerChild`[]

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

`PIXI.AnimatedSprite.removeChildren`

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

`PIXI.AnimatedSprite.removeEventListener`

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

`PIXI.AnimatedSprite.removeEventListener`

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

 - [Container#addChild](Container.md#addchild) For adding to a new parent
 - [Container#removeChild](Container.md#removechild) For parent removing children

#### Inherited from

`PIXI.AnimatedSprite.removeFromParent`

***

### removeListener()

> **removeListener**\<`T`\>(`event`, `fn?`, `context?`, `once?`): `this`

Defined in: node\_modules/.bun/eventemitter3@5.0.4/node\_modules/eventemitter3/index.d.ts:63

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

`PIXI.AnimatedSprite.removeListener`

***

### reparentChild()

> **reparentChild**\<`U`\>(...`child`): `U`\[`0`\]

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:224

Reparent a child or multiple children to this container while preserving their world transform.
This ensures that the visual position and rotation of the children remain the same even when changing parents.

#### Type Parameters

##### U

`U` *extends* `ContainerChild`[]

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

`PIXI.AnimatedSprite.reparentChild`

***

### reparentChildAt()

> **reparentChildAt**\<`U`\>(`child`, `index`): `U`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:243

Reparent the child to this container at the specified index while preserving its world transform.
This ensures that the visual position and rotation of the child remain the same even when changing parents.

#### Type Parameters

##### U

`U` *extends* `ContainerChild`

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

`PIXI.AnimatedSprite.reparentChildAt`

***

### replaceChild()

> **replaceChild**\<`U`, `T`\>(`oldChild`, `newChild`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:249

Replace a child in the container with a new child. Copying the local transform from the old child to the new one.

#### Type Parameters

##### U

`U` *extends* `ContainerChild`

##### T

`T` *extends* `ContainerChild`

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

`PIXI.AnimatedSprite.replaceChild`

***

### setChildIndex()

> **setChildIndex**(`child`, `index`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:108

Changes the position of an existing child in the container.

#### Parameters

##### child

`ContainerChild`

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

`PIXI.AnimatedSprite.setChildIndex`

***

### setFrame()

> **setFrame**(`frameNumber`, `play?`): `void`

Defined in: [src/canvas/components/AnimatedSprite.ts:242](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L242)

Go to a frame. If the frames are not loaded yet, the frame is applied by [load](#load).

#### Parameters

##### frameNumber

`number`

The index of the frame.

##### play?

`boolean` = `...`

If `true`, the animation starts playing from that frame.

#### Returns

`void`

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

 - [Container#updateTransform](Container.md#updatetransform) For property-based updates
 - Matrix#decompose For matrix decomposition details

#### Inherited from

`PIXI.AnimatedSprite.setFromMatrix`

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

`PIXI.AnimatedSprite.setMask`

***

### setMemory()

> **setMemory**(`value`): `Promise`\<`void`\>

Defined in: [src/canvas/components/AnimatedSprite.ts:162](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L162)

This method set the memory of the canvas element.

#### Parameters

##### value

[`AnimatedSpriteMemory`](../interfaces/AnimatedSpriteMemory.md)

#### Returns

`Promise`\<`void`\>

#### Throws

when the method is not overridden in the subclass.

#### Implementation of

[`CanvasBaseItem`](CanvasBaseItem.md).[`setMemory`](CanvasBaseItem.md#setmemory)

***

### setSize()

> **setSize**(`value`, `height?`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite/Sprite.d.ts:353

Sets the size of the Sprite to the specified width and height.
This is faster than setting width and height separately as it only recalculates bounds once.

#### Parameters

##### value

`number` \| `Optional`\<`Size`, `"height"`\>

This can be either a number or a Size object

##### height?

`number`

The height to set. Defaults to the value of `width` if not provided

#### Returns

`void`

#### Example

```ts
// Basic size setting
const sprite = new Sprite(Texture.from('sprite.png'));
sprite.setSize(100, 200); // Width: 100, Height: 200

// Set uniform size
sprite.setSize(100); // Sets both width and height to 100

// Set size with object
sprite.setSize({
    width: 200,
    height: 300
});

// Reset to texture size
sprite.setSize(
    sprite.texture.orig.width,
    sprite.texture.orig.height
);
```

#### See

 - [Sprite#width](Sprite.md#width) For setting width only
 - [Sprite#height](Sprite.md#height) For setting height only
 - [Sprite#texture](Sprite.md#texture) For the source dimensions

#### Inherited from

`PIXI.AnimatedSprite.setSize`

***

### stop()

> **stop**(): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite-animated/AnimatedSprite.d.ts:413

Stops the animation playback and freezes the current frame.
Does not reset the current frame or animation progress.

#### Returns

`void`

#### Example

```ts
// Create an animated sprite
const sprite = new AnimatedSprite({
    textures: [
        Texture.from('walk1.png'),
        Texture.from('walk2.png'),
        Texture.from('walk3.png')
    ],
    autoPlay: true
});

// Stop at current frame
sprite.stop();

// Stop at specific frame
sprite.gotoAndStop(1); // Stops at second frame

// Stop and reset
sprite.stop();
sprite.currentFrame = 0;

// Stop with completion check
if (sprite.playing) {
    sprite.stop();
    sprite.onComplete?.();
}
```

#### See

 - [AnimatedSprite#play](#play) For starting playback
 - [AnimatedSprite#gotoAndStop](#gotoandstop) For stopping at a specific frame
 - [AnimatedSprite#playing](#playing) For checking play state

#### Inherited from

`PIXI.AnimatedSprite.stop`

***

### swapChildren()

> **swapChildren**\<`U`\>(`child`, `child2`): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/container-mixins/childrenHelperMixin.d.ts:187

Swaps the position of 2 Containers within this container.

#### Type Parameters

##### U

`U` *extends* `ContainerChild`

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

`PIXI.AnimatedSprite.swapChildren`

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

`PIXI.AnimatedSprite.toGlobal`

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

`PIXI.AnimatedSprite.toLocal`

***

### unload()

> **unload**(): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/view/ViewContainer.d.ts:110

Unloads the GPU data from the view.

#### Returns

`void`

#### Inherited from

`PIXI.AnimatedSprite.unload`

***

### update()

> **update**(`ticker`): `void`

Defined in: [src/canvas/components/AnimatedSprite.ts:275](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L275)

Updates the object transform for rendering. This method handles animation timing, frame updates,
and manages looping behavior.

#### Parameters

##### ticker

[`TickerValue`](../interfaces/TickerValue.md)

The ticker to use for updating the animation timing

#### Returns

`void`

#### Example

```ts
// Create an animated sprite with manual updates
const sprite = new AnimatedSprite({
    textures: [
        Texture.from('frame1.png'),
        Texture.from('frame2.png'),
        Texture.from('frame3.png')
    ],
    autoUpdate: false // Disable automatic updates
});

// Manual update with app ticker
app.ticker.add((ticker) => {
    sprite.update(ticker);
});
```

#### See

 - [AnimatedSprite#autoUpdate](#autoupdate) For controlling automatic updates
 - [AnimatedSprite#animationSpeed](#animationspeed) For controlling animation speed
 - [Ticker](../interfaces/TickerValue.md) For timing system details

#### Overrides

`PIXI.AnimatedSprite.update`

***

### updateLocalTransform()

> **updateLocalTransform**(): `void`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/container/Container.d.ts:1225

Updates the local transform.

#### Returns

`void`

#### Inherited from

`PIXI.AnimatedSprite.updateLocalTransform`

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

 - [Container#setFromMatrix](Container.md#setfrommatrix) For matrix-based transforms
 - [Container#position](../interfaces/CanvasBaseInterface.md#position) For direct position access

#### Inherited from

`PIXI.AnimatedSprite.updateTransform`

***

### withSilentEvents()

> **withSilentEvents**\<`T`\>(`fn`): `Promise`\<`T`\>

Defined in: [src/canvas/components/AnimatedSprite.ts:132](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L132)

**`Internal`**

Run `fn` without emitting animation events.

#### Type Parameters

##### T

`T`

#### Parameters

##### fn

() => `T` \| `Promise`\<`T`\>

#### Returns

`Promise`\<`T`\>

***

### from()

> `static` **from**(`source`, `skipCache?`): `Sprite`

Defined in: node\_modules/.bun/pixi.js@8.23.0/node\_modules/pixi.js/lib/scene/sprite/Sprite.d.ts:149

Creates a new sprite based on a source texture, image, video, or canvas element.
This is a convenience method that automatically creates and manages textures.

#### Parameters

##### source

`Texture`\<`TextureSource`\<`any`\>\> \| [`TextureSourceLike`](../type-aliases/TextureSourceLike.md)

The source to create the sprite from. Can be a path to an image, a texture,
or any valid texture source (canvas, video, etc.)

##### skipCache?

`boolean`

Whether to skip adding to the texture cache when creating a new texture

#### Returns

`Sprite`

A new sprite based on the source

#### Example

```ts
// Create from path or URL
const sprite = Sprite.from('assets/image.png');

// Create from existing texture
const sprite = Sprite.from(texture);

// Create from canvas
const canvas = document.createElement('canvas');
const sprite = Sprite.from(canvas, true); // Skip caching new texture
```

#### See

 - Texture.from For texture creation details
 - [Assets](../variables/Assets.md) For asset loading and management

#### Inherited from

`PIXI.AnimatedSprite.from`

***

### fromFrames()

> `static` **fromFrames**(`_frames`): `AnimatedSprite`

Defined in: [src/canvas/components/AnimatedSprite.ts:171](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L171)

Not supported: the frames of an AnimatedSprite must be described by an [AnimatedSpriteSource](../interfaces/AnimatedSpriteSource.md),
so they can be saved. Use `new AnimatedSprite(options, { frames })` and [load](#load) instead.

#### Parameters

##### \_frames

`string`[]

#### Returns

`AnimatedSprite`

#### Throws

always.

#### Overrides

`PIXI.AnimatedSprite.fromFrames`

***

### fromImages()

> `static` **fromImages**(`_images`): `AnimatedSprite`

Defined in: [src/canvas/components/AnimatedSprite.ts:182](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/AnimatedSprite.ts#L182)

Not supported: the frames of an AnimatedSprite must be described by an [AnimatedSpriteSource](../interfaces/AnimatedSpriteSource.md),
so they can be saved. Use `new AnimatedSprite(options, { frames })` and [load](#load) instead.

#### Parameters

##### \_images

`string`[]

#### Returns

`AnimatedSprite`

#### Throws

always.

#### Overrides

`PIXI.AnimatedSprite.fromImages`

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

`PIXI.AnimatedSprite.mixin`
