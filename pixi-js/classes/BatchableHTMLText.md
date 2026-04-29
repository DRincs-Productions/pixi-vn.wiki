[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / BatchableHTMLText

# Class: BatchableHTMLText

Defined in: node\_modules/pixi.js/lib/scene/text-html/BatchableHTMLText.d.ts:8

**`Internal`**

The BatchableHTMLText class extends the BatchableSprite class and is used to handle HTML text rendering.
It includes a promise for the texture as generating the HTML texture takes some time.

## Extends

- [`BatchableSprite`](BatchableSprite.md)

## Constructors

### Constructor

> **new BatchableHTMLText**(): `BatchableHTMLText`

#### Returns

`BatchableHTMLText`

#### Inherited from

[`BatchableSprite`](BatchableSprite.md).[`constructor`](BatchableSprite.md#constructor)

## Properties

### attributeSize

> `readonly` **attributeSize**: `4` = `4`

Defined in: node\_modules/pixi.js/lib/scene/sprite/BatchableSprite.d.ts:16

The size of the attribute data for this quad element.

#### Inherited from

[`BatchableSprite`](BatchableSprite.md).[`attributeSize`](BatchableSprite.md#attributesize)

***

### batcherName

> **batcherName**: `string`

Defined in: node\_modules/pixi.js/lib/scene/sprite/BatchableSprite.d.ts:14

The name of the batcher to use. Must be registered.

#### Inherited from

[`BatchableSprite`](BatchableSprite.md).[`batcherName`](BatchableSprite.md#batchername)

***

### bounds

> **bounds**: [`BoundsData`](../interfaces/BoundsData.md)

Defined in: node\_modules/pixi.js/lib/scene/sprite/BatchableSprite.d.ts:22

The bounds data for this quad element.

#### Inherited from

[`BatchableSprite`](BatchableSprite.md).[`bounds`](BatchableSprite.md#bounds)

***

### currentKey

> **currentKey**: `string`

Defined in: node\_modules/pixi.js/lib/scene/text-html/BatchableHTMLText.d.ts:11

***

### generatingTexture

> **generatingTexture**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/text-html/BatchableHTMLText.d.ts:10

***

### indexSize

> `readonly` **indexSize**: `6` = `6`

Defined in: node\_modules/pixi.js/lib/scene/sprite/BatchableSprite.d.ts:17

The size of the index data for this quad element.

#### Inherited from

[`BatchableSprite`](BatchableSprite.md).[`indexSize`](BatchableSprite.md#indexsize)

***

### packAsQuad

> `readonly` **packAsQuad**: `true` = `true`

Defined in: node\_modules/pixi.js/lib/scene/sprite/BatchableSprite.d.ts:18

Indicates that this element should be packed as a quad.

#### Inherited from

[`BatchableSprite`](BatchableSprite.md).[`packAsQuad`](BatchableSprite.md#packasquad)

***

### renderable

> **renderable**: [`Container`](Container.md)

Defined in: node\_modules/pixi.js/lib/scene/sprite/BatchableSprite.d.ts:20

#### Inherited from

[`BatchableSprite`](BatchableSprite.md).[`renderable`](BatchableSprite.md#renderable)

***

### roundPixels

> **roundPixels**: `0` \| `1`

Defined in: node\_modules/pixi.js/lib/scene/sprite/BatchableSprite.d.ts:23

Determines whether the element should be rounded to the nearest pixel.
- 0: No rounding (default)
- 1: Round to nearest pixel
This can help with visual consistency, especially for pixel art styles.

#### Inherited from

[`BatchableSprite`](BatchableSprite.md).[`roundPixels`](BatchableSprite.md#roundpixels)

***

### texture

> **texture**: [`Texture`](Texture.md)

Defined in: node\_modules/pixi.js/lib/scene/sprite/BatchableSprite.d.ts:21

The texture to be used for rendering.

#### Inherited from

[`BatchableSprite`](BatchableSprite.md).[`texture`](BatchableSprite.md#texture)

***

### texturePromise

> **texturePromise**: `Promise`\<[`Texture`](Texture.md)\<[`TextureSource`](TextureSource.md)\<`any`\>\>\>

Defined in: node\_modules/pixi.js/lib/scene/text-html/BatchableHTMLText.d.ts:9

***

### topology

> **topology**: [`Topology`](../type-aliases/Topology.md)

Defined in: node\_modules/pixi.js/lib/scene/sprite/BatchableSprite.d.ts:15

The topology to be used for rendering.

#### Inherited from

[`BatchableSprite`](BatchableSprite.md).[`topology`](BatchableSprite.md#topology)

***

### transform

> **transform**: [`Matrix`](Matrix.md)

Defined in: node\_modules/pixi.js/lib/scene/sprite/BatchableSprite.d.ts:19

The transform matrix of the element.
This matrix represents the position, scale, rotation, and skew of the element.

#### Inherited from

[`BatchableSprite`](BatchableSprite.md).[`transform`](BatchableSprite.md#transform)

## Accessors

### blendMode

#### Get Signature

> **get** **blendMode**(): [`BLEND_MODES`](../type-aliases/BLEND_MODES.md)

Defined in: node\_modules/pixi.js/lib/scene/sprite/BatchableSprite.d.ts:29

The blend mode to be applied.

##### Returns

[`BLEND_MODES`](../type-aliases/BLEND_MODES.md)

The blend mode to be applied.

#### Inherited from

[`BatchableSprite`](BatchableSprite.md).[`blendMode`](BatchableSprite.md#blendmode)

***

### color

#### Get Signature

> **get** **color**(): `number`

Defined in: node\_modules/pixi.js/lib/scene/sprite/BatchableSprite.d.ts:30

The color of the element that will be multiplied with the texture color.
This is typically represented as a 32-bit integer in RGBA format.

##### Returns

`number`

The color of the element that will be multiplied with the texture color.
This is typically represented as a 32-bit integer in RGBA format.

#### Inherited from

[`BatchableSprite`](BatchableSprite.md).[`color`](BatchableSprite.md#color)

## Methods

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/text-html/BatchableHTMLText.d.ts:13

Destroys the BatchableHTMLText instance. Returns the texture promise to the renderer and cleans up references.

#### Returns

`void`

#### Overrides

[`BatchableSprite`](BatchableSprite.md).[`destroy`](BatchableSprite.md#destroy)

***

### reset()

> **reset**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/sprite/BatchableSprite.d.ts:31

#### Returns

`void`

#### Inherited from

[`BatchableSprite`](BatchableSprite.md).[`reset`](BatchableSprite.md#reset)
