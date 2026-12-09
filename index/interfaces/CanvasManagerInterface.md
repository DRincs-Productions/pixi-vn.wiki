[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / CanvasManagerInterface

# Interface: CanvasManagerInterface

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:23](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/canvas/interfaces/CanvasManagerInterface.ts#L23)

## Properties

### app

> `readonly` **app**: `Application`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:28](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/canvas/interfaces/CanvasManagerInterface.ts#L28)

The PIXI Application instance.
It not recommended to use this property directly.

***

### children

> `readonly` **children**: `ContainerChild`[]

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:86](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/canvas/interfaces/CanvasManagerInterface.ts#L86)

The children of the canvas.

***

### height

> `readonly` **height**: `number`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:41](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/canvas/interfaces/CanvasManagerInterface.ts#L41)

The height of the canvas.

***

### htmlLayers

> `readonly` **htmlLayers**: [`CanvasHtmlLayersInterface`](CanvasHtmlLayersInterface.md)

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:284](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/canvas/interfaces/CanvasManagerInterface.ts#L284)

Namespace for operations on canvas HTML layers.

***

### isInitialized

> `readonly` **isInitialized**: `boolean`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:32](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/canvas/interfaces/CanvasManagerInterface.ts#L32)

If the manager is initialized.

***

### layers

> `readonly` **layers**: [`CanvasLayersInterface`](CanvasLayersInterface.md)

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:280](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/canvas/interfaces/CanvasManagerInterface.ts#L280)

Namespace for operations on canvas layers.

***

### screen

> `readonly` **screen**: `Rectangle`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:45](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/canvas/interfaces/CanvasManagerInterface.ts#L45)

The screen of the canvas (Application.screen).

***

### width

> `readonly` **width**: `number`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:37](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/canvas/interfaces/CanvasManagerInterface.ts#L37)

The width of the canvas.

## Methods

### add()

> **add**(`alias`, `canvasComponent`, `options?`): `void`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:121](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/canvas/interfaces/CanvasManagerInterface.ts#L121)

Add a canvas element to the canvas.
If there is a canvas element with the same alias, all "style", zIndex, and [TickerBase](../classes/TickerBase.md) will be transferred to the new canvas element,
and the old canvas element will be removed.

#### Parameters

##### alias

`string`

The alias to identify the component.

##### canvasComponent

[`CanvasBaseInterface`](CanvasBaseInterface.md)\<`any`\>

The component to add.

##### options?

The options of the canvas element.

###### ignoreOldStyle?

`boolean`

If there is a canvas element with the same alias, the "style" of the old canvas element will be imported to the new canvas element.

**Default**

```ts
false
```

###### zIndex?

`number`

The zIndex of the canvas element.

**Default**

```ts
undefined
```

#### Returns

`void`

#### Example

```ts
const texture = await Assets.load('https://pixijs.com/assets/bunny.png');
const sprite = Sprite.from(texture);
canvas.add("bunny", sprite);
```

***

### animate()

#### Call Signature

> **animate**\<`T`\>(`components`, `keyframes`, `options?`, `priority?`): `string` \| `undefined`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:241](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/canvas/interfaces/CanvasManagerInterface.ts#L241)

Animate a Pixi’VN component or components with [Anime.js](https://animejs.com/documentation/animation).
The Anime.js engine is driven by a PixiJS ticker by default (see the `animationDriver` option of `Game.init`).

Pixi’VN will keep track of the animation state of this function.
So Pixi’VN will save the animation state in saves.

##### Type Parameters

###### T

`T` *extends* [`CanvasBaseInterface`](CanvasBaseInterface.md)\<`any`\>

The type of Pixi’VN component(s) being animated.

##### Parameters

###### components

`string` \| `T` \| (`string` \| `T`)[]

The PixiJS component(s) to animate. This can be a single component, an array of components, or a string representing the component's alias.

###### keyframes

[`Keyframes`](../type-aliases/Keyframes.md)\<`T`\>

This is an object containing the properties to animate and the values to reach: a value, or an
array of keyframes (`[from, to]`, `[0, 100, 0]`). Besides the properties of the component, `pivotX`, `pivotY`,
`scaleX` and `scaleY` can be used.

###### options?

[`AnimationOptions`](../type-aliases/AnimationOptions.md)

The animation options: Anime.js timing options (**times in seconds**: `duration`, `delay`,
`loop`, `alternate`, `ease`, `spring`, ...) and the Pixi’VN ticker options (`completeOnContinue`,
`aliasToRemoveAfter`, ...).

###### priority?

`UPDATE_PRIORITY`

The priority of the PixiJS ticker. This parameter sets the ticker's priority.

##### Returns

`string` \| `undefined`

The function returns the ID of the ticker created to animate the component(s).

##### Default

```ts
UPDATE_PRIORITY.NORMAL
```

##### Example

```ts
canvas.animate("alien", { x: 300, alpha: [0, 1] }, { duration: 1, ease: "outQuad" });
```

#### Call Signature

> **animate**\<`T`\>(`components`, `sequence`, `options?`, `priority?`): `string` \| `undefined`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:269](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/canvas/interfaces/CanvasManagerInterface.ts#L269)

Animate a Pixi’VN component with a sequence of segments, played one after the other with
[Anime.js](https://animejs.com/documentation/timeline) (unless a segment sets its own `position`).

Pixi’VN will keep track of the animation state of this function.
So Pixi’VN will save the animation state in saves.

##### Type Parameters

###### T

`T` *extends* [`CanvasBaseInterface`](CanvasBaseInterface.md)\<`any`\>

The type of Pixi’VN component(s) being animated.

##### Parameters

###### components

`string` \| `T`

The PixiJS component to animate, or its alias.

###### sequence

([`Segment`](../type-aliases/Segment.md)\<`T`\> \| [`SegmentWithOptions`](../type-aliases/SegmentWithOptions.md)\<`T`\>)[]

The segments: `[keyframes]` or `[keyframes, options]`, where the options are the Anime.js timing
options of the segment (times in seconds) and its `position` on the timeline (`"<<"` starts together with
the previous segment, `"+=0.5"` half a second after it ends, a number is the time from the start, ...).

###### options?

[`SequenceOptions`](../type-aliases/SequenceOptions.md)

The options of the whole timeline (`loop`, `alternate`, ...) and the Pixi’VN ticker options.

###### priority?

`UPDATE_PRIORITY`

The priority of the PixiJS ticker. This parameter sets the ticker's priority.

##### Returns

`string` \| `undefined`

The function returns the ID of the ticker created to animate the component(s).

##### Default

```ts
UPDATE_PRIORITY.NORMAL
```

##### Example

```ts
canvas.animate("alien", [
    [{ x: 300 }, { duration: 0.8 }],
    [{ alpha: 0 }, { duration: 0.4, position: "<<" }],
], { loop: 1 });
```

***

### canvasElementIsOnCanvas()

> **canvasElementIsOnCanvas**\<`T`\>(`pixiElement`): `boolean`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:173](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/canvas/interfaces/CanvasManagerInterface.ts#L173)

Check if a DisplayObject is on the canvas.

#### Type Parameters

##### T

`T` *extends* `Container`\<`ContainerChild`\>

#### Parameters

##### pixiElement

`T`

The DisplayObject to be checked.

#### Returns

`boolean`

If the DisplayObject is on the canvas.

***

### clear()

> **clear**(): `void`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:297](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/canvas/interfaces/CanvasManagerInterface.ts#L297)

Clear the canvas and the tickers.

#### Returns

`void`

***

### copyCanvasElementProperty()

> **copyCanvasElementProperty**\<`T`\>(`oldAlias`, `newAlias`, `options?`): `Promise`\<`void`\>

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:94](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/canvas/interfaces/CanvasManagerInterface.ts#L94)

Copy the properties of an old canvas element to a new canvas element.

#### Type Parameters

##### T

`T` *extends* [`CanvasBaseItemMemory`](CanvasBaseItemMemory.md)

#### Parameters

##### oldAlias

`string` \| `T` \| [`CanvasBaseInterface`](CanvasBaseInterface.md)\<`T`\>

Old alias

##### newAlias

`string` \| [`CanvasBaseInterface`](CanvasBaseInterface.md)\<`T`\>

New alias

##### options?

The options of the copy.

###### ignoreProperties?

(`defaultProperties`) => `string`[]

If provided, the properties returned by this function will not be copied from the old canvas element to the new canvas element.

#### Returns

`Promise`\<`void`\>

***

### editAlias()

> **editAlias**(`oldAlias`, `newAlias`, `options?`): `void`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:184](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/canvas/interfaces/CanvasManagerInterface.ts#L184)

Edit the alias of a canvas element. The tickers that are connected to the canvas element will be transferred.

#### Parameters

##### oldAlias

`string`

The old alias of the component to edit.

##### newAlias

`string`

The new alias of the component.

##### options?

The options of the canvas element.

###### ignoreTickers?

`boolean`

If true, the tickers that are connected to the canvas element will not be transferred.

**Default**

```ts
false
```

#### Returns

`void`

***

### export()

> **export**(): [`CanvasGameState`](CanvasGameState.md)

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:305](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/canvas/interfaces/CanvasManagerInterface.ts#L305)

Export the canvas and the tickers to an object.

#### Returns

[`CanvasGameState`](CanvasGameState.md)

The object.

***

### extractImage()

> **extractImage**(): `Promise`\<`string`\>

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:292](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/canvas/interfaces/CanvasManagerInterface.ts#L292)

Extract the canvas as an image.

#### Returns

`Promise`\<`string`\>

The image as a base64 string.

***

### find()

> **find**\<`T`\>(`alias`): `T` \| `undefined`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:167](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/canvas/interfaces/CanvasManagerInterface.ts#L167)

Get a canvas element by the alias.

#### Type Parameters

##### T

`T` *extends* [`CanvasBaseInterface`](CanvasBaseInterface.md)\<`any`\>

#### Parameters

##### alias

`string`

The alias to identify the component.

#### Returns

`T` \| `undefined`

The canvas element. If the component does not exist, it will return `undefined`.

#### Example

```ts
const sprite = canvas.find<Sprite>("bunny");
```

***

### init()

> **init**(`element`, `options`, `devtoolsOptions?`): `Promise`\<`void`\>

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:67](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/canvas/interfaces/CanvasManagerInterface.ts#L67)

Initialize the PixiJS Application and the interface div.
This method should be called before any other method.

#### Parameters

##### element

`HTMLElement`

The html element where I will put the canvas. Example: document.body

##### options

`Partial`\<[`ApplicationOptions`](ApplicationOptions.md)\> & `object`

The options of PixiJS Application

##### devtoolsOptions?

`Devtools`

The options of the devtools. You can read more about it in the [PixiJS Devtools documentation](https://pixijs.io/devtools/docs/plugin/)

#### Returns

`Promise`\<`void`\>

#### Example

```ts
const body = document.body
if (!body) {
    throw new Error('body element not found')
}
await canvas.init(body, {
    width: 1920,
    height: 1080,
    backgroundColor: "#303030"
})
```

***

### pause()

> **pause**(): `void`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:211](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/canvas/interfaces/CanvasManagerInterface.ts#L211)

Pause the rendering of gameLayer, pause currently running tickers and suspend the
`AnimatedSprite`s and videos inside gameLayer (including nested containers).
Other layers and the shared PixiJS ticker are not affected.

The suspension is temporary and kept apart from the playback requested by the game (like
`sound.unsaved.pauseAll()`): for the pixi-vn `AnimatedSprite` and `VideoSprite`, `playing`/`paused`
and the saved state keep the requested playback, and `play()`, `stop()`, `gotoAndStop()`, `pause()`,
`paused = ...` called while paused take effect on [resume](#resume) (an explicit stop stays stopped).

Elements added to gameLayer while paused are not suspended. Sprites sharing the same video element
share its playback and its saved `paused` state, including in other layers.
Plain PixiJS `AnimatedSprite`s and video sprites can't keep a requested state apart: they are
stopped/paused, and [resume](#resume) restarts the ones that were playing.

#### Returns

`void`

***

### remove()

> **remove**(`alias`, `options?`): `void`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:148](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/canvas/interfaces/CanvasManagerInterface.ts#L148)

Remove a canvas element from the canvas.
And remove all tickers that are not connected to any canvas element.

#### Parameters

##### alias

`string` \| `string`[]

The alias of the canvas element to be removed.

##### options?

The options of the canvas element.

###### ignoreTickers?

`boolean`

If true, the tickers that are connected to the canvas element will not be removed.

**Default**

```ts
false
```

#### Returns

`void`

#### Example

```ts
canvas.remove("bunny");
```

***

### removeAll()

> **removeAll**(): `void`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:177](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/canvas/interfaces/CanvasManagerInterface.ts#L177)

Remove all canvas elements from the canvas.

#### Returns

`void`

***

### restore()

> **restore**(`data`): `Promise`\<`void`\>

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:310](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/canvas/interfaces/CanvasManagerInterface.ts#L310)

Restore the canvas and the tickers from an object.

#### Parameters

##### data

`object`

The object.

#### Returns

`Promise`\<`void`\>

***

### resume()

> **resume**(): `void`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:219](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/canvas/interfaces/CanvasManagerInterface.ts#L219)

Resume the rendering of gameLayer, resume tickers that were paused by [pause](#pause) and end the
suspension of animations and videos, applying their requested playback state: animations and
videos stopped before or during the pause stay stopped. Elements removed from gameLayer (or
destroyed) while paused are not restarted: such an `AnimatedSprite` is stopped. A video is played
again only if a sprite that showed it is still in gameLayer, not destroyed and still showing it.

#### Returns

`void`
