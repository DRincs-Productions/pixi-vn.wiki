[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / FilterSystem

# Class: FilterSystem

Defined in: node\_modules/pixi.js/lib/filters/FilterSystem.d.ts:50

System that manages the filter pipeline

## Advanced

## Implements

- [`System`](../interfaces/System.md)

## Constructors

### Constructor

> **new FilterSystem**(`renderer`): `FilterSystem`

Defined in: node\_modules/pixi.js/lib/filters/FilterSystem.d.ts:63

#### Parameters

##### renderer

[`WebGLRenderer`](WebGLRenderer.md)\<`HTMLCanvasElement`\> \| [`WebGPURenderer`](WebGPURenderer.md)\<`HTMLCanvasElement`\>

#### Returns

`FilterSystem`

## Properties

### renderer

> `readonly` **renderer**: [`WebGLRenderer`](WebGLRenderer.md)\<`HTMLCanvasElement`\> \| [`WebGPURenderer`](WebGPURenderer.md)\<`HTMLCanvasElement`\>

Defined in: node\_modules/pixi.js/lib/filters/FilterSystem.d.ts:56

## Accessors

### activeBackTexture

#### Get Signature

> **get** **activeBackTexture**(): [`Texture`](Texture.md)\<[`TextureSource`](TextureSource.md)\<`any`\>\> \| `undefined`

Defined in: node\_modules/pixi.js/lib/filters/FilterSystem.d.ts:68

The back texture of the currently active filter. Requires the filter to have `blendRequired` set to true.

##### Returns

[`Texture`](Texture.md)\<[`TextureSource`](TextureSource.md)\<`any`\>\> \| `undefined`

## Methods

### applyFilter()

> **applyFilter**(`filter`, `input`, `output`, `clear`): `void`

Defined in: node\_modules/pixi.js/lib/filters/FilterSystem.d.ts:122

Applies a filter to a texture.

#### Parameters

##### filter

[`Filter`](Filter.md)

The filter to apply.

##### input

[`Texture`](Texture.md)

The input texture.

##### output

[`RenderSurface`](../type-aliases/RenderSurface.md)

The output render surface.

##### clear

`boolean`

Whether to clear the output surface before applying the filter.

#### Returns

`void`

***

### calculateSpriteMatrix()

> **calculateSpriteMatrix**(`outputMatrix`, `sprite`): [`Matrix`](Matrix.md)

Defined in: node\_modules/pixi.js/lib/filters/FilterSystem.d.ts:131

Multiply _input normalized coordinates_ to this matrix to get _sprite texture normalized coordinates_.

Use `outputMatrix * vTextureCoord` in the shader.

#### Parameters

##### outputMatrix

[`Matrix`](Matrix.md)

The matrix to output to.

##### sprite

[`Sprite`](Sprite.md)

The sprite to map to.

#### Returns

[`Matrix`](Matrix.md)

The mapped matrix.

***

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/filters/FilterSystem.d.ts:132

Generic destroy methods to be overridden by the subclass

#### Returns

`void`

#### Implementation of

[`System`](../interfaces/System.md).[`destroy`](../interfaces/System.md#destroy)

***

### generateFilteredTexture()

> **generateFilteredTexture**(`params`): [`Texture`](Texture.md)

Defined in: node\_modules/pixi.js/lib/filters/FilterSystem.d.ts:102

Applies filters to a texture.

This method takes a texture and a list of filters, applies the filters to the texture,
and returns the resulting texture.

#### Parameters

##### params

The parameters for applying filters.

###### filters

[`Filter`](Filter.md)[]

The filters to apply.

###### texture

[`Texture`](Texture.md)

The texture to apply filters to.

#### Returns

[`Texture`](Texture.md)

The resulting texture after all filters have been applied.

#### Example

```ts
// Create a texture and a list of filters
const texture = new Texture(...);
const filters = [new BlurFilter(), new ColorMatrixFilter()];

// Apply the filters to the texture
const resultTexture = filterSystem.applyToTexture({ texture, filters });

// Use the resulting texture
sprite.texture = resultTexture;
```

Key Points:
1. padding is not currently supported here - so clipping may occur with filters that use padding.
2. If all filters are disabled or skipped, the original texture is returned.

***

### getBackTexture()

> **getBackTexture**(`lastRenderSurface`, `bounds`, `previousBounds?`): [`Texture`](Texture.md)\<[`TextureSource`](TextureSource.md)\<`any`\>\>

Defined in: node\_modules/pixi.js/lib/filters/FilterSystem.d.ts:114

Copies the last render surface to a texture.

#### Parameters

##### lastRenderSurface

[`RenderTarget`](RenderTarget.md)

The last render surface to copy from.

##### bounds

[`Bounds`](Bounds.md)

The bounds of the area to copy.

##### previousBounds?

[`Bounds`](Bounds.md)

The previous bounds to use for offsetting the copy.

#### Returns

[`Texture`](Texture.md)\<[`TextureSource`](TextureSource.md)\<`any`\>\>

***

### pop()

> **pop**(): `void`

Defined in: node\_modules/pixi.js/lib/filters/FilterSystem.d.ts:107

**`Internal`**

#### Returns

`void`

***

### push()

> **push**(`instruction`): `void`

Defined in: node\_modules/pixi.js/lib/filters/FilterSystem.d.ts:74

**`Internal`**

Pushes a filter instruction onto the filter stack.

#### Parameters

##### instruction

[`FilterInstruction`](../interfaces/FilterInstruction.md)

The instruction containing the filter effect and container.

#### Returns

`void`
