[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / TextureGCSystemOptions

# ~~Interface: TextureGCSystemOptions~~

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureGCSystem.d.ts:11

Options for the [TextureGCSystem](../classes/TextureGCSystem.md).

## Advanced

## Deprecated

since 8.15.0

## See

[GCSystem](../classes/GCSystem.md)

## Properties

### ~~textureGCActive~~

> **textureGCActive**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureGCSystem.d.ts:17

If set to true, this will enable the garbage collector on the GPU.

#### Default

```ts
true
```

#### Deprecated

since 8.15.0

***

### ~~textureGCAMaxIdle~~

> **textureGCAMaxIdle**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureGCSystem.d.ts:22

#### Deprecated

since 8.3.0

#### See

[TextureGCSystemOptions.textureGCMaxIdle](#texturegcmaxidle)

***

### ~~textureGCCheckCountMax~~

> **textureGCCheckCountMax**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureGCSystem.d.ts:34

Frames between two garbage collections.

#### Default

```ts
600
```

#### Deprecated

since 8.15.0

***

### ~~textureGCMaxIdle~~

> **textureGCMaxIdle**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/texture/TextureGCSystem.d.ts:28

The maximum idle frames before a texture is destroyed by garbage collection.

#### Default

```ts
60 * 60
```

#### Deprecated

since 8.15.0
