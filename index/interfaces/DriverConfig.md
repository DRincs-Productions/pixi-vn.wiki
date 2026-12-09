[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / DriverConfig

# Interface: DriverConfig

Defined in: [src/animejs/driver.ts:17](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/animejs/driver.ts#L17)

## Properties

### autoStart?

> `optional` **autoStart?**: `boolean`

Defined in: [src/animejs/driver.ts:36](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/animejs/driver.ts#L36)

If `false`, the driver never starts the ticker by itself: the caller must start it (or call
`ticker.update()`). Useful for tests.

#### Default

```ts
true
```

***

### mode?

> `optional` **mode?**: [`DriverMode`](../type-aliases/DriverMode.md)

Defined in: [src/animejs/driver.ts:21](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/animejs/driver.ts#L21)

#### Default

```ts
"pixi"
```

***

### pauseOnDocumentHidden?

> `optional` **pauseOnDocumentHidden?**: `boolean`

Defined in: [src/animejs/driver.ts:41](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/animejs/driver.ts#L41)

Whether Anime.js pauses the engine while the document is hidden. In the `"pixi"` modes the PixiJS ticker
already decides what happens, so it defaults to `false`; in the `"animejs"` mode the Anime.js default is kept.

***

### priority?

> `optional` **priority?**: `UPDATE_PRIORITY`

Defined in: [src/animejs/driver.ts:30](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/animejs/driver.ts#L30)

The update priority of the engine callback on the ticker (`"pixi"` and `"pixi-auto"` only).

***

### ticker?

> `optional` **ticker?**: [`TickerValue`](TickerValue.md)

Defined in: [src/animejs/driver.ts:26](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/animejs/driver.ts#L26)

The PixiJS ticker that drives the engine (`"pixi"` and `"pixi-auto"` only). If not provided, a dedicated
ticker is created, so it also works without a canvas (headless).
