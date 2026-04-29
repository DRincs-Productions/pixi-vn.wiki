[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / SpriteSheetJson

# Interface: SpriteSheetJson

Defined in: node\_modules/pixi.js/lib/spritesheet/spritesheetAsset.d.ts:18

Interface for the JSON data structure of a spritesheet.
This is used to define the structure of the JSON file that describes a spritesheet.
It includes metadata about the spritesheet and the frames it contains.

## See

 - [Spritesheet](../classes/Spritesheet.md)
 - [SpritesheetData](SpritesheetData.md)

## Advanced

## Extends

- [`SpritesheetData`](SpritesheetData.md)

## Properties

### animations?

> `optional` **animations?**: [`Dict`](../type-aliases/Dict.md)\<`string`[]\>

Defined in: node\_modules/pixi.js/lib/spritesheet/Spritesheet.d.ts:49

The animations of the atlas.

#### Inherited from

[`SpritesheetData`](SpritesheetData.md).[`animations`](SpritesheetData.md#animations)

***

### frames

> **frames**: [`Dict`](../type-aliases/Dict.md)\<[`SpritesheetFrameData`](SpritesheetFrameData.md)\>

Defined in: node\_modules/pixi.js/lib/spritesheet/Spritesheet.d.ts:47

The frames of the atlas.

#### Inherited from

[`SpritesheetData`](SpritesheetData.md).[`frames`](SpritesheetData.md#frames)

***

### meta

> **meta**: `object`

Defined in: node\_modules/pixi.js/lib/spritesheet/spritesheetAsset.d.ts:19

The meta data of the atlas.

#### image

> **image**: `string`

#### related\_multi\_packs?

> `optional` **related\_multi\_packs?**: `string`[]

#### scale

> **scale**: `string`

#### Overrides

[`SpritesheetData`](SpritesheetData.md).[`meta`](SpritesheetData.md#meta)
