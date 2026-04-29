[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / UPDATE\_PRIORITY

# Enumeration: UPDATE\_PRIORITY

Defined in: node\_modules/pixi.js/lib/ticker/const.d.ts:9

Represents the update priorities used by internal Pixi classes when registered with
the [Ticker](../classes/Ticker.md) object. Higher priority items are updated first and lower
priority items, such as render, should go later.

## Standard

## Enumeration Members

### HIGH

> **HIGH**: `25`

Defined in: node\_modules/pixi.js/lib/ticker/const.d.ts:19

High priority updating, used by [AnimatedSprite](../classes/AnimatedSprite.md)

#### Default

```ts
25
```

***

### INTERACTION

> **INTERACTION**: `50`

Defined in: node\_modules/pixi.js/lib/ticker/const.d.ts:14

Highest priority used for interaction events in [EventSystem](../classes/EventSystem.md)

#### Default

```ts
50
```

***

### LOW

> **LOW**: `-25`

Defined in: node\_modules/pixi.js/lib/ticker/const.d.ts:29

Low priority used for [Application](../classes/Application.md) rendering.

#### Default

```ts
-25
```

***

### NORMAL

> **NORMAL**: `0`

Defined in: node\_modules/pixi.js/lib/ticker/const.d.ts:24

Default priority for ticker events, see [Ticker#add](../classes/Ticker.md#add).

#### Default

```ts
0
```

***

### UTILITY

> **UTILITY**: `-50`

Defined in: node\_modules/pixi.js/lib/ticker/const.d.ts:34

Lowest priority used for [PrepareBase](../classes/PrepareBase.md) utility.

#### Default

```ts
-50
```
