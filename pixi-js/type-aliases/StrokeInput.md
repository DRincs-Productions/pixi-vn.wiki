[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / StrokeInput

# Type Alias: StrokeInput

> **StrokeInput** = [`ColorSource`](ColorSource.md) \| [`FillGradient`](../classes/FillGradient.md) \| [`FillPattern`](../classes/FillPattern.md) \| [`StrokeStyle`](../interfaces/StrokeStyle.md)

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/FillTypes.d.ts:440

These can be directly used as a stroke
```ts
graphics.stroke(0xff0000);
graphics.stroke(new FillPattern(texture));
graphics.stroke(new FillGradient(0, 0, 200, 0));
graphics.stroke({
  color: 0xff0000,
  width?: 1,
  alignment?: 0.5,
});
graphics.stroke({
  fill: new FillPattern(texture),
  width: 1,
  alignment: 0.5,
});
graphics.stroke({
  fill: new FillGradient(0, 0, 200, 0),
  width: 1,
  alignment: 0.5,
});
```

## Standard
