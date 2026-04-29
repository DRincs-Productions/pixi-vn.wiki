[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / AssetsPreferences

# Interface: AssetsPreferences

Defined in: node\_modules/pixi.js/lib/assets/Assets.d.ts:48

Extensible preferences that can be used, for instance, when configuring loaders.

## Since

7.2.0

## Advanced

## Extends

- [`LoadTextureConfig`](LoadTextureConfig.md).[`LoadSVGConfig`](LoadSVGConfig.md).`AssetsPreferences`

## Properties

### crossOrigin

> **crossOrigin**: `string` \| `null`

Defined in: node\_modules/pixi.js/lib/assets/loader/parsers/textures/loadTextures.d.ts:31

The crossOrigin value to use for images when `preferCreateImageBitmap` is `false`.

#### Default

```ts
'anonymous'
```

#### Inherited from

[`LoadTextureConfig`](LoadTextureConfig.md).[`crossOrigin`](LoadTextureConfig.md#crossorigin)

***

### parseAsGraphicsContext

> **parseAsGraphicsContext**: `boolean`

Defined in: node\_modules/pixi.js/lib/assets/loader/parsers/textures/loadSVG.d.ts:22

When set to `true`, loading and decoding images will happen with `new Image()`,

#### Default

```ts
false
```

#### Inherited from

[`LoadSVGConfig`](LoadSVGConfig.md).[`parseAsGraphicsContext`](LoadSVGConfig.md#parseasgraphicscontext)

***

### preferCreateImageBitmap

> **preferCreateImageBitmap**: `boolean`

Defined in: node\_modules/pixi.js/lib/assets/loader/parsers/textures/loadTextures.d.ts:26

When set to `true`, loading and decoding images will happen with `createImageBitmap`,
otherwise it will use `new Image()`.

#### Default

```ts
true
```

#### Inherited from

[`LoadTextureConfig`](LoadTextureConfig.md).[`preferCreateImageBitmap`](LoadTextureConfig.md#prefercreateimagebitmap)

***

### preferWorkers

> **preferWorkers**: `boolean`

Defined in: node\_modules/pixi.js/lib/assets/loader/parsers/textures/loadTextures.d.ts:20

When set to `true`, loading and decoding images will happen with Worker thread,
if available on the browser. This is much more performant as network requests
and decoding can be expensive on the CPU. However, not all environments support
Workers, in some cases it can be helpful to disable by setting to `false`.

#### Default

```ts
true
```

#### Inherited from

[`LoadTextureConfig`](LoadTextureConfig.md).[`preferWorkers`](LoadTextureConfig.md#preferworkers)
