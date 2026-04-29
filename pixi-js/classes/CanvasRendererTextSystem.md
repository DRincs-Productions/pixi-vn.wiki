[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / CanvasRendererTextSystem

# Class: CanvasRendererTextSystem

Defined in: node\_modules/pixi.js/lib/scene/text/canvas/CanvasTextSystem.d.ts:9

System plugin to the renderer to manage canvas text for Canvas2D.

## Advanced

## Extends

- [`AbstractTextSystem`](AbstractTextSystem.md)

## Constructors

### Constructor

> **new CanvasRendererTextSystem**(`renderer`): `CanvasRendererTextSystem`

Defined in: node\_modules/pixi.js/lib/scene/text/canvas/CanvasTextSystem.d.ts:15

#### Parameters

##### renderer

[`Renderer`](../type-aliases/Renderer.md)

#### Returns

`CanvasRendererTextSystem`

#### Overrides

[`AbstractTextSystem`](AbstractTextSystem.md).[`constructor`](AbstractTextSystem.md#constructor)

## Properties

### \_renderer

> `protected` `readonly` **\_renderer**: [`Renderer`](../type-aliases/Renderer.md)

Defined in: node\_modules/pixi.js/lib/scene/text/shared/AbstractTextSystem.d.ts:12

#### Inherited from

[`AbstractTextSystem`](AbstractTextSystem.md).[`_renderer`](AbstractTextSystem.md#_renderer)

## Methods

### decreaseReferenceCount()

> **decreaseReferenceCount**(`textKey`): `void`

Defined in: node\_modules/pixi.js/lib/scene/text/shared/AbstractTextSystem.d.ts:59

Decreases the reference count for a texture associated with a text key.
When the reference count reaches zero, the texture is returned to the pool.

#### Parameters

##### textKey

`string`

The unique key identifying the text style configuration

#### Returns

`void`

#### Remarks

This method is crucial for memory management, ensuring textures are properly
cleaned up when they are no longer needed by any Text instances.

#### Inherited from

[`AbstractTextSystem`](AbstractTextSystem.md).[`decreaseReferenceCount`](AbstractTextSystem.md#decreasereferencecount)

***

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/text/shared/AbstractTextSystem.d.ts:78

Generic destroy methods to be overridden by the subclass

#### Returns

`void`

#### Inherited from

[`AbstractTextSystem`](AbstractTextSystem.md).[`destroy`](AbstractTextSystem.md#destroy)

***

### getManagedTexture()

> **getManagedTexture**(`text`): [`Texture`](Texture.md)\<[`TextureSource`](TextureSource.md)\<`any`\>\>

Defined in: node\_modules/pixi.js/lib/scene/text/shared/AbstractTextSystem.d.ts:50

Gets or creates a managed texture for a Text object. This method handles texture reuse and reference counting.

#### Parameters

##### text

[`Text`](Text.md)

The Text object that needs a texture

#### Returns

[`Texture`](Texture.md)\<[`TextureSource`](TextureSource.md)\<`any`\>\>

A Texture instance that represents the rendered text

#### Remarks

This method performs the following:
1. Sets the appropriate resolution based on auto-resolution settings
2. Checks if a texture already exists for the text's style
3. Creates a new texture if needed or returns an existing one
4. Manages reference counting for texture reuse

#### Inherited from

[`AbstractTextSystem`](AbstractTextSystem.md).[`getManagedTexture`](AbstractTextSystem.md#getmanagedtexture)

***

### getReferenceCount()

> **getReferenceCount**(`textKey`): `number`

Defined in: node\_modules/pixi.js/lib/scene/text/shared/AbstractTextSystem.d.ts:65

Gets the current reference count for a texture associated with a text key.

#### Parameters

##### textKey

`string`

The unique key identifying the text style configuration

#### Returns

`number`

The number of Text instances currently using this texture

#### Inherited from

[`AbstractTextSystem`](AbstractTextSystem.md).[`getReferenceCount`](AbstractTextSystem.md#getreferencecount)

***

### getTexture()

#### Call Signature

> **getTexture**(`text`, `resolution`, `style`, `textKey`): [`Texture`](Texture.md)

Defined in: node\_modules/pixi.js/lib/scene/text/shared/AbstractTextSystem.d.ts:17

##### Parameters

###### text

`string`

###### resolution

`number`

###### style

[`TextStyle`](TextStyle.md)

###### textKey

`string`

##### Returns

[`Texture`](Texture.md)

##### Deprecated

since 8.0.0

##### Inherited from

[`AbstractTextSystem`](AbstractTextSystem.md).[`getTexture`](AbstractTextSystem.md#gettexture)

#### Call Signature

> **getTexture**(`options`): [`Texture`](Texture.md)

Defined in: node\_modules/pixi.js/lib/scene/text/shared/AbstractTextSystem.d.ts:27

This is a function that will create a texture from a text string, style and resolution.
Useful if you want to make a texture of your text and use if for various pixi things!

##### Parameters

###### options

[`CanvasTextOptions`](../interfaces/CanvasTextOptions.md)

The options of the text that will be used to generate the texture.

##### Returns

[`Texture`](Texture.md)

the newly created texture

##### Inherited from

[`AbstractTextSystem`](AbstractTextSystem.md).[`getTexture`](AbstractTextSystem.md#gettexture)

***

### ~~renderTextToCanvas()~~

> **renderTextToCanvas**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/text/shared/AbstractTextSystem.d.ts:38

Renders text to its canvas, and updates its texture.

#### Returns

`void`

#### Deprecated

since 8.10.0

#### Inherited from

[`AbstractTextSystem`](AbstractTextSystem.md).[`renderTextToCanvas`](AbstractTextSystem.md#rendertexttocanvas)

***

### returnTexture()

> **returnTexture**(`texture`): `void`

Defined in: node\_modules/pixi.js/lib/scene/text/shared/AbstractTextSystem.d.ts:33

Returns a texture that was created wit the above `getTexture` function.
Handy if you are done with a texture and want to return it to the pool.

#### Parameters

##### texture

[`Texture`](Texture.md)

The texture to be returned.

#### Returns

`void`

#### Inherited from

[`AbstractTextSystem`](AbstractTextSystem.md).[`returnTexture`](AbstractTextSystem.md#returntexture)
