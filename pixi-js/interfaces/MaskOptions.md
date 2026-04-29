[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / MaskOptions

# Interface: MaskOptions

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/effectsMixin.d.ts:72

Options for configuring mask behavior on a display object.

## Example

```ts
// Basic mask inversion
sprite.setMask({
    mask: graphics,
    inverse: true
});
```

## See

 - [Container#setMask](EffectsMixin.md#setmask) For applying masks with options
 - [Container#mask](EffectsMixin.md#mask) For basic masking

## Standard

## Extended by

- [`MaskOptionsAndMask`](MaskOptionsAndMask.md)

## Properties

### channel?

> `optional` **channel?**: [`MaskChannel`](../type-aliases/MaskChannel.md)

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/effectsMixin.d.ts:100

Which channel of the mask texture to use for masking.
- `'red'` uses the red channel (default). Suitable for grayscale mask textures.
- `'alpha'` uses the alpha channel. Suitable for sprites with transparency.

#### Default

```ts
'red'
```

#### Example

```ts
sprite.setMask({
    mask: maskSprite,
    channel: 'alpha',
});
```

***

### inverse

> **inverse**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/effectsMixin.d.ts:86

Whether the mask should be inverted.
When true, the masked area becomes transparent and the unmasked area becomes visible.

#### Default

```ts
false
```

#### Example

```ts
// Invert the mask
sprite.setMask({
    mask: graphics,
    inverse: true
});
```
