[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / ShapeBuildCommand

# Interface: ShapeBuildCommand\<T\>

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/buildCommands/ShapeBuildCommand.d.ts:4

**`Internal`**

## Type Parameters

### T

`T` *extends* [`ShapePrimitive`](ShapePrimitive.md) = [`ShapePrimitive`](ShapePrimitive.md)

## Properties

### extension

> **extension**: `ExtensionMetadataDetails`

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/buildCommands/ShapeBuildCommand.d.ts:5

## Methods

### build()

> **build**(`shape`, `points`): `boolean`

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/buildCommands/ShapeBuildCommand.d.ts:6

#### Parameters

##### shape

`T`

##### points

`number`[]

#### Returns

`boolean`

***

### triangulate()

> **triangulate**(`points`, `vertices`, `verticesStride`, `verticesOffset`, `indices`, `indicesOffset`): `void`

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/buildCommands/ShapeBuildCommand.d.ts:7

#### Parameters

##### points

`number`[]

##### vertices

`number`[]

##### verticesStride

`number`

##### verticesOffset

`number`

##### indices

`number`[]

##### indicesOffset

`number`

#### Returns

`void`
