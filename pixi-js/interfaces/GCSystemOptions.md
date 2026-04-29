[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / GCSystemOptions

# Interface: GCSystemOptions

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/GCSystem.d.ts:45

Options for the [GCSystem](../classes/GCSystem.md).

## Advanced

## Properties

### gcActive

> **gcActive**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/GCSystem.d.ts:50

If set to true, this will enable the garbage collector.

#### Default

```ts
true
```

***

### gcFrequency

> **gcFrequency**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/GCSystem.d.ts:60

How frequently to run garbage collection in milliseconds.

#### Default

```ts
30000
```

***

### gcMaxUnusedTime

> **gcMaxUnusedTime**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/GCSystem.d.ts:55

The maximum time in milliseconds a resource can be unused before being garbage collected.

#### Default

```ts
60000
```
