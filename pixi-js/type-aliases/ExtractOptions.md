[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / ExtractOptions

# Type Alias: ExtractOptions

> **ExtractOptions** = [`BaseExtractOptions`](../interfaces/BaseExtractOptions.md) \| [`ExtractImageOptions`](../interfaces/ExtractImageOptions.md) \| [`ExtractDownloadOptions`](../interfaces/ExtractDownloadOptions.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/extract/ExtractSystem.d.ts:352

Options for extracting content from a renderer. Represents a union of all possible extraction option types.
Used by various extraction methods to support different output formats and configurations.

## Example

```ts
// Basic canvas extraction
const canvas = renderer.extract.canvas({
    target: sprite
});

// Image extraction with format
const image = await renderer.extract.image({
    target: sprite,
    format: 'png',
    quality: 1
});

// Download with filename
renderer.extract.download({
    target: sprite,
    filename: 'screenshot.png'
});

// Advanced extraction with multiple options
const image = await renderer.extract.image({
    target: container,
    frame: new Rectangle(0, 0, 100, 100),
    resolution: 2,
    clearColor: '#ff0000',
    antialias: true,
    format: 'webp',
    quality: 0.8
});
```

Supports three types of options:
- [BaseExtractOptions](../interfaces/BaseExtractOptions.md) - Basic extraction settings
- [ExtractImageOptions](../interfaces/ExtractImageOptions.md) - Image-specific settings with format and quality
- [ExtractDownloadOptions](../interfaces/ExtractDownloadOptions.md) - Download settings with filename

Common use cases:
- Extracting raw pixels
- Creating canvas elements
- Generating downloadable images
- Taking screenshots
- Creating thumbnails

## See

 - [ExtractSystem.canvas](../classes/ExtractSystem.md#canvas) For canvas extraction
 - [ExtractSystem.image](../classes/ExtractSystem.md#image) For image extraction
 - [ExtractSystem.download](../classes/ExtractSystem.md#download) For downloading content

## Advanced
