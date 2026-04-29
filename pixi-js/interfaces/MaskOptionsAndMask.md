[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / MaskOptionsAndMask

# Interface: MaskOptionsAndMask

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/effectsMixin.d.ts:123

MaskOptionsAndMask combines MaskOptions with a Mask for configuring masking behavior.
Used when setting up complex masking effects with additional options.

## Example

```ts
sprite.setMask({
    mask: graphics,
    inverse: true,
});

// Clear existing mask
sprite.setMask({
    mask: null,
    inverse: false,
});
```

## Standard

## See

 - [Container#setMask](EffectsMixin.md#setmask) For applying masks
 - [MaskOptions](MaskOptions.md) For base options

## Extends

- [`MaskOptions`](MaskOptions.md)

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

#### Inherited from

[`MaskOptions`](MaskOptions.md).[`channel`](MaskOptions.md#channel)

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

#### Inherited from

[`MaskOptions`](MaskOptions.md).[`inverse`](MaskOptions.md#inverse)

***

### mask

> **mask**: [`Mask`](../type-aliases/Mask.md)

Defined in: node\_modules/pixi.js/lib/scene/container/container-mixins/effectsMixin.d.ts:136

The mask to apply, which can be a Container or null.

If null, it clears the existing mask.

#### Example

```ts
// Set a mask
sprite.setMask({
    mask: graphics,
    inverse: false,
});
