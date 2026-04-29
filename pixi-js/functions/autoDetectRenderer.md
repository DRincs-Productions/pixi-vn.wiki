[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / autoDetectRenderer

# Function: autoDetectRenderer()

> **autoDetectRenderer**(`options`): `Promise`\<[`Renderer`](../type-aliases/Renderer.md)\>

Defined in: node\_modules/pixi.js/lib/rendering/renderers/autoDetectRenderer.d.ts:78

Automatically determines the most appropriate renderer for the current environment.

The function will prioritize the WebGL renderer as it is the most tested safe API to use.
In the near future as WebGPU becomes more stable and ubiquitous, it will be prioritized over WebGL.

The selected renderer's code is then dynamically imported to optimize
performance and minimize the initial bundle size.

To maximize the benefits of dynamic imports, it's recommended to use a modern bundler
that supports code splitting. This will place the renderer code in a separate chunk,
which is loaded only when needed.

## Parameters

### options

`Partial`\<[`AutoDetectOptions`](../interfaces/AutoDetectOptions.md)\>

A partial configuration object based on the `AutoDetectOptions` type.

## Returns

`Promise`\<[`Renderer`](../type-aliases/Renderer.md)\>

A Promise that resolves to an instance of the selected renderer.

## Example

```ts
// create a renderer
const renderer = await autoDetectRenderer({
  width: 800,
  height: 600,
  antialias: true,
});

// custom for each renderer
const renderer = await autoDetectRenderer({
  width: 800,
  height: 600,
  webgpu:{
    antialias: true,
    backgroundColor: 'red'
  },
  webgl:{
    antialias: true,
    backgroundColor: 'green'
  }
 });

// only allow webgl and canvas (exclude webgpu entirely)
const renderer = await autoDetectRenderer({
  preference: ['webgl', 'canvas'],
});
```

## Standard
