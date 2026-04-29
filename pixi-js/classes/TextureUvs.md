[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / TextureUvs

# Class: TextureUvs

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureUvs.d.ts:18

Stores a texture's frame in UV coordinates, in
which everything lies in the rectangle `[(0,0), (1,0),
(1,1), (0,1)]`.

| Corner       | Coordinates |
|--------------|-------------|
| Top-Left     | `(x0,y0)`   |
| Top-Right    | `(x1,y1)`   |
| Bottom-Right | `(x2,y2)`   |
| Bottom-Left  | `(x3,y3)`   |

## Advanced

## Constructors

### Constructor

> **new TextureUvs**(): `TextureUvs`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureUvs.d.ts:36

#### Returns

`TextureUvs`

## Properties

### uvsFloat32

> **uvsFloat32**: `Float32Array`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureUvs.d.ts:35

***

### x0

> **x0**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureUvs.d.ts:20

X-component of top-left corner `(x0,y0)`.

***

### x1

> **x1**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureUvs.d.ts:24

X-component of top-right corner `(x1,y1)`.

***

### x2

> **x2**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureUvs.d.ts:28

X-component of bottom-right corner `(x2,y2)`.

***

### x3

> **x3**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureUvs.d.ts:32

X-component of bottom-left corner `(x3,y3)`.

***

### y0

> **y0**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureUvs.d.ts:22

Y-component of top-left corner `(x0,y0)`.

***

### y1

> **y1**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureUvs.d.ts:26

Y-component of top-right corner `(x1,y1)`.

***

### y2

> **y2**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureUvs.d.ts:30

Y-component of bottom-right corner `(x2,y2)`.

***

### y3

> **y3**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureUvs.d.ts:34

Y-component of bottom-right corner `(x3,y3)`.

## Methods

### set()

> `protected` **set**(`frame`, `baseFrame`, `rotate`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureUvs.d.ts:44

Sets the texture Uvs based on the given frame information.

#### Parameters

##### frame

[`Rectangle`](Rectangle.md)

The frame of the texture

##### baseFrame

[`Size`](../interfaces/Size.md)

The base frame of the texture

##### rotate

`number`

Rotation of frame, see [groupD8](../variables/groupD8.md)

#### Returns

`void`

***

### toString()

> **toString**(): `string`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureUvs.d.ts:45

#### Returns

`string`
