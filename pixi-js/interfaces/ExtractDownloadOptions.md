[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / ExtractDownloadOptions

# Interface: ExtractDownloadOptions

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/extract/ExtractSystem.d.ts:285

Options for extracting and downloading content from a renderer.
Combines base extraction options with download-specific settings.

## Example

```ts
// Basic download with default filename
renderer.extract.download({
    target: sprite
});

// Download with custom filename and region
renderer.extract.download({
    target: container,
    filename: 'screenshot.png',
    frame: new Rectangle(0, 0, 100, 100)
});

// Download with high resolution and background
renderer.extract.download({
    target: stage,
    filename: 'hd-capture.png',
    resolution: 2,
    clearColor: '#ff0000'
});

// Download with anti-aliasing
renderer.extract.download({
    target: graphics,
    filename: 'smooth.png',
    antialias: true
});
```

Combines all options from:
- [BaseExtractOptions](BaseExtractOptions.md) for basic extraction settings
- Additional download-specific options

Common use cases:
- Saving game screenshots
- Exporting rendered content
- Creating downloadable assets
- Saving canvas state

## See

 - [ExtractSystem.download](../classes/ExtractSystem.md#download) For the method that uses these options
 - [ExtractSystem.image](../classes/ExtractSystem.md#image) For creating images without download

## Advanced

## Properties

### antialias?

> `optional` **antialias?**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/extract/ExtractSystem.d.ts:189

Whether to enable anti-aliasing during extraction.
Improves quality but may affect performance.

#### Default

```ts
false
```

#### Example

```ts
// Enable anti-aliasing for smoother edges
renderer.extract.image({
    target: graphics,
    antialias: true
});
```

***

### clearColor?

> `optional` **clearColor?**: [`ColorSource`](../type-aliases/ColorSource.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/extract/ExtractSystem.d.ts:175

The color used to clear the extracted content before rendering.
Can be a hex number, string, or array of numbers.

#### Example

```ts
// Clear with red background
renderer.extract.canvas({
    target: sprite,
    clearColor: '#ff0000'
});

// Clear with semi-transparent black
renderer.extract.canvas({
    target: sprite,
    clearColor: [0, 0, 0, 0.5]
});
```

***

### filename

> **filename**: `string`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/extract/ExtractSystem.d.ts:298

The filename to use when downloading the content.
Should include the desired file extension (e.g., .png).

#### Default

```ts
'image.png'
```

#### Example

```ts
renderer.extract.download({
    target: sprite,
    filename: 'my-screenshot.png'
});
```

***

### frame?

> `optional` **frame?**: [`Rectangle`](../classes/Rectangle.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/extract/ExtractSystem.d.ts:143

The region of the target to extract. If not specified, extracts the entire target.

#### Example

```ts
// Extract a specific region
renderer.extract.canvas({
    target: sprite,
    frame: new Rectangle(10, 10, 100, 100)
});
```

***

### resolution?

> `optional` **resolution?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/extract/ExtractSystem.d.ts:156

The resolution of the extracted content. Higher values create sharper images.

#### Default

```ts
1
```

#### Example

```ts
// Extract at 2x resolution for retina displays
renderer.extract.image({
    target: sprite,
    resolution: 2
});
```

***

### target

> **target**: [`Texture`](../classes/Texture.md)\<[`TextureSource`](../classes/TextureSource.md)\<`any`\>\> \| [`Container`](../classes/Container.md)\<[`ContainerChild`](../type-aliases/ContainerChild.md)\>

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/extract/ExtractSystem.d.ts:131

The target to extract. Can be a Container or Texture.

#### Example

```ts
// Extract from a sprite
const sprite = new Sprite(texture);
renderer.extract.pixels({ target: sprite });

// Extract from a texture directly
renderer.extract.pixels({ target: texture });
```
