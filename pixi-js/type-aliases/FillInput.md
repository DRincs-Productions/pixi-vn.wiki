[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / FillInput

# Type Alias: FillInput

> **FillInput** = [`ColorSource`](ColorSource.md) \| [`FillGradient`](../classes/FillGradient.md) \| [`FillPattern`](../classes/FillPattern.md) \| [`FillStyle`](../interfaces/FillStyle.md) \| [`Texture`](../classes/Texture.md)

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/FillTypes.d.ts:414

These can be directly used as a fill or a stroke
```ts
graphics.fill(0xff0000);
graphics.fill(new FillPattern(texture));
graphics.fill(new FillGradient(0, 0, 200, 0));
graphics.fill({
  color: 0xff0000,
  alpha: 0.5,
  texture?: null,
  matrix?: null,
});
graphics.fill({
  fill: new FillPattern(texture),
});
graphics.fill({
  fill: new FillGradient(0, 0, 200, 0),
});
```

## Standard
