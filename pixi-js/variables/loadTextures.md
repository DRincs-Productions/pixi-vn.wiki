[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / loadTextures

# Variable: loadTextures

> `const` **loadTextures**: [`LoaderParser`](../interfaces/LoaderParser.md)\<[`Texture`](../classes/Texture.md), [`TextureSourceOptions`](../interfaces/TextureSourceOptions.md), [`LoadTextureConfig`](../interfaces/LoadTextureConfig.md)\>

Defined in: node\_modules/pixi.js/lib/assets/loader/parsers/textures/loadTextures.d.ts:65

A simple plugin to load our textures!
This makes use of imageBitmaps where available.
We load the `ImageBitmap` on a different thread using workers if possible.
We can then use the `ImageBitmap` as a source for a Pixi texture

You can customize the behavior of this loader by setting the `config` property.
Which can be found [here][LoadTextureConfig](../interfaces/LoadTextureConfig.md)
```js
// Set the config
import { loadTextures } from 'pixi.js';

loadTextures.config = {
   // If true we will use a worker to load the ImageBitmap
   preferWorkers: true,
   // If false we will use new Image() instead of createImageBitmap,
   // we'll also disable the use of workers as it requires createImageBitmap
   preferCreateImageBitmap: true,
   crossOrigin: 'anonymous',
};
```

## Advanced
