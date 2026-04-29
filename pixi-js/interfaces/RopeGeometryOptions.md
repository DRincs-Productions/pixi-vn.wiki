[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / RopeGeometryOptions

# Interface: RopeGeometryOptions

Defined in: node\_modules/pixi.js/lib/scene/mesh-simple/RopeGeometry.d.ts:17

Constructor options used for `RopeGeometry` instances.
```js
const ropeGeometry = new RopeGeometry({
   points: [new Point(0, 0), new Point(100, 0)],
   width: 10,
   textureScale: 0,
});
```

## See

[RopeGeometry](../classes/RopeGeometry.md)

## Advanced

## Properties

### points?

> `optional` **points?**: [`PointData`](PointData.md)[]

Defined in: node\_modules/pixi.js/lib/scene/mesh-simple/RopeGeometry.d.ts:21

An array of points that determine the rope.

***

### textureScale?

> `optional` **textureScale?**: `number`

Defined in: node\_modules/pixi.js/lib/scene/mesh-simple/RopeGeometry.d.ts:32

Rope texture scale, if zero then the rope texture is stretched.
By default the rope texture will be stretched to match
rope length. If textureScale is positive this value will be treated as a scaling
factor and the texture will preserve its aspect ratio instead. To create a tiling rope
set baseTexture.wrapMode to 'repeat' and use a power of two texture,
then set textureScale=1 to keep the original texture pixel size.
In order to reduce alpha channel artifacts provide a larger texture and downsample -
i.e. set textureScale=0.5 to scale it down twice.

***

### width?

> `optional` **width?**: `number`

Defined in: node\_modules/pixi.js/lib/scene/mesh-simple/RopeGeometry.d.ts:19

The width (i.e., thickness) of the rope.
