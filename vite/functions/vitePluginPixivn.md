[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../index.md) / [vite](../index.md) / vitePluginPixivn

# Function: vitePluginPixivn()

> **vitePluginPixivn**(): `Plugin`

Defined in: [src/vite/plugins.ts:34](https://github.com/DRincs-Productions/pixi-vn/blob/ed26ba365faaaa79122cf1967226d30e2adc2ddb/src/vite/plugins.ts#L34)

Vite plugin to handle pixi-vn related endpoints.
This plugin only runs in development mode (serve).
Endpoints:
- GET  /pixi-vn/characters       -> list of registered characters
- POST /pixi-vn/characters       -> update the list of registered characters
- GET  /pixi-vn/labels           -> list of registered labels
- POST /pixi-vn/labels           -> update the list of registered labels
- GET  /pixi-vn/assets/manifest  -> assets manifest
- POST /pixi-vn/assets/manifest  -> update assets manifest

## Returns

`Plugin`
