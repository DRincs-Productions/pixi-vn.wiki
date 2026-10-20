[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / createFilterTransitionApplier

# Function: createFilterTransitionApplier()

> **createFilterTransitionApplier**(`alias`, `config`): `object`

Defined in: [src/canvas/functions/canvas-filter-transition-utility.ts:280](https://github.com/DRincs-Productions/pixi-vn/blob/5fbc7900f9e0a0c0af061a2b8122cc78ed3425f1/src/canvas/functions/canvas-filter-transition-utility.ts#L280)

Builds the `apply`/`cleanup` pair that drives a mask-based transition (wipe/iris/split) on the
component registered under `alias`, from nothing but plain, serializable data. It's the single place
both the live transition and a ticker reconstructed after a save/restore (or a step back) get their
callbacks from - which is what lets the animation resume instead of being lost. The mask `Graphics` is
lazily recreated on the first `apply()` call, so a restored ticker needs nothing else.

## Parameters

### alias

`string`

### config

[`FilterTransitionConfig`](../type-aliases/FilterTransitionConfig.md)

## Returns

`object`

### apply()

> **apply**(`value`): `void`

#### Parameters

##### value

`number`

#### Returns

`void`

### cleanup()

> **cleanup**(): `void`

#### Returns

`void`
