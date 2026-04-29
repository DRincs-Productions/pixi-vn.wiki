[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / BasisTexture

# Interface: BasisTexture

Defined in: node\_modules/pixi.js/lib/compressed-textures/basis/types.d.ts:15

**`Internal`**

## Methods

### getImageHeight()

> **getImageHeight**(`imageIndex`, `levelIndex`): `number`

Defined in: node\_modules/pixi.js/lib/compressed-textures/basis/types.d.ts:20

#### Parameters

##### imageIndex

`number`

##### levelIndex

`number`

#### Returns

`number`

***

### getImageTranscodedSizeInBytes()

> **getImageTranscodedSizeInBytes**(`imageIndex`, `levelIndex`, `format`): `number`

Defined in: node\_modules/pixi.js/lib/compressed-textures/basis/types.d.ts:21

#### Parameters

##### imageIndex

`number`

##### levelIndex

`number`

##### format

`number`

#### Returns

`number`

***

### getImageWidth()

> **getImageWidth**(`imageIndex`, `levelIndex`): `number`

Defined in: node\_modules/pixi.js/lib/compressed-textures/basis/types.d.ts:19

#### Parameters

##### imageIndex

`number`

##### levelIndex

`number`

#### Returns

`number`

***

### getNumImages()

> **getNumImages**(): `number`

Defined in: node\_modules/pixi.js/lib/compressed-textures/basis/types.d.ts:16

#### Returns

`number`

***

### getNumLevels()

> **getNumLevels**(`imageIndex`): `number`

Defined in: node\_modules/pixi.js/lib/compressed-textures/basis/types.d.ts:17

#### Parameters

##### imageIndex

`number`

#### Returns

`number`

***

### startTranscoding()

> **startTranscoding**(): `boolean`

Defined in: node\_modules/pixi.js/lib/compressed-textures/basis/types.d.ts:18

#### Returns

`boolean`

***

### transcodeImage()

> **transcodeImage**(`buffer`, `imageIndex`, `levelIndex`, `format`, `unused`, `getAlphaForOpaqueFormats`): `boolean`

Defined in: node\_modules/pixi.js/lib/compressed-textures/basis/types.d.ts:22

#### Parameters

##### buffer

`Uint8Array`

##### imageIndex

`number`

##### levelIndex

`number`

##### format

`number`

##### unused

`number`

##### getAlphaForOpaqueFormats

`number`

#### Returns

`boolean`
