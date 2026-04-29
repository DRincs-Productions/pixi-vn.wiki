[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / Spritesheet

# Class: Spritesheet\<S\>

Defined in: node\_modules/pixi.js/lib/spritesheet/Spritesheet.d.ts:206

Utility class for maintaining reference to a collection
of Textures on a single Spritesheet.

To access a sprite sheet from your code you may pass its JSON data file to Pixi's loader:

```js
import { Assets } from 'pixi.js';

const sheet = await Assets.load('images/spritesheet.json');
```

Alternately, you may circumvent the loader by instantiating the Spritesheet directly:

```js
import { Spritesheet } from 'pixi.js';

const sheet = new Spritesheet(texture, spritesheetData);
await sheet.parse();
console.log('Spritesheet ready to use!');
```

With the `sheet.textures` you can create Sprite objects, and `sheet.animations` can be used to create an AnimatedSprite.

Here's an example of a sprite sheet JSON data file:
```json
{
    "frames": {
        "enemy1.png":
        {
            "frame": {"x":103,"y":1,"w":32,"h":32},
            "spriteSourceSize": {"x":0,"y":0,"w":32,"h":32},
            "sourceSize": {"w":32,"h":32},
            "anchor": {"x":0.5,"y":0.5}
        },
        "enemy2.png":
        {
            "frame": {"x":103,"y":35,"w":32,"h":32},
            "spriteSourceSize": {"x":0,"y":0,"w":32,"h":32},
            "sourceSize": {"w":32,"h":32},
            "anchor": {"x":0.5,"y":0.5}
        },
        "button.png":
        {
            "frame": {"x":1,"y":1,"w":100,"h":100},
            "spriteSourceSize": {"x":0,"y":0,"w":100,"h":100},
            "sourceSize": {"w":100,"h":100},
            "anchor": {"x":0,"y":0},
            "borders": {"left":35,"top":35,"right":35,"bottom":35}
        }
    },

    "animations": {
        "enemy": ["enemy1.png","enemy2.png"]
    },

    "meta": {
        "image": "sheet.png",
        "format": "RGBA8888",
        "size": {"w":136,"h":102},
        "scale": "1"
    }
}
```
Sprite sheets can be packed using tools like [https://codeandweb.com/texturepacker\|TexturePacker](https://codeandweb.com/texturepacker|TexturePacker),
[https://renderhjs.net/shoebox/\|Shoebox](https://renderhjs.net/shoebox/|Shoebox) or [https://github.com/krzysztof-o/spritesheet.js\|Spritesheet.js](https://github.com/krzysztof-o/spritesheet.js|Spritesheet.js).
Default anchor points (see [Texture#defaultAnchor](Texture.md#defaultanchor)), default 9-slice borders
(see [Texture#defaultBorders](RenderTexture.md#defaultborders)) and grouping of animation sprites are currently only
supported by TexturePacker.

Alternative ways for loading spritesheet image if you need more control:

```js
import { Assets } from 'pixi.js';

const sheetTexture = await Assets.load('images/spritesheet.png');
Assets.add({
    alias: 'atlas',
    src: 'images/spritesheet.json',
    data: {texture: sheetTexture} // using of preloaded texture
});
const sheet = await Assets.load('atlas')
```

or:

```js
import { Assets } from 'pixi.js';

Assets.add({
    alias: 'atlas',
    src: 'images/spritesheet.json',
    data: {imageFilename: 'my-spritesheet.2x.avif'} // using of custom filename located in "images/my-spritesheet.2x.avif"
});
const sheet = await Assets.load('atlas')
```

## Standard

## Type Parameters

### S

`S` *extends* [`SpritesheetData`](../interfaces/SpritesheetData.md) = [`SpritesheetData`](../interfaces/SpritesheetData.md)

## Constructors

### Constructor

> **new Spritesheet**\<`S`\>(`options`): `Spritesheet`\<`S`\>

Defined in: node\_modules/pixi.js/lib/spritesheet/Spritesheet.d.ts:266

#### Parameters

##### options

[`SpritesheetOptions`](../interfaces/SpritesheetOptions.md)\<`S`\>

Options to use when constructing a new Spritesheet.

#### Returns

`Spritesheet`\<`S`\>

### Constructor

> **new Spritesheet**\<`S`\>(`texture`, `data`): `Spritesheet`\<`S`\>

Defined in: node\_modules/pixi.js/lib/spritesheet/Spritesheet.d.ts:271

#### Parameters

##### texture

[`BindableTexture`](../interfaces/BindableTexture.md)

Reference to the source BaseTexture object.

##### data

`S`

Spritesheet image data.

#### Returns

`Spritesheet`\<`S`\>

## Properties

### animations

> **animations**: `Record`\<keyof `NonNullable`\<`S`\[`"animations"`\]\>, [`Texture`](Texture.md)[]\>

Defined in: node\_modules/pixi.js/lib/spritesheet/Spritesheet.d.ts:233

A map containing the textures for each animation.
Can be used to create an [AnimatedSprite](AnimatedSprite.md):

#### Example

```ts
import { AnimatedSprite } from 'pixi.js';

new AnimatedSprite(sheet.animations['anim_name']);
```

***

### cachePrefix

> `readonly` **cachePrefix**: `string`

Defined in: node\_modules/pixi.js/lib/spritesheet/Spritesheet.d.ts:261

Prefix string to add to global cache

***

### data

> **data**: `S`

Defined in: node\_modules/pixi.js/lib/spritesheet/Spritesheet.d.ts:238

Reference to the original JSON data.

***

### linkedSheets

> **linkedSheets**: `Spritesheet`\<`S`\>[]

Defined in: node\_modules/pixi.js/lib/spritesheet/Spritesheet.d.ts:213

For multi-packed spritesheets, this contains a reference to all the other spritesheets it depends on.

***

### resolution

> **resolution**: `number`

Defined in: node\_modules/pixi.js/lib/spritesheet/Spritesheet.d.ts:240

The resolution of the spritesheet.

***

### textures

> **textures**: `Record`\<keyof `S`\[`"frames"`\], [`Texture`](Texture.md)\>

Defined in: node\_modules/pixi.js/lib/spritesheet/Spritesheet.d.ts:224

A map containing all textures of the sprite sheet.
Can be used to create a [Sprite](Sprite.md):

#### Example

```ts
import { Sprite } from 'pixi.js';

new Sprite(sheet.textures['image.png']);
```

***

### textureSource

> **textureSource**: [`TextureSource`](TextureSource.md)

Defined in: node\_modules/pixi.js/lib/spritesheet/Spritesheet.d.ts:215

Reference to the source texture.

***

### BATCH\_SIZE

> `readonly` `static` **BATCH\_SIZE**: `1000` = `1000`

Defined in: node\_modules/pixi.js/lib/spritesheet/Spritesheet.d.ts:211

The maximum number of Textures to build per process.

#### Advanced

## Methods

### destroy()

> **destroy**(`destroyBase?`): `void`

Defined in: node\_modules/pixi.js/lib/spritesheet/Spritesheet.d.ts:304

Destroy Spritesheet and don't use after this.

#### Parameters

##### destroyBase?

`boolean`

Whether to destroy the base texture as well

#### Returns

`void`

***

### parse()

> **parse**(): `Promise`\<`Record`\<`string`, [`Texture`](Texture.md)\<[`TextureSource`](TextureSource.md)\<`any`\>\>\>\>

Defined in: node\_modules/pixi.js/lib/spritesheet/Spritesheet.d.ts:276

Parse spritesheet from loaded data. This is done asynchronously
to prevent creating too many Texture within a single process.

#### Returns

`Promise`\<`Record`\<`string`, [`Texture`](Texture.md)\<[`TextureSource`](TextureSource.md)\<`any`\>\>\>\>

***

### parseSync()

> **parseSync**(): `Record`\<keyof `S`\[`"frames"`\], [`Texture`](Texture.md)\>

Defined in: node\_modules/pixi.js/lib/spritesheet/Spritesheet.d.ts:286

Parse spritesheet from loaded data. This is done synchronously
and is only suitable for smaller spritesheets (less than ~1000 frames)
or may cause too many Texture within a single process. However, synchronous parsing may be
more convenient since the called does not need to be asynchronous and is safe for
small-to-medium sized spritesheets.

Other than being synchronous, `parseSync` is otherwise identical to `.parse()`.

#### Returns

`Record`\<keyof `S`\[`"frames"`\], [`Texture`](Texture.md)\>
