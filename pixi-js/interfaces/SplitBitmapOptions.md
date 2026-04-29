[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / SplitBitmapOptions

# Interface: SplitBitmapOptions

Defined in: node\_modules/pixi.js/lib/scene/text-split/SplitBitmapText.d.ts:11

Configuration options for BitmapText splitting.

## Standard

## Extends

- [`AbstractSplitOptions`](AbstractSplitOptions.md)

## Extended by

- [`SplitBitmapTextOptions`](SplitBitmapTextOptions.md)

## Properties

### autoSplit?

> `optional` **autoSplit?**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/text-split/AbstractSplitText.d.ts:20

Enables automatic splitting on text/style changes

#### Default

```ts
true
```

#### Inherited from

[`AbstractSplitOptions`](AbstractSplitOptions.md).[`autoSplit`](AbstractSplitOptions.md#autosplit)

***

### charAnchor?

> `optional` **charAnchor?**: `number` \| [`PointData`](PointData.md)

Defined in: node\_modules/pixi.js/lib/scene/text-split/AbstractSplitText.d.ts:51

Transform origin for character segments. Range: [0-1]

#### Example

```ts
charAnchor: { x: 0.5, y: 1 }  // Bottom-center alignment
charAnchor: 0.5  // Center alignment
```

#### Default

```ts
0
```

#### Inherited from

[`AbstractSplitOptions`](AbstractSplitOptions.md).[`charAnchor`](AbstractSplitOptions.md#charanchor)

***

### lineAnchor?

> `optional` **lineAnchor?**: `number` \| [`PointData`](PointData.md)

Defined in: node\_modules/pixi.js/lib/scene/text-split/AbstractSplitText.d.ts:31

Transform origin for line segments. Range: [0-1]

#### Example

```ts
lineAnchor: 0.5        // Center horizontally and vertically
lineAnchor: { x: 0, y: 0.5 }  // Left-center alignment

```

#### Default

```ts
0
```

#### Inherited from

[`AbstractSplitOptions`](AbstractSplitOptions.md).[`lineAnchor`](AbstractSplitOptions.md#lineanchor)

***

### style

> **style**: [`TextStyle`](../classes/TextStyle.md) \| `Partial`\<[`TextStyleOptions`](TextStyleOptions.md)\>

Defined in: node\_modules/pixi.js/lib/scene/text-split/AbstractSplitText.d.ts:15

Text styling - accepts TextStyle instance or style object

#### Inherited from

[`AbstractSplitOptions`](AbstractSplitOptions.md).[`style`](AbstractSplitOptions.md#style)

***

### text

> **text**: `string`

Defined in: node\_modules/pixi.js/lib/scene/text-split/AbstractSplitText.d.ts:13

Text content to be split

#### Inherited from

[`AbstractSplitOptions`](AbstractSplitOptions.md).[`text`](AbstractSplitOptions.md#text)

***

### wordAnchor?

> `optional` **wordAnchor?**: `number` \| [`PointData`](PointData.md)

Defined in: node\_modules/pixi.js/lib/scene/text-split/AbstractSplitText.d.ts:41

Transform origin for word segments. Range: [0-1]

#### Example

```ts
wordAnchor: { x: 1, y: 0 }  // Top-right alignment
wordAnchor: 0.5  // Center alignment
```

#### Default

```ts
0
```

#### Inherited from

[`AbstractSplitOptions`](AbstractSplitOptions.md).[`wordAnchor`](AbstractSplitOptions.md#wordanchor)
