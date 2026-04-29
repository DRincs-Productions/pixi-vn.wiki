[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / RenderFunction

# Type Alias: RenderFunction

> **RenderFunction** = (`renderer`) => `void`

Defined in: node\_modules/pixi.js/lib/scene/container/RenderContainer.d.ts:26

A function that takes a renderer and does the custom rendering logic.
This is the function that will be called each frame.

## Parameters

### renderer

[`Renderer`](Renderer.md)

The current renderer

## Returns

`void`

## Example

```js
import { RenderContainer } from 'pixi.js';

// create a new render container
const renderContainer = new RenderContainer((renderer) => {
    // custom render logic here
    renderer.clear({
        clearColor: 'green', // clear the screen to green when rendering this item
    });
});
```

## Advanced
