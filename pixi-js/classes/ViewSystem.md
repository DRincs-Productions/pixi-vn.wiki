[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / ViewSystem

# Class: ViewSystem

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/view/ViewSystem.d.ts:61

The view system manages the main canvas that is attached to the DOM.
This main role is to deal with how the holding the view reference and dealing with how it is resized.

## Advanced

## Implements

- [`System`](../interfaces/System.md)\<[`ViewSystemOptions`](../interfaces/ViewSystemOptions.md), [`TypeOrBool`](../type-aliases/TypeOrBool.md)\<[`ViewSystemDestroyOptions`](../interfaces/ViewSystemDestroyOptions.md)\>\>

## Constructors

### Constructor

> **new ViewSystem**(): `ViewSystem`

#### Returns

`ViewSystem`

## Properties

### antialias

> **antialias**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/view/ViewSystem.d.ts:82

Whether to enable anti-aliasing. This may affect performance.

***

### canvas

> **canvas**: [`ICanvas`](../interfaces/ICanvas.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/view/ViewSystem.d.ts:71

The canvas element that everything is drawn to.

***

### renderTarget

> **renderTarget**: [`RenderTarget`](RenderTarget.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/view/ViewSystem.d.ts:90

The render target that the view is drawn to.

***

### screen

> **screen**: [`Rectangle`](Rectangle.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/view/ViewSystem.d.ts:88

Measurements of the screen. (0, 0, screenWidth, screenHeight).

Its safe to use as filterArea or hitArea for the whole stage.

***

### texture

> **texture**: [`Texture`](Texture.md)\<[`CanvasSource`](CanvasSource.md)\>

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/view/ViewSystem.d.ts:73

The texture that is used to draw the canvas to the screen.

***

### defaultOptions

> `static` **defaultOptions**: [`ViewSystemOptions`](../interfaces/ViewSystemOptions.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/view/ViewSystem.d.ts:69

The default options for the view system.

## Accessors

### autoDensity

#### Get Signature

> **get** **autoDensity**(): `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/view/ViewSystem.d.ts:79

Whether CSS dimensions of canvas view should be resized to screen dimensions automatically.
This is only supported for HTMLCanvasElement and will be ignored if the canvas is an OffscreenCanvas.

##### Returns

`boolean`

#### Set Signature

> **set** **autoDensity**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/view/ViewSystem.d.ts:80

##### Parameters

###### value

`boolean`

##### Returns

`void`

***

### resolution

#### Get Signature

> **get** **resolution**(): `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/view/ViewSystem.d.ts:92

The resolution / device pixel ratio of the renderer.

##### Returns

`number`

#### Set Signature

> **set** **resolution**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/view/ViewSystem.d.ts:93

##### Parameters

###### value

`number`

##### Returns

`void`

## Methods

### destroy()

> **destroy**(`options?`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/view/ViewSystem.d.ts:114

Destroys this System and optionally removes the canvas from the dom.

#### Parameters

##### options?

[`TypeOrBool`](../type-aliases/TypeOrBool.md)\<[`ViewSystemDestroyOptions`](../interfaces/ViewSystemDestroyOptions.md)\>

The options for destroying the view, or "false".

#### Returns

`void`

#### Example

```ts
viewSystem.destroy();
viewSystem.destroy(true);
viewSystem.destroy({ removeView: true });
```

#### Implementation of

[`System`](../interfaces/System.md).[`destroy`](../interfaces/System.md#destroy)

***

### init()

> **init**(`options`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/view/ViewSystem.d.ts:98

initiates the view system

#### Parameters

##### options

[`ViewSystemOptions`](../interfaces/ViewSystemOptions.md)

the options for the view

#### Returns

`void`

#### Implementation of

[`System`](../interfaces/System.md).[`init`](../interfaces/System.md#init)

***

### resize()

> **resize**(`desiredScreenWidth`, `desiredScreenHeight`, `resolution`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/view/ViewSystem.d.ts:105

Resizes the screen and canvas to the specified dimensions.

#### Parameters

##### desiredScreenWidth

`number`

The new width of the screen.

##### desiredScreenHeight

`number`

The new height of the screen.

##### resolution

`number`

#### Returns

`void`
