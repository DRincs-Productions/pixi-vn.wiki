[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / LoadTextureConfig

# Interface: LoadTextureConfig

Defined in: node\_modules/pixi.js/lib/assets/loader/parsers/textures/loadTextures.d.ts:12

Configuration for the [loadTextures][loadTextures](../variables/loadTextures.md) plugin.

## See

loadTextures

## Advanced

## Extended by

- [`AssetsPreferences`](AssetsPreferences.md)

## Properties

### crossOrigin

> **crossOrigin**: `string` \| `null`

Defined in: node\_modules/pixi.js/lib/assets/loader/parsers/textures/loadTextures.d.ts:31

The crossOrigin value to use for images when `preferCreateImageBitmap` is `false`.

#### Default

```ts
'anonymous'
```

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
