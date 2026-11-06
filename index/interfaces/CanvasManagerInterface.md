[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / CanvasManagerInterface

# Interface: CanvasManagerInterface

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:31](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L31)

## Properties

### app

> `readonly` **app**: `Application`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:36](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L36)

The PIXI Application instance.
It not recommended to use this property directly.

***

### children

> `readonly` **children**: `ContainerChild`[]

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:99](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L99)

The children of the canvas.

***

### ~~currentTickers~~

> `readonly` **currentTickers**: `Map`\<`string`, [`TickerInfo`](TickerInfo.md)\<`any`\>\>

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:223](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L223)

Currently tickers that are running.

#### Deprecated

Use `tickers.currentTickers` from `@drincs/pixi-vn` instead.

***

### ~~currentTickersSteps~~

> `readonly` **currentTickersSteps**: `Map`\<`string`, `Map`\<`string`, [`TickersSequence`](TickersSequence.md)\>\>

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:228](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L228)

The steps of the tickers

#### Deprecated

Use `tickers.currentTickersSteps` from `@drincs/pixi-vn` instead.

***

### ~~gameLayer~~

> `readonly` **gameLayer**: `Container`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:41](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L41)

The PIXI Container that contains all the canvas elements.

#### Deprecated

Use [layers](#layers).gameLayer instead.

***

### height

> `readonly` **height**: `number`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:54](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L54)

The height of the canvas.

***

### htmlLayers

> `readonly` **htmlLayers**: [`CanvasHtmlLayersInterface`](CanvasHtmlLayersInterface.md)

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:528](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L528)

Namespace for operations on canvas HTML layers.

***

### isInitialized

> `readonly` **isInitialized**: `boolean`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:45](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L45)

If the manager is initialized.

***

### layers

> `readonly` **layers**: [`CanvasLayersInterface`](CanvasLayersInterface.md)

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:524](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L524)

Namespace for operations on canvas layers.

***

### screen

> `readonly` **screen**: `Rectangle`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:58](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L58)

The screen of the canvas (Application.screen).

***

### ~~tickers~~

> `readonly` **tickers**: [`CanvasTickersInterface`](CanvasTickersInterface.md)

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:359](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L359)

Namespace for operations on canvas tickers.

#### Deprecated

Use the top-level `tickers` module (`@drincs/pixi-vn`) instead.

***

### width

> `readonly` **width**: `number`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:50](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L50)

The width of the canvas.

## Methods

### add()

> **add**(`alias`, `canvasComponent`, `options?`): `void`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:142](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L142)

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

### ~~addHtmlLayer()~~

> **addHtmlLayer**(`id`, `element`, `style?`): `HTMLDivElement`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:504](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L504)

Add a HTML layer to the canvas.

#### Parameters

##### id

`string`

The id of the layer.

##### element

`HTMLElement`

The html element to be added.

##### style?

`Partial`\<`Pick`\<`CSSStyleDeclaration`, `"position"` \| `"pointerEvents"` \| `"userSelect"`\>\>

The style of the layer.

#### Returns

`HTMLDivElement`

#### Default

```ts
{ position: "absolute", pointerEvents: "none", userSelect: "none" }.
```

#### Example

```tsx
const root = document.getElementById('root')
if (!root) {
    throw new Error('root element not found')
}
const htmlLayer = canvas.addHtmlLayer("ui", root, {
   position: "absolute",
   pointerEvents: "none"
})
const reactRoot = createRoot(htmlLayer)
reactRoot.render(
    <App />
)
```

#### Deprecated

Use [htmlLayers](#htmllayers).add instead.

***

### ~~addLayer()~~

> **addLayer**(`label`, `layer`): [`Layer`](../type-aliases/Layer.md) \| `undefined`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:460](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L460)

Add a layer to the canvas.

#### Parameters

##### label

`string`

The label of the layer.

##### layer

`Container`

The layer to be added.

#### Returns

[`Layer`](../type-aliases/Layer.md) \| `undefined`

The layer.

#### Example

```ts
const uiLayer = new Container();
canvas.addLayer("ui", uiLayer);
```

#### Deprecated

Use [layers](#layers).add instead.

***

### ~~addTicker()~~

> **addTicker**\<`TArgs`\>(`canvasElementAlias`, `ticker`): `string` \| `undefined`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:250](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L250)

Run a ticker. You can run multiple addTicker with the same alias and different tickerClasses.
If you run a ticker with the same alias and tickerClass, the old ticker will be removed.
If already exists a sequence of tickers with the same alias, it will be removed.

#### Type Parameters

##### TArgs

`TArgs` *extends* [`TickerArgs`](TickerArgs.md)

#### Parameters

##### canvasElementAlias

`string` \| `string`[]

The alias of the canvas element that will use the ticker.

##### ticker

[`Ticker`](Ticker.md)\<`TArgs`\>

The ticker class to be run.

#### Returns

`string` \| `undefined`

The id of the ticker that was added.

#### Example

```ts
canvas.addTicker("alien", new RotateTicker({ speed: 0.2 }))
```

#### Deprecated

Use `tickers.add` from `@drincs/pixi-vn` instead.

***

### ~~addTickersSequence()~~

> **addTickersSequence**(`alias`, `steps`, `currentStepNumber?`): `string` \| `undefined`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:269](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L269)

Run a sequence of tickers.

#### Parameters

##### alias

`string`

The alias of canvas element that will use the tickers.

##### steps

[`Ticker`](Ticker.md)\<`any`\>[]

The steps of the tickers.

##### currentStepNumber?

`number`

The current step number. It is used to continue the sequence of tickers.

#### Returns

`string` \| `undefined`

The id of tickers.

#### Example

```ts
canvas.addTickersSequence("alien", [
    new RotateTicker({ speed: 0.1, clockwise: true }, 2), // 2 seconds
    new RotateTicker({ speed: 0.2, clockwise: false }, 2),
])
```

#### Deprecated

Use `tickers.addSequence` from `@drincs/pixi-vn` instead.

***

### animate()

#### Call Signature

> **animate**\<`T`\>(`components`, `keyframes`, `options?`, `priority?`): `string` \| `undefined`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:421](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L421)

Animate a Pixi’VN component or components using [motion's animate](https://motion.dev/docs/animate) function.
This function integrates with the PixiJS ticker to ensure smooth animations.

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

`KeyframesType`\<`T`\>

This is an object containing the properties to animate and the values to reach.

###### options?

`AnimationOptions`

[`motion` options](https://motion.dev/docs/animate#options) for the animation, including duration, `easing`, and ticker.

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

#### Call Signature

> **animate**\<`T`\>(`components`, `sequence`, `options?`, `priority?`): `string` \| `undefined`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:440](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L440)

Animate a Pixi’VN component or components using [motion's animate](https://motion.dev/docs/animate) function.
This function integrates with the PixiJS ticker to ensure smooth animations.

Pixi’VN will keep track of the animation state of this function.
So Pixi’VN will save the animation state in saves.

##### Type Parameters

###### T

`T` *extends* [`CanvasBaseInterface`](CanvasBaseInterface.md)\<`any`\>

The type of Pixi’VN component(s) being animated.

##### Parameters

###### components

`string` \| `T`

The PixiJS component(s) to animate. This can be a single component, an array of components, or a string representing the component's alias.

###### sequence

(`ObjectSegment`\<`T`\> \| `ObjectSegmentWithTransition`\<`T`\>)[]

The sequence of keyframes to animate the component(s) with.

###### options?

`SequenceOptions`

[`motion` options](https://motion.dev/docs/animate#options) for the animation, including duration, `easing`, and ticker.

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

***

### canvasElementIsOnCanvas()

> **canvasElementIsOnCanvas**\<`T`\>(`pixiElement`): `boolean`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:194](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L194)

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

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:541](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L541)

Clear the canvas and the tickers.

#### Returns

`void`

***

### ~~completeTickerOnStepEnd()~~

> **completeTickerOnStepEnd**(`step`): `void`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:390](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L390)

Add a ticker that must be completed before the next step.
This method is used for example into a transition between scenes.

#### Parameters

##### step

The step that the ticker must be completed before the next step.

###### alias?

`string`

If is a sequence of tickers, the alias of the sequence of tickers.

###### id

`string`

The id of the step.

#### Returns

`void`

#### Deprecated

Use `tickers.completeOnStepEnd` from `@drincs/pixi-vn` instead.

***

### copyCanvasElementProperty()

> **copyCanvasElementProperty**\<`T`\>(`oldAlias`, `newAlias`, `options?`): `Promise`\<`void`\>

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:107](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L107)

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

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:205](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L205)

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

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:549](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L549)

Export the canvas and the tickers to an object.

#### Returns

[`CanvasGameState`](CanvasGameState.md)

The object.

***

### extractImage()

> **extractImage**(): `Promise`\<`string`\>

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:536](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L536)

Extract the canvas as an image.

#### Returns

`Promise`\<`string`\>

The image as a base64 string.

***

### find()

> **find**\<`T`\>(`alias`): `T` \| `undefined`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:188](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L188)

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

### ~~findTicker()~~

> **findTicker**\<`TArgs`\>(`tickerId`, `args?`): [`Ticker`](Ticker.md)\<`TArgs`\> \| `undefined`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:236](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L236)

Find a ticker by its id.

#### Type Parameters

##### TArgs

`TArgs` *extends* [`TickerArgs`](TickerArgs.md)

#### Parameters

##### tickerId

`string`

The id of the ticker to be found.

##### args?

`TArgs`

The args of the ticker.

#### Returns

[`Ticker`](Ticker.md)\<`TArgs`\> \| `undefined`

The ticker if found, undefined otherwise.

#### Deprecated

Use `tickers.find` from `@drincs/pixi-vn` instead.

***

### ~~forceCompletionOfTicker()~~

> **forceCompletionOfTicker**(`id`, `alias?`): `Promise`\<`void`\>

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:407](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L407)

This method force the completion of the tickers that are running.
This funcions is called in the next step.

#### Parameters

##### id

`string`

The id of the ticker. If the alias provided, the id is the id of the sequence of tickers.

##### alias?

`string`

The alias of the sequence of tickers.

#### Returns

`Promise`\<`void`\>

#### Deprecated

Use `tickers.forceCompletion` from `@drincs/pixi-vn` instead.

***

### ~~getHtmlLayer()~~

> **getHtmlLayer**(`id`): `HTMLElement` \| `undefined`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:520](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L520)

Get a HTML layer from the canvas.

#### Parameters

##### id

`string`

The id of the layer.

#### Returns

`HTMLElement` \| `undefined`

#### Deprecated

Use [htmlLayers](#htmllayers).get instead.

***

### ~~getLayer()~~

> **getLayer**(`label`): [`Layer`](../type-aliases/Layer.md) \| `null`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:471](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L471)

Get a layer from the canvas.

#### Parameters

##### label

`string`

The label of the layer.

#### Returns

[`Layer`](../type-aliases/Layer.md) \| `null`

The layer.

#### Example

```ts
const uiLayer = canvas.getLayer("ui");
```

#### Deprecated

Use [layers](#layers).get instead.

***

### init()

> **init**(`element`, `options`, `devtoolsOptions?`): `Promise`\<`void`\>

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:80](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L80)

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

### ~~isTickerPaused()~~

> **isTickerPaused**(`alias`, `tickerId?`): `boolean`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:354](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L354)

#### Parameters

##### alias

`string`

The alias of the canvas element that will use the ticker.

##### tickerId?

`string`

The ticker that will be checked.

#### Returns

`boolean`

If the ticker is paused.

#### Deprecated

Use `tickers.isPaused` from `@drincs/pixi-vn` instead.
Check if a ticker is paused.

***

### ~~onTickerComplete()~~

> **onTickerComplete**(`tickerId`, `options`): `void`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:558](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L558)

#### Parameters

##### tickerId

`string`

##### options

###### aliasToRemoveAfter

`string`[]

###### ignoreTickerSteps?

`boolean`

###### stopTicker?

`boolean`

###### tickerAliasToResume

`string`[]

###### tickerIdToResume

`string`[]

#### Returns

`void`

#### Deprecated

Use `tickers.onComplete` from `@drincs/pixi-vn` instead.

***

### pause()

> **pause**(): `void`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:375](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L375)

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

### ~~pauseTicker()~~

> **pauseTicker**(`filters`): `string`[]

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:306](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L306)

Pause a ticker. If a paused ticker have a time to be removed, it will be removed after the time.

#### Parameters

##### filters

\{ `canvasAlias`: `string`; `tickerIdsExcluded?`: `string`[]; \} \| \{ `id`: `string` \| `string`[]; \}

The filters to pause the ticker.

###### Type Literal

\{ `canvasAlias`: `string`; `tickerIdsExcluded?`: `string`[]; \}

The filters to pause the ticker.

###### canvasAlias

`string`

The alias of the canvas element that will use the ticker.
Will pause all tickers that are connected to this canvas element.

###### tickerIdsExcluded?

`string`[]

Ticker ids excluded from the pause. If not provided, all tickers will be paused.

***

###### Type Literal

\{ `id`: `string` \| `string`[]; \}

The filters to pause the ticker.

###### id

`string` \| `string`[]

The id of the ticker to be paused. If provided, only this ticker will be paused.

#### Returns

`string`[]

The ids of the paused tickers.

#### Deprecated

Use `tickers.pause` from `@drincs/pixi-vn` instead.

***

### remove()

> **remove**(`alias`, `options?`): `void`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:169](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L169)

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

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:198](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L198)

Remove all canvas elements from the canvas.

#### Returns

`void`

***

### ~~removeAllTickers()~~

> **removeAllTickers**(): `void`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:293](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L293)

Remove all tickers from the canvas.

#### Returns

`void`

#### Deprecated

Use `tickers.removeAll` from `@drincs/pixi-vn` instead.

***

### ~~removeHtmlLayer()~~

> **removeHtmlLayer**(`id`): `void`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:514](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L514)

Get a HTML layer from the canvas.

#### Parameters

##### id

`string`

The id of the layer to be removed.

#### Returns

`void`

#### Deprecated

Use [htmlLayers](#htmllayers).remove instead.

***

### ~~removeLayer()~~

> **removeLayer**(`label`): `void`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:481](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L481)

Remove a layer from the canvas.

#### Parameters

##### label

`string`

The label of the layer to be removed.

#### Returns

`void`

#### Example

```ts
canvas.removeLayer("ui");
```

#### Deprecated

Use [layers](#layers).remove instead.

***

### ~~removeTicker()~~

> **removeTicker**(`tickerId`): `void`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:299](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L299)

Remove a ticker by the id.

#### Parameters

##### tickerId

`string` \| `string`[]

The id or an array of ids of the ticker to be removed.

#### Returns

`void`

#### Deprecated

Use `tickers.remove` from `@drincs/pixi-vn` instead.

***

### restore()

> **restore**(`data`): `Promise`\<`void`\>

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:554](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L554)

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

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:383](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L383)

Resume the rendering of gameLayer, resume tickers that were paused by [pause](#pause) and end the
suspension of animations and videos, applying their requested playback state: animations and
videos stopped before or during the pause stay stopped. Elements removed from gameLayer (or
destroyed) while paused are not restarted: such an `AnimatedSprite` is stopped. A video is played
again only if a sprite that showed it is still in gameLayer, not destroyed and still showing it.

#### Returns

`void`

***

### ~~resumeTicker()~~

> **resumeTicker**(`filters`): `void`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:331](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L331)

Resume a ticker.

#### Parameters

##### filters

\{ `canvasAlias`: `string`; \} \| \{ `id`: `string` \| `string`[]; \}

The filters to resume the ticker.

###### Type Literal

\{ `canvasAlias`: `string`; \}

The filters to resume the ticker.

###### canvasAlias

`string`

The alias of the canvas element that will use the ticker.
Will resume all tickers that are connected to this canvas element.

***

###### Type Literal

\{ `id`: `string` \| `string`[]; \}

The filters to resume the ticker.

###### id

`string` \| `string`[]

The id of the ticker to be resumed. If provided, only this ticker will be resumed.

#### Returns

`void`

#### Deprecated

Use `tickers.resume` from `@drincs/pixi-vn` instead.

***

### ~~transferTickers()~~

> **transferTickers**(`oldAlias`, `newAlias`, `mode?`): `void`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:127](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L127)

Transfer the tickers from an old alias to a new alias.

#### Parameters

##### oldAlias

`string`

Old alias

##### newAlias

`string`

New alias

##### mode?

`"move"` \| `"duplicate"`

If "move", the old alias will be removed from the ticker. If "duplicate", the old alias will be kept in the ticker.

#### Returns

`void`

#### Deprecated

Use `tickers.transfer` from `@drincs/pixi-vn` instead.

***

### ~~unlinkComponentFromTicker()~~

> **unlinkComponentFromTicker**(`alias`, `ticker?`): `void`

Defined in: [src/canvas/interfaces/CanvasManagerInterface.ts:285](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/interfaces/CanvasManagerInterface.ts#L285)

Remove a connection between a canvas element and a ticker.
And remove the ticker if there is no canvas element connected to it.

#### Parameters

##### alias

`string` \| `string`[]

The alias of the canvas element that will use the ticker.

##### ticker?

`string` \| (new () => [`Ticker`](Ticker.md)\<`any`\>)

The ticker class to be removed.

#### Returns

`void`

#### Example

```ts
canvas.unlinkComponentFromTicker("alien", RotateTicker)
```

#### Deprecated

Use `tickers.unlinkComponent` from `@drincs/pixi-vn` instead.
