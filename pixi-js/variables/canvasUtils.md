[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / canvasUtils

# Variable: canvasUtils

> `const` **canvasUtils**: `object`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/canvas/utils/canvasUtils.d.ts:14

**`Internal`**

Canvas helper utilities for tinting and pattern generation.

## Type Declaration

### \_applyInverseRotation

> **\_applyInverseRotation**: (`context`, `rotate`, `srcWidth`, `srcHeight`) => `void`

Applies inverse rotation transform to context for texture packer rotation compensation.
Supports all 16 groupD8 symmetries (rotations and reflections).

#### Parameters

##### context

[`ICanvasRenderingContext2D`](../interfaces/ICanvasRenderingContext2D.md)

Canvas 2D context

##### rotate

`number`

The groupD8 rotation value

##### srcWidth

`number`

Source crop width (before rotation)

##### srcHeight

`number`

Source crop height (before rotation)

#### Returns

`void`

### \_canvasSourceCache

> **\_canvasSourceCache**: `WeakMap`\<[`TextureSource`](../classes/TextureSource.md)\<`any`\>, `CanvasSourceCache`\>

### \_unpremultipliedCache

> **\_unpremultipliedCache**: `WeakMap`\<[`TextureSource`](../classes/TextureSource.md)\<`any`\>, `CanvasSourceCache`\>

### applyPatternTransform

> **applyPatternTransform**: (`pattern`, `matrix`, `invert?`) => `void`

Applies a transform to a CanvasPattern.

#### Parameters

##### pattern

`CanvasPattern`

The pattern to apply the transform to.

##### matrix

The matrix to apply.

###### a

`number`

###### b

`number`

###### c

`number`

###### d

`number`

###### tx

`number`

###### ty

`number`

##### invert?

`boolean`

#### Returns

`void`

### cacheStepsPerColorChannel

> **cacheStepsPerColorChannel**: `number`

### canUseMultiply

> **canUseMultiply**: `boolean`

### canvas

> **canvas**: [`ICanvas`](../interfaces/ICanvas.md) \| `null`

### convertTintToImage

> **convertTintToImage**: `boolean`

### getCanvasSource

> **getCanvasSource**: (`texture`) => `CanvasImageSource` \| `null`

#### Parameters

##### texture

[`Texture`](../classes/Texture.md)

#### Returns

`CanvasImageSource` \| `null`

### getTintedCanvas

> **getTintedCanvas**: (`sprite`, `color`) => [`ICanvas`](../interfaces/ICanvas.md) \| [`ImageLike`](../interfaces/ImageLike.md)

#### Parameters

##### sprite

###### texture

[`Texture`](../classes/Texture.md)

##### color

`number`

#### Returns

[`ICanvas`](../interfaces/ICanvas.md) \| [`ImageLike`](../interfaces/ImageLike.md)

### getTintedPattern

> **getTintedPattern**: (`texture`, `color`) => `CanvasPattern`

#### Parameters

##### texture

[`Texture`](../classes/Texture.md)

##### color

`number`

#### Returns

`CanvasPattern`

### tintMethod

> **tintMethod**: (`texture`, `color`, `canvas`) => `void`

#### Parameters

##### texture

[`Texture`](../classes/Texture.md)

##### color

`number`

##### canvas

[`ICanvas`](../interfaces/ICanvas.md)

#### Returns

`void`

### tintWithMultiply

> **tintWithMultiply**: (`texture`, `color`, `canvas`) => `void`

#### Parameters

##### texture

[`Texture`](../classes/Texture.md)

##### color

`number`

##### canvas

[`ICanvas`](../interfaces/ICanvas.md)

#### Returns

`void`

### tintWithOverlay

> **tintWithOverlay**: (`texture`, `color`, `canvas`) => `void`

#### Parameters

##### texture

[`Texture`](../classes/Texture.md)

##### color

`number`

##### canvas

[`ICanvas`](../interfaces/ICanvas.md)

#### Returns

`void`

### tintWithPerPixel

> **tintWithPerPixel**: (`texture`, `color`, `canvas`) => `void`

#### Parameters

##### texture

[`Texture`](../classes/Texture.md)

##### color

`number`

##### canvas

[`ICanvas`](../interfaces/ICanvas.md)

#### Returns

`void`
