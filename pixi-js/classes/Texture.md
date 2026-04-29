[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / Texture

# Class: Texture\<TextureSourceType\>

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/Texture.d.ts:132

A texture stores the information that represents an image or part of an image.

A texture must have a loaded resource passed to it to work. It does not contain any
loading mechanisms.

The Assets class can be used to load a texture from a file. This is the recommended
way as it will handle the loading and caching for you.

```js

const texture = await Assets.load('assets/image.png');

// once Assets has loaded the image it will be available via the from method
const sameTexture = Texture.from('assets/image.png');
// another way to access the texture once loaded
const sameAgainTexture = Assets.get('assets/image.png');

const sprite1 = new Sprite(texture);

```

It cannot be added to the display list directly; instead use it as the texture for a Sprite.
If no frame is provided for a texture, then the whole image is used.

You can directly create a texture from an image and then reuse it multiple times like this :

```js
import { Sprite, Texture } from 'pixi.js';

const texture = await Assets.load('assets/image.png');
const sprite1 = new Sprite(texture);
const sprite2 = new Sprite(texture);
```

If you didn't pass the texture frame to constructor, it enables `noFrame` mode:
it subscribes on baseTexture events, it automatically resizes at the same time as baseTexture.

## Standard

## Extends

- [`EventEmitter`](EventEmitter.md)\<\{ `destroy`: `Texture`; `update`: `Texture`; \}\>

## Extended by

- [`RenderTexture`](RenderTexture.md)

## Type Parameters

### TextureSourceType

`TextureSourceType` *extends* [`TextureSource`](TextureSource.md) = [`TextureSource`](TextureSource.md)

## Implements

- [`BindableTexture`](../interfaces/BindableTexture.md)

## Constructors

### Constructor

> **new Texture**\<`TextureSourceType`\>(`options?`): `Texture`\<`TextureSourceType`\>

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/Texture.d.ts:217

#### Parameters

##### options?

[`TextureOptions`](../interfaces/TextureOptions.md)\<`TextureSourceType`\>

Options for the texture

#### Returns

`Texture`\<`TextureSourceType`\>

#### Overrides

[`EventEmitter`](EventEmitter.md).[`constructor`](EventEmitter.md#constructor)

## Properties

### \_source

> **\_source**: `TextureSourceType`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/Texture.d.ts:154

**`Internal`**

***

### defaultAnchor?

> `readonly` `optional` **defaultAnchor?**: `object`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/Texture.d.ts:170

Anchor point that is used as default if sprite is created with this texture.
Changing the `defaultAnchor` at a later point of time will not update Sprite's anchor point.

#### x

> **x**: `number`

#### y

> **y**: `number`

#### Default

```ts
{0,0}
```

***

### defaultBorders?

> `readonly` `optional` **defaultBorders?**: [`TextureBorders`](../interfaces/TextureBorders.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/Texture.d.ts:179

Default width of the non-scalable border that is used if 9-slice plane is created with this texture.

#### Since

7.2.0

#### See

NineSliceSprite

***

### destroyed

> `readonly` **destroyed**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/Texture.d.ts:152

Has the texture been destroyed?

***

### dynamic

> **dynamic**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/Texture.d.ts:210

Set to true if you plan on modifying the uvs of this texture.
When this is the case, sprites and other objects using the texture will
make sure to listen for changes to the uvs and update their vertices accordingly.

***

### frame

> `readonly` **frame**: [`Rectangle`](Rectangle.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/Texture.d.ts:184

This is the area of the BaseTexture image to actually copy to the Canvas / WebGL when rendering,
irrespective of the actual frame size or placement (which can be influenced by trimmed texture atlases)

***

### isTexture

> `readonly` **isTexture**: `true` = `true`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/Texture.d.ts:213

is it a texture? yes! used for type checking

***

### label?

> `optional` **label?**: `string`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/Texture.d.ts:145

label used for debugging

***

### noFrame

> **noFrame**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/Texture.d.ts:204

Does this Texture have any frame data assigned to it?

This mode is enabled automatically if no frame was passed inside constructor.

In this mode texture is subscribed to baseTexture events, and fires `update` on any change.

Beware, after loading or resize of baseTexture event can fired two times!
If you want more control, subscribe on baseTexture itself.

#### Example

```ts
texture.on('update', () => {});
```

***

### orig

> `readonly` **orig**: [`Rectangle`](Rectangle.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/Texture.d.ts:186

This is the area of original texture, before it was put in atlas.

***

### rotate

> `readonly` **rotate**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/Texture.d.ts:162

Indicates whether the texture is rotated inside the atlas
set to 2 to compensate for texture packer rotation
set to 6 to compensate for spine packer rotation
can be used to rotate or mirror sprites
See [groupD8](../variables/groupD8.md) for explanation

***

### trim

> `readonly` **trim**: [`Rectangle`](Rectangle.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/Texture.d.ts:191

This is the trimmed area of original texture, before it was put in atlas
Please call `updateUvs()` after you change coordinates of `trim` manually.

***

### uid

> `readonly` **uid**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/Texture.d.ts:147

unique id for this texture

***

### uvs

> `readonly` **uvs**: [`UVs`](../type-aliases/UVs.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/Texture.d.ts:164

A uvs object based on the given frame and the texture source

***

### EMPTY

> `static` **EMPTY**: `Texture`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/Texture.d.ts:243

an Empty Texture used internally by the engine

***

### from

> `static` **from**: (`id`, `skipCache?`) => `Texture`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/Texture.d.ts:143

Helper function that creates a returns Texture based on the source you provide.
The source should be loaded and ready to go. If not its best to grab the asset using Assets.

#### Parameters

##### id

[`TextureSourceLike`](../type-aliases/TextureSourceLike.md)

String or Source to create texture from

##### skipCache?

`boolean`

Skip adding the texture to the cache

#### Returns

`Texture`

The texture based on the Id provided

***

### prefixed

> `static` **prefixed**: `string` \| `boolean`

Defined in: node\_modules/eventemitter3/index.d.ts:9

#### Inherited from

[`EventEmitter`](EventEmitter.md).[`prefixed`](EventEmitter.md#prefixed)

***

### WHITE

> `static` **WHITE**: `Texture`\<[`BufferImageSource`](BufferImageSource.md)\>

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/Texture.d.ts:245

a White texture used internally by the engine

## Accessors

### baseTexture

#### Get Signature

> **get** **baseTexture**(): [`TextureSource`](TextureSource.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/Texture.d.ts:241

##### Deprecated

since 8.0.0

##### Returns

[`TextureSource`](TextureSource.md)

***

### height

#### Get Signature

> **get** **height**(): `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/Texture.d.ts:226

The height of the Texture in pixels.

##### Returns

`number`

***

### source

#### Get Signature

> **get** **source**(): `TextureSourceType`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/Texture.d.ts:220

the underlying source of the texture (equivalent of baseTexture in v7)

##### Returns

`TextureSourceType`

#### Set Signature

> **set** **source**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/Texture.d.ts:218

##### Parameters

###### value

`TextureSourceType`

##### Returns

`void`

#### Implementation of

[`BindableTexture`](../interfaces/BindableTexture.md).[`source`](../interfaces/BindableTexture.md#source)

***

### textureMatrix

#### Get Signature

> **get** **textureMatrix**(): [`TextureMatrix`](TextureMatrix.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/Texture.d.ts:222

returns a TextureMatrix instance for this texture. By default, that object is not created because its heavy.

##### Returns

[`TextureMatrix`](TextureMatrix.md)

***

### width

#### Get Signature

> **get** **width**(): `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/Texture.d.ts:224

The width of the Texture in pixels.

##### Returns

`number`

## Methods

### addListener()

> **addListener**\<`T`\>(`event`, `fn`, `context?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:45

#### Type Parameters

##### T

`T` *extends* `"update"` \| `"destroy"`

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

`EventEmitter.addListener`

***

### destroy()

> **destroy**(`destroySource?`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/Texture.d.ts:233

Destroys this texture

#### Parameters

##### destroySource?

`boolean`

Destroy the source when the texture is destroyed.

#### Returns

`void`

***

### emit()

> **emit**\<`T`\>(`event`, ...`args`): `boolean`

Defined in: node\_modules/eventemitter3/index.d.ts:32

Calls each of the listeners registered for a given event.

#### Type Parameters

##### T

`T` *extends* `"update"` \| `"destroy"`

#### Parameters

##### event

`T`

##### args

...[`ArgumentMap`](../namespaces/EventEmitter/type-aliases/ArgumentMap.md)\<\{ `destroy`: `Texture`; `update`: `Texture`; \}\>\[`Extract`\<`T`, `"update"` \| `"destroy"`\>\]

#### Returns

`boolean`

#### Inherited from

`EventEmitter.emit`

***

### eventNames()

> **eventNames**(): (`"update"` \| `"destroy"`)[]

Defined in: node\_modules/eventemitter3/index.d.ts:15

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

(`"update"` \| `"destroy"`)[]

#### Inherited from

`EventEmitter.eventNames`

***

### listenerCount()

> **listenerCount**(`event`): `number`

Defined in: node\_modules/eventemitter3/index.d.ts:27

Return the number of listeners listening to a given event.

#### Parameters

##### event

`"update"` \| `"destroy"`

#### Returns

`number`

#### Inherited from

`EventEmitter.listenerCount`

***

### listeners()

> **listeners**\<`T`\>(`event`): (...`args`) => `void`[]

Defined in: node\_modules/eventemitter3/index.d.ts:20

Return the listeners registered for a given event.

#### Type Parameters

##### T

`T` *extends* `"update"` \| `"destroy"`

#### Parameters

##### event

`T`

#### Returns

(...`args`) => `void`[]

#### Inherited from

`EventEmitter.listeners`

***

### off()

> **off**\<`T`\>(`event`, `fn?`, `context?`, `once?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:69

#### Type Parameters

##### T

`T` *extends* `"update"` \| `"destroy"`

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

`EventEmitter.off`

***

### on()

> **on**\<`T`\>(`event`, `fn`, `context?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:40

Add a listener for a given event.

#### Type Parameters

##### T

`T` *extends* `"update"` \| `"destroy"`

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

`EventEmitter.on`

***

### once()

> **once**\<`T`\>(`event`, `fn`, `context?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:54

Add a one-time listener for a given event.

#### Type Parameters

##### T

`T` *extends* `"update"` \| `"destroy"`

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

`EventEmitter.once`

***

### removeAllListeners()

> **removeAllListeners**(`event?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:79

Remove all listeners, or those of the specified event.

#### Parameters

##### event?

`"update"` \| `"destroy"`

#### Returns

`this`

#### Inherited from

`EventEmitter.removeAllListeners`

***

### removeListener()

> **removeListener**\<`T`\>(`event`, `fn?`, `context?`, `once?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:63

Remove the listeners of a given event.

#### Type Parameters

##### T

`T` *extends* `"update"` \| `"destroy"`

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

`EventEmitter.removeListener`

***

### update()

> **update**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/Texture.d.ts:239

Call this if you have modified the `texture outside` of the constructor.

If you have modified this texture's source, you must separately call `texture.source.update()` to see those changes.

#### Returns

`void`

***

### updateUvs()

> **updateUvs**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/Texture.d.ts:228

Call this function when you have modified the frame of this texture.

#### Returns

`void`
